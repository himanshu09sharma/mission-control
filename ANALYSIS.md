# ANALYSIS — Mission Control (Autensa)

> Static-only deep dive. Authorization: **static-only** (no install, no execution).
> Analyst workflow: `repo-deep-dive-analyst`. All structural claims cite file paths; all behavior claims are `[static]`.

## 1. Repos cloned

| Field | Value |
|---|---|
| URL | https://github.com/crshdn/mission-control.git |
| Commit | `24d286350f5acee359bde1f3992080c3b9570666` (shallow `--depth 1`) |
| License | MIT (`LICENSE`, "Copyright (c) 2026 Mission Control Contributors") |
| Size on disk | ~5.5 MB (incl. `.git`) |
| Version / product | `package.json` v2.5.1; README brands the product as **Autensa** — "autonomous product engine" (research → ideation → swipe → build → test → review → PR) |
| Stack | Next.js (App Router; README badge says 14) + TypeScript 5, better-sqlite3 (WAL), zustand, @hello-pangea/dnd, echarts, Playwright, zod (`package.json`) |

## 2. Architecture map

Entry point: Next.js server (`src/app/`); background smarts live in `src/lib/`; all agent traffic flows through one OpenClaw Gateway WebSocket.

```
mission-control/
├── src/
│   ├── app/
│   │   ├── page.tsx + workspace/[slug]/     Kanban UI (MissionQueue), workspace views
│   │   ├── autopilot/                       product-pipeline UI (health/review/swipe)
│   │   └── api/                             ~150 route handlers; the control plane:
│   │       ├── tasks/                       CRUD + dispatch/, planning/ (Q&A flow),
│   │       │   ├── [id]/planning/{route,answer,poll,approve,force-complete,retry-dispatch}
│   │       │   ├── [id]/agent-stream/       per-task SSE from gateway agent events
│   │       │   ├── [id]/{checkpoint,checkpoints,checkpoint/restore}  task snapshots
│   │       │   ├── [id]/convoy/{dispatch,progress,subtasks}          batch dispatch
│   │       │   ├── [id]/{flight-recorder,activities,deliverables,costs,chat,…}
│   │       ├── events/stream/route.ts       global SSE hub (keep-alive 30 s)
│   │       ├── agents/                      CRUD, discover, import, health/nudge, mail
│   │       ├── openclaw/                    status, sessions, models, orchestra
│   │       ├── products/[id]/…              autopilot: research, ideation, ideas,
│   │       │                                swipe deck, ab-tests, variants, rollback,
│   │       │                                repo-readiness (+/fix), schedules
│   │       ├── costs/{caps,event,breakdown} budget caps
│   │       ├── webhooks/{github,jira,agent-completion}  inbound HMAC-verified hooks
│   │       └── admin/{backups,rollbacks}, runtime/, files/, workspaces/
│   ├── lib/
│   │   ├── openclaw/
│   │   │   ├── client.ts                    **WS client to OpenClaw Gateway**: token in
│   │   │   │                                URL query, challenge-response auth, content-
│   │   │   │                                hash event dedup (SHA-256, LRU 1000/1 h),
│   │   │   │                                pending-request map, auto-reconnect
│   │   │   └── device-identity.ts           Ed25519 keypair persisted at
│   │   │                                    ~/.mission-control/identity/device.json;
│   │   │                                    deviceId = SHA-256 fingerprint of pubkey
│   │   ├── events.ts                        in-process SSE broadcaster (client set)
│   │   ├── db/                              schema.ts (CHECK-constrained statuses),
│   │   │                                    migrations.ts, seed.ts
│   │   ├── planning-utils.ts                extractJSON() for agent-emitted questions
│   │   ├── bootstrap-agents.ts              seeds 4 core agents per empty workspace
│   │   ├── agent-catalog-sync.ts            syncs gateway agents → DB every 60 s
│   │   ├── task-governance.ts               master-agent provisioning
│   │   ├── convoy.ts                        convoy = batch of subtasks w/ agent pins
│   │   ├── workflow-engine.ts, auto-dispatch.ts, server-dispatch.ts
│   │   ├── chat-listener.ts                 captures agent chat replies; survives
│   │   │                                    restarts via globalThis-persisted maps
│   │   ├── agent-health.ts, learner.ts, mailbox.ts, task-flight-recorder.ts,
│   │   │   checkpoint.ts, rollback.ts, costs/, autopilot/ (research/ideation/llm),
│   │   │   jira/, mcp/, codex/
│   │   └── store.ts                         zustand client store
│   ├── components/
│   │   ├── MissionQueue.tsx                 **the Kanban board** (drag + move-warning)
│   │   ├── PlanningTab.tsx                  interactive Q&A planning UI
│   │   ├── AgentLiveTab.tsx, LiveFeed.tsx, TaskFlightRecorder.tsx, ConvoyTab.tsx…
│   │   └── autopilot/, chat/, costs/
│   └── middleware.ts                        auth: MC_API_TOKEN bearer for non-same-
│                                            origin; same-origin browser passes;
│                                            DEMO_MODE read-only; health/webhooks bypass
├── specs/, docs/, presentation/             design docs
├── .claude/scripts/                         repo-local Claude Code helpers
├── Dockerfile, docker-compose.yml, ecosystem.config.cjs   deployment
└── data/task-images/                        uploaded task images
```

## 3. Core flows

### 3.1 Gateway event streaming (WS in → SSE out) `[static]`
`OpenClawClient` (`src/lib/openclaw/client.ts`) holds a single WebSocket to the OpenClaw Gateway (`OPENCLAW_GATEWAY_URL`, default `ws://127.0.0.1:18789`; token appended as URL query param). On connect it waits for a gateway challenge and answers with an **Ed25519-signed device-auth payload** from a persisted device identity (`device-identity.ts`). Inbound events are deduplicated by a content-hash event ID (SHA-256 over type/seq/runId/stream + payload hash) in a `globalThis`-shared LRU cache (1 000 entries, 1 h TTL, 5-min janitor) so Next.js dev reloads and reconnects don't double-process. Server code then fans out to browsers over SSE, two tiers: the global hub `/api/events/stream` (`src/lib/events.ts` `broadcast()` to a controller set, 30 s keep-alive, agent health-check cycle piggybacked on the first connected client) and per-task `/api/tasks/[id]/agent-stream` which subscribes to the client's `agent_event`/`chat_event` emissions and streams that task's live agent output (`src/app/api/tasks/[id]/agent-stream/route.ts:121-122`). `chat-listener.ts` tracks sessionKeys with pending user messages and recovers them after process restart from the DB.

### 3.2 Kanban data model `[static]`
Tasks carry `status` with a DB-enforced CHECK constraint of **11 states** (`src/lib/db/schema.ts:52`): `pending_dispatch, planning, inbox, assigned, in_progress, convoy_active, testing, review, verification, review_fix, done` (mirrored in `src/lib/types.ts:5`). The board (`src/components/MissionQueue.tsx:20-31`) renders **10 columns** (planning, inbox, assigned, in progress, convoy, testing, review, fixing PR, verification, done — `pending_dispatch` has no column). ⚠️ Note: the brief said "7-column Kanban" — the current code (v2.5.1) has 10; earlier versions likely had 7. Manual drag of a task out of an active pipeline state triggers a **human-confirmation modal** naming what will be interrupted ("being built by an agent… may cause the assigned agent to lose context", `MissionQueue.tsx:77-97`) — a lightweight human gate on state transitions. Empty columns auto-compact; per-column widths grow with task count.

### 3.3 Interactive-Q&A task planning → dispatch `[static]`
`POST /api/tasks/[id]/planning` (`src/app/api/tasks/[id]/planning/route.ts`) refuses if another orchestrator is free (409), picks a session-key prefix (custom > assigned agent's > master agent's > `agent:main:`), forms `…planning:<taskId>`, and sends a "PLANNING REQUEST … read PLANNING.md for your protocol" prompt to the orchestrator through the gateway. The orchestrator replies with JSON questions, extracted tolerantly by `extractJSON` (`src/lib/planning-utils.ts`); the UI loops `GET /planning` (latest question) → `POST /planning/answer` → repeat. `GET /planning/poll` watches the session history; on completion `handlePlanningCompletion` (`poll/route.ts:22-90`) runs **one SQLite transaction** that (a) inserts each agent in `parsed.agents` as a new row (`standby`, inheriting the master's `session_key_prefix`) — gated by the `ALLOW_DYNAMIC_AGENTS !== 'false'` kill switch, (b) saves spec + agent list, (c) assigns the first agent and flips the task to `assigned`. `POST /planning/approve` renders the answered Q&A into a "SPEC LOCKED ✅" markdown spec grouped by 8 planning categories and creates a convoy (`src/app/api/tasks/[id]/planning/approve/route.ts`, `src/lib/convoy.ts`).

### 3.4 Specialized agent auto-creation `[static]`
Four creation paths: (1) **bootstrap** — an empty workspace gets 4 core agents (Builder 🛠️ / Tester 🧪 / Reviewer 🔍 / Learner 📚) each with a `soul_md` persona plus shared `user_md` (operating context) and `agents_md` (team roster + pipeline rules) (`src/lib/bootstrap-agents.ts`); (2) **dynamic from planning** — agents the planner specifies are inserted in the completion transaction (§3.3); (3) **catalog sync** — `syncGatewayAgentsToCatalog` upserts agents the gateway already knows into the DB every 60 s, inferring role from name keywords (`src/lib/agent-catalog-sync.ts:76`); (4) **manual/import** (`/api/agents`, `/api/agents/import`). Agents get health cycles (`agent-health.ts` with nudge endpoint), inter-agent mail (`mailbox.ts`), and every run is recorded by the task flight recorder (`task-flight-recorder.ts`).

## 4. Run evidence

**Not run: static-only.** No `npm install`, `next dev`, seed, or tests executed. Test files exist (`tsx --test src/**/*.test.ts` per `package.json`; e.g. `agent-catalog-sync.test.ts`, `task-governance.test.ts`) but were not run.

## 5. Risks & notable findings

- **Auth is off by default.** If `MC_API_TOKEN` is unset, API auth is disabled with only a console warning (`src/middleware.ts:4-7`). Same-origin browser requests always pass (Referer/Origin host match), which means *any* site the operator visits could issue same-origin-looking requests only if headers match — Origin/Referer checks are spoofable from non-browser clients but fine for browser CSRF; the real exposure is running without a token on a network-reachable port. Webhook routes bypass token auth and rely on per-route HMAC (`middleware.ts:88-90`) — correct pattern, but each webhook handler must actually verify (not re-audited here).
- **Gateway token in WS URL query string** (`client.ts` `wsUrl.searchParams.set('token', …)`) — logged redacted, but URL-bearing tokens can leak via proxies/logs.
- **`ALLOW_DYNAMIC_AGENTS` defaults to enabled** (`poll/route.ts:36`): the planner LLM can create new agent rows at will. Sensible kill switch, but it is opt-out.
- **Demo mode** (`DEMO_MODE=true`) blocks all non-GET API writes — nice for the public demo (missioncontrol.ghray.com), and proof the authors thought about read-only exposure.
- **Install-time execution:** no `postinstall` hook in `package.json`; however the `playwright` dependency downloads browser binaries on install by default — heavyweight side effect for a dashboard. Dockerfile/docker-compose present.
- **Repo hygiene:** `.claude/scripts/` committed (agent tooling in-tree); many top-level process docs (HANDOVER.md, HEARTBEAT.md, REALTIME_IMPLEMENTATION_SUMMARY.md, PR-DATABASE-SAFETY.md) suggest heavy agent-assisted development; `data/task-images/` is a runtime dir committed to git.
- **God-object risk:** ~150 API routes + `src/lib` with 60+ modules in one Next.js process; SSE client registry and dedup caches are in-process globals (`globalThis` hacks for dev reloads) — single-node only, no horizontal scaling story.
- **Brief-vs-code drift:** the "7-column Kanban" in the requester's brief is stale — v2.5.1 ships 10 columns / 11 statuses.

## 6. Confidence & gaps

- **High confidence:** streaming topology (WS→SSE), planning Q&A → dynamic agent creation, Kanban states, auth middleware — all read from source.
- **Medium confidence:** exact gateway wire protocol (challenge/response fields, `models.list`/`config.get` shapes are typed as partial interfaces); convoy dispatch retry semantics; workflow-engine template execution — read signatures, not full bodies.
- **Not traced:** autopilot LLM internals (`lib/autopilot/`), costs caps enforcement points, MCP integration, Jira sync, checkpoint/restore fidelity, PR-recovery flow.
- **Not run:** everything; no runtime confirmation of reconnect behavior, SSE fan-out, or planning-loop UX.

## 7. Borrow-worthy for CommandDeck

1. **Single gateway client with signed device identity** — one WS connection owned by the control plane, Ed25519 device keypair persisted on disk, challenge-response auth, pending-request map for RPC-style calls over the stream (`src/lib/openclaw/client.ts`, `device-identity.ts`). CommandDeck's agent-mesh spine could look exactly like this.
2. **Content-hash event dedup with globalThis-persisted LRU** — SHA-256 over (type, seq, runId, payload-hash), 1 000-entry cap + TTL + periodic janitor (`client.ts:70-118`). Auditable event streams need exactly-once-ish processing that survives reloads; this is a compact, proven shape.
3. **WS-in/SSE-out tiering** — raw agent stream per task (`agent-stream/route.ts`) plus a global semantic-event hub (`events.ts` + `/api/events/stream`) with keep-alives. Same two-channel split as OctoAlly, convergent evidence it's the right topology for a command center.
4. **DB-enforced status machine + human-confirm on dangerous transitions** — CHECK constraint on `tasks.status` (`schema.ts:52`) makes illegal states unrepresentable, while `getPipelineWarning` (`MissionQueue.tsx:77-97`) turns "drag a running task" into an explicit human decision. Maps directly to CommandDeck's launch-gating/approval UX.
5. **Planning Q&A as a state machine over a gateway session** — session-key convention (`agent:main:planning:<taskId>`), tolerant `extractJSON` parsing of agent questions, poll/answer/approve routes, and a SPEC LOCKED artifact at the end (`planning/route.ts`, `planning-utils.ts`, `approve/route.ts`). A ready blueprint for CommandDeck's pre-launch mission briefing.
6. **Dynamic agent creation inside one transaction with a kill switch** — planner-specified agents inserted, first agent assigned, task status flipped atomically; `ALLOW_DYNAMIC_AGENTS=false` disables (`poll/route.ts:22-90`).
7. **Persona triple for agents** — `soul_md` (who I am) + `user_md` (the human & environment) + `agents_md` (team roster + collaboration rules) (`bootstrap-agents.ts`). Cheap, inspectable agent definitions for a squad game UI.
8. **Demo-mode read-only middleware** — one env flag turns the whole API read-only with a clean 403 message (`middleware.ts:46-53`). Ideal for CommandDeck's "spectate without touching" mode.
9. **Restart-resilient listener state via globalThis maps** — pending chat replies and dedup caches survive Next.js dev reloads and are recoverable from the DB after real restarts (`chat-listener.ts:16-23`). Pragmatic pattern for long-lived listeners in serverless-ish frameworks.
