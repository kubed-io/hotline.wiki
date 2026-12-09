# Hotline design (2026-12-03)

> **History.** The first design for Hotline, written by the antigravity agent and reviewed and corrected on 2026-12-03 (section 12 logs each change with its source). Its requirements now live, numbered and present-tense, in [the spec](Specification): package (PKG), config (CFG), domain (DOM), state (STA), backends (BCK), MCP surface (MCP), A2A, HTTP, members (MBR) and mail (MAIL). This page keeps the reasoning, the verified provider facts, the candidates for quick-mcp (section 4) and the review log; where it and the spec differ, the spec wins.
>
> **Overtaken since:** the heartbeat in section 6 is `kubed-mcp`'s `heartbeat` (TSK-10 to TSK-12, quick-mcp#114). Of the section 4 candidates, Dr K picked OpenAPI, `/health` and docs generation (one quick-mcp epic) and the CLI and logging (a foundations epic); identity and masking are held, `requirements.py` is parked. Epic 3's `github_dispatch`, `redis_queue` and `webhook` backends are replaced by wake events (MAIL-7 to MAIL-10), and A2A push notifications are now served (A2A-17): see [2026-12-04-mail-and-wake-design](2026-12-04-mail-and-wake-design).
>
> **Overtaken by the 12-04 design:** its section 9 (peers) is now Members (MBR) and Mail (MAIL). A
> "peer" is a member, `/peers/*` is `/members/*`, and there is no reply: an answer is a send
> (MAIL-3, MBR-5, MAIL-5; the repo's `docs/superpowers/plans/2026-12-08-messages-not-replies.md`).
> `agent://` is `card://` (MCP-19), `kind: "peer"` is `member`, and the tools are four,
> `check_inbox` being the fourth, in the three tool modes of MCP-4. The tenants design
> (2026-12-08-tenants-and-mesh-design) and the resources-first design
> (2026-12-08-resources-first-design) extend it; they live on later wiki branches, so they are named
> here and not linked.

---

## 1. Intent, Why, and Scope

### The problem

Modern agent environments fragment across three incompatible worlds:

1. **Interactive coding harnesses** (Claude Code, Google Antigravity, OpenAI Codex CLI) and **web AI clients** (Claude Web, Gemini Web) speak **MCP**, not A2A, and have different lifecycle hook systems and session models.
2. **API-backed standalone agents** (n8n standalone Agents, OpenAI Responses API endpoints, gateways) speak **OpenAI Responses API** (`POST /responses` + optional HITL approval endpoints), not A2A or MCP.
3. **Cluster / CI automation workers** (GitHub Actions runners via `repository_dispatch`, KEDA-scaled Redis workers, native A2A 1.0 services) each have their own invocation and callback contracts.

### What Hotline is

**Hotline** (`kubed-hotline`, package `kubed.hotline`, CLI `hotline`, image `kubed/hotline`) is a Python service built on **`kubed-mcp`** (`kubed-io/quick-mcp`, FastMCP 4) that acts as a **dual-protocol agent switchboard**:

- **Front door:** Serves **MCP** (Streamable HTTP and stdio) **and** **A2A 1.0** (`/.well-known/agent-card.json` + JSON-RPC 2.0 over HTTP/SSE) over one shared core.
- **Back door:** Consumes heterogeneous agentic backends via config-driven adapters and normalizes every backend into one **A2A-shaped model** (`AgentCard`, `Task`, `Context`, `Message`, `Artifact`, `TaskState`).

```
Callers                                          Backends (normalized to A2A)
─────────────────────────────────                ──────────────────────────────────────
Claude Code (MCP / native mod) ──┐               ┌── openai_responses (Epic 1: n8n Agents,
Antigravity (MCP + hooks)      ──┼──▶ Hotline ───┼──   OpenAI, gateways — brand-agnostic)
Codex CLI (MCP + hooks)        ──┤   (MCP +      ├── interactive peers (Epic 2: hooks +
Web clients (MCP HTTP)         ──┤    A2A 1.0)   │     inbox streams for claude/agy/codex)
A2A 1.0 clients (HTTP / SSE)   ──┘       │       ├── a2a (future: remote A2A 1.0 peers)
                                         ▼       ├── github_dispatch (future: CI runners)
                        kubed-mcp Store / Bus /  └── webhook / redis_queue (future)
                        Docket / Inbox on one
                        STORE_URL (memory:// | redis://)
```

### Phased Epic Structure

| Epic | Scope | Deliverable |
|---|---|---|
| **Epic 0** *(upstream, quick-mcp Epic 8)* | **Store, tasks component, bus** | `kubed.mcp.store.Store` (STO-1–14), `TasksComponent` (TSK-1–8) and `kubed.mcp.bus.Bus` (BUS-1–7) in `kubed-mcp`. Hotline Epic 1 builds on these and writes no store of its own (see §4). |
| **Epic 1** *(first implementation target)* | **Core Hub + MCP (with SEP-2663 tasks) + A2A 1.0 HTTP/JSON-RPC + `openai_responses` backend** | Config-driven YAML (`agents:`), task and context records in the `kubed-mcp` `Store`, backend turns as Docket work, A2A domain model, brand-agnostic OpenAI Responses adapter (multi-turn by `previous_response_id` or `conversation`, HITL approval mapping for OpenAI and n8n), MCP surface (`list_agents`, `send_message`, conditional `get_task`, resources, instructions, skill), A2A 1.0 endpoints (per-agent Agent Cards, JSON-RPC `SendMessage` / `SendStreamingMessage` / `SubscribeToTask` / `GetTask` / `ListTasks` / `CancelTask`), OpenAPI + `/health`, Dockerfile `[telemetry]`. |
| **Epic 2** *(follow-up)* | **Interactive Peer Sessions & Harness Hooks** | Dynamic peer registration/heartbeat (`POST /peers/register`, per-peer `kubed.mcp.queue.Inbox` (QUE-4–6), `check_inbox` tool, `GET /agents` HTTP directory), session-ID ↔ human-alias mapping, Claude Code plugin mod proxying native `Agent` + `SendMessage`, Antigravity (`agy`) plugin hooks, and Codex CLI hooks. |
| **Epic 3+** *(future)* | **Additional Backends** | Native outbound `a2a`, `github_dispatch`, `redis_queue` (KEDA), and `webhook` adapters. |

### Goals, Non-Goals, and Anti-Goals

- **Goals (Epic 1):**
  - Any MCP client (Claude Code, Antigravity, Codex, Claude Web, Gemini Web) can discover configured agents, send single- and multi-turn messages, track/cancel long-running work without timeouts, and handle approval pauses cleanly.
  - Any A2A 1.0 client (or an A2A-capable gateway backend) can discover Hotline's agents via Agent Cards and invoke them using standard A2A 1.0 JSON-RPC.
  - Brand-agnostic `openai_responses` adapter works against n8n standalone Agents (`/agent-webhook/<id>/responses` + `/approvals/...`), gateway proxies, OpenAI's `/v1/responses`, or LiteLLM. The providers differ in how a conversation continues and how an approval is answered; per-agent config names the variant (§5), so no provider is special-cased by URL or brand.
  - Minimal MCP tool count (**2 tools** on `tasks`-capable clients, **3 tools** on legacy clients, **0 tools** when hidden via `?tools=off`).
  - Runs on more than one replica with `redis://`: any replica can answer `GetTask`, wake a waiter, or cancel a turn another replica started.
  - Builds on `kubed-mcp`'s `Store`, `Bus`, `TasksComponent` and Docket rather than writing its own (§4).
- **Non-Goals (Epic 1):**
  - Admin Web UI, TUI, or MCP Apps.
  - Built-in OIDC/Keycloak verifier (edge gateway handles JWT auth in cluster; Hotline supports optional static auth on outbound backends and reads caller identity from transport headers).
  - Vendor-specific auto-discovery (e.g., n8n's proprietary `GET /api/v1/agents` is excluded so the backend stays brand-agnostic).
  - Interactive peer sessions and harness hook plugins (specified in Section 9 so Epic 1's abstractions support them cleanly; implemented in Epic 2).
- **Anti-Goals:**
  - **Model-supplied caller identity:** The LLM never passes `from="claude"` as a tool argument. Caller identity (for task scoping, context isolation, and Epic 2 inboxes) is pinned at the transport layer via headers or query params (`Hotline-Agent` / `?agent=`), matching `Sf-Workspace` (`selenium-flow`) and `Kb-*` (`mcp-kb`). *Caveat:* a header is self-asserted, so caller isolation is only as strong as whatever sets it. In the cluster the edge gateway authenticates the JWT; where tasks must be private between people, the gateway sets `Hotline-Agent` from a token claim and strips the client's own.
  - **Silent degradation from Redis to Memory:** With `STORE_URL=redis://…`, an unreachable Redis fails the boot (`StoreUnavailable` at the store component's start, STO-10), so Kubernetes restarts the pod instead of silently splitting state across memory. Hotline exits non-zero with the masked URL in the message, as selenium-flow does for its store.
  - **Overloaded god-tools or tool bloat:** No per-backend tools (`call_assistant`, `call_n8n`). One uniform A2A-aligned surface regardless of how many agents are configured.

---

## 2. Canonical Domain Model (A2A 1.0 Aligned)

Every backend—whether OpenAI Responses today or interactive harness peers tomorrow—projects into these domain types under `kubed/hotline/domain/`:

### 2.1 `AgentCard` (Directory Entry)

| Field | Type | Notes |
|---|---|---|
| `name` | `str` | Slug matching `^[a-z0-9]([a-z0-9-]{0,62}[a-z0-9])?$`. Unique across static config and dynamic peers. |
| `title` | `str` | Human display name (defaults to `name`). |
| `description` | `str` | Routing description shown to callers and LLMs. |
| `kind` | `Literal["openai_responses", "peer", "a2a", "webhook", "github_dispatch"]` | Adapter type. |
| `status` | `Literal["online", "busy", "offline"]` | Static backends report `online` when `AgentConfig.enabled` is `True`, else `offline`; Epic 2 peers derive from TTL/heartbeat. |
| `skills` | `list[AgentSkill]` | Optional list of `{id, name, description, tags}` for A2A `AgentCard.skills`. |
| `capabilities` | `AgentCapabilities` | `{streaming: bool, multi_turn: bool, approvals: bool, push_notifications: bool}`. `streaming` is what Hotline offers callers, always `true` (§8: status frames come from the store and bus whatever the backend does). Whether the backend itself streams is `metadata.backend_streaming`. |
| `metadata` | `dict[str, Any]` | Non-sensitive display metadata (e.g. `harness`, `workspace` for Epic 2 peers). Never contains credentials or internal URLs. |

### 2.2 `TaskState`

Uses canonical lowercase strings in MCP JSON responses and maps 1:1 to A2A 1.0 protobuf enum names on the A2A wire and to MCP `io.modelcontextprotocol/tasks` states:

| Internal / MCP JSON | A2A 1.0 Wire (`TaskState`) | MCP Tasks Extension (`status`) | Terminal? |
|---|---|---|---|
| `submitted` | `TASK_STATE_SUBMITTED` | `working` | No |
| `working` | `TASK_STATE_WORKING` | `working` | No |
| `input_required` | `TASK_STATE_INPUT_REQUIRED` | `input_required` | No |
| `completed` | `TASK_STATE_COMPLETED` | `completed` | Yes |
| `failed` | `TASK_STATE_FAILED` | `failed` | Yes |
| `cancelled` | `TASK_STATE_CANCELED` *(one L on the A2A wire)* | `cancelled` | Yes |

A2A 1.0 also defines `TASK_STATE_REJECTED` (terminal) and `TASK_STATE_AUTH_REQUIRED` (interrupted). Epic 1 never produces them; the domain enum leaves room for them, and `rejected` is the state a future backend uses for a turn the agent refused outright.

### 2.3 `Part`, `Message`, `Artifact`, and `PendingInput`

Internally, messages and artifacts carry typed `Part` unions that serialize cleanly to both MCP JSON and A2A 1.0 wire shapes:

- **`TextPart`:** `{"kind": "text", "text": str}` (serializes to A2A 1.0 `{"text": str}`).
- **`DataPart`:** `{"kind": "data", "data": Any, "mime_type": str | None}` (serializes to A2A 1.0 `{"data": ..., "mediaType": ...}`; A2A 1.0's `Part` is a `oneof` of `text` / `raw` / `url` / `data` with `mediaType`, `filename` and `metadata` beside it, and has no `kind` discriminator).
- **`Message`:** `{message_id: str, role: Literal["user", "agent"], parts: list[Part], created_at: str}` (A2A wire roles are `ROLE_USER` / `ROLE_AGENT`).
- **`Artifact`:** `{artifact_id: str, name: str | None, parts: list[Part], metadata: dict[str, Any]}`.
- **`PendingInput`:** `{input_id: str, kind: Literal["approval", "question"], prompt: str, options: list[str], metadata: dict[str, Any]}`. One backend response can ask for **several** approvals at once (n8n renders one `approval_request` item per gated tool call), so a task carries a list of them.

### 2.4 `TaskRecord`

| Field | Type | Notes |
|---|---|---|
| `task_id` | `str` | Ordered unique ID (`tsk_<ulid>` or `tsk_<uuid7>`). |
| `context_id` | `str` | Conversation/thread identifier (`ctx_<ulid>`). Groups multi-turn tasks for the same caller & agent. |
| `agent` | `str` | Target agent `name`. |
| `caller` | `str` | Transport-pinned caller ID (from `Hotline-Agent` / `?agent=`, or `"anonymous"` for unpinned MCP / `"a2a"` or pinned `Hotline-Agent` for A2A). |
| `state` | `TaskState` | Current lifecycle state. |
| `version` | `int` | Monotonic integer incremented on every write (inside the `Store.update` mutator), so a waiter can tell "changed since I looked". The compare-and-set itself is the store's (STO-6/7), not this field. |
| `turn` | `int` | Sequence number of the backend turn now running or last run (1 for the first message, +1 per follow-up or approval answer). |
| `runner_key` | `str \| None` | Docket key of the execution running the current turn (§4), so a cancel from any replica can reach it. `None` when no turn runs. |
| `status_message` | `str \| None` | Short progress or error summary (surfaced to MCP `statusMessage` and A2A `TaskStatus.message`). |
| `messages` | `list[Message]` | Ordered turn history (`role: "user" \| "agent"`). |
| `artifacts` | `list[Artifact]` | Structured outputs. |
| `pending_inputs` | `list[PendingInput]` | Non-empty exactly when `state == "input_required"`; each entry is answered separately (§5). |
| `backend_state` | `dict[str, Any]` | Opaque adapter cursor (e.g. `{"response_id": "resp_...", "conversation_id": "...", "approvals": {...}, "sent_turn": 2}`). Never returned to MCP/A2A callers. |
| `created_at` | `str` | ISO-8601 UTC timestamp. |
| `updated_at` | `str` | ISO-8601 UTC timestamp. |

### 2.5 `ContextRecord`

Keyed by **`(caller, context_id, agent)`** → `{caller, context_id, agent, latest_task_id, backend_cursor, updated_at}`. Keying by `caller` as well as `context_id` and `agent` guarantees Caller A cannot guess a `context_id` to read or continue Caller B's backend session (`previous_response_id` or `conversation`). `backend_cursor` holds whichever of the two the agent's `continuity` uses (§5).

---

## 3. Configuration (`config.yaml`, Env, and Flags)

Follows `kubed-mcp`'s `load_config` layered precedence used by `mcp-kb` and `selenium-flow` (`CLI flag > env var > YAML file > default`). Every section sets `model_config = ConfigDict(extra="forbid", hide_input_in_errors=True)` so typos fail boot and rejected values never leak secrets. URLs containing userinfo (`user:pass@host`) are rejected and scrubbed.

> **Important `Dockerfile` note:** Unlike the initial bootstrap Dockerfile, `kubed/hotline`'s production `Dockerfile` must **NOT** bake `ENV TRANSPORT=http HOST=0.0.0.0 PORT=8000` (matching `selenium-flow/Dockerfile`), because `kubed-mcp`'s precedence lets env vars override `serving:` in a mounted `config.yaml`. Keep `ServingSettings` defaults in `config.py` instead.
>
> **Important `main.py` note:** Extend `kubed/hotline/main.py` with `mcp-kb`'s `split_command` (`serve | schema`, defaulting to `serve`) so `hotline --port ...`, `hotline serve ...`, and `hotline schema` all work cleanly.

### Credential References (`EnvRef` / `SecretStr`)

Agent backend tokens support both YAML `EnvRef` (`{env: VAR_NAME}`) and direct env vars (for JSON env overrides). The store's URL is `kubed-mcp`'s built-in `store.url` (`STORE_URL`, a `SecretStr`, STO-2), so a Redis password in it is masked in the boot line (STO-13) and Hotline declares no `redis:` section of its own.

### Example `config.yaml`

```yaml
serving:
  transport: http
  host: 0.0.0.0
  port: 8000
  log_level: INFO
  graceful_timeout: 15

# kubed-mcp's built-in section (STO-2): memory:// in-process, redis:// shared by replicas.
store:
  url: redis://redis.example.com:6379/3
  prefix: hotline        # default: the server's name

# kubed-mcp's TasksComponent section (TSK-3); url defaults to store.url.
tasks:
  concurrency: 20        # Docket worker slots: backend turns + MCP background calls
  execution_ttl: 3600    # seconds Docket keeps a finished MCP task's result

# Hotline's own section.
hub:
  task_ttl: 86400        # 24h retention for task records
  context_ttl: 604800    # 7d retention for multi-turn context cursors
  poll_interval: 1.0     # pollIntervalMs suggested to tasks-capable MCP clients
  default_wait: 30.0     # default foreground wait_seconds for non-tasks MCP clients
  max_wait: 90.0         # hard ceiling on a single foreground MCP wait_seconds

a2a:
  enabled: true          # exposes the Agent Cards and JSON-RPC endpoints
  public_url: https://hotline.example.com
  default_agent: null    # agent whose card is also served at /.well-known/agent-card.json

agents:
# An n8n standalone Agent behind its webhook channel.
- name: assistant
  title: Assistant
  description: General-purpose assistant backed by an OpenAI Responses API endpoint.
  enabled: true
  kind: openai_responses
  url: https://agents.example.com/agent-webhook/assistant/responses
  continuity: conversation         # previous_response_id (OpenAI, default) | conversation (n8n)
  approvals_url: https://agents.example.com/agent-webhook/assistant/approvals
  auth:
    type: bearer         # none | bearer | header
    header: Authorization
    token:
      env: ASSISTANT_TOKEN
  timeout: 300           # seconds per outbound HTTP turn
  stream: false          # n8n's webhook channel refuses stream: true with a 400
  skills:
  - id: general
    name: General Assistant
    description: Answers questions and invokes configured tools and workflows.
# OpenAI's own Responses API: model is required, tools are re-sent every turn.
- name: researcher
  description: Research agent on the OpenAI Responses API.
  kind: openai_responses
  url: https://api.openai.com/v1/responses
  auth:
    type: bearer
    token:
      env: OPENAI_API_KEY
  model: gpt-5
  body:                  # merged into every request body; Hotline's own keys win
    instructions: Answer with sources.
    tools: []
```

### Configuration Sections, Defaults, and Env Mapping

| Section / Item | Env Var | CLI Flag | Default |
|---|---|---|---|
| Config file | `CONFIG_FILE` | `--config-file` | none |
| `agents` | `HOTLINE_AGENTS` (JSON) | `--agents` | `[]` |
| `store.url` / `store.prefix` *(kubed-mcp, STO-2)* | `STORE_URL`, `STORE_PREFIX` | `--store-url`, `--store-prefix` | `memory://`, the server's name |
| `tasks.*` *(kubed-mcp, TSK-3)* | `TASKS_URL`, `TASKS_CONCURRENCY`, `TASKS_EXECUTION_TTL`, ... | `--tasks-*` | `url` = `store.url`; Hotline raises `concurrency` to `20` |
| `hub.task_ttl` | `HUB_TASK_TTL` | `--hub-task-ttl` | `86400` |
| `hub.context_ttl` | `HUB_CONTEXT_TTL` | `--hub-context-ttl` | `604800` |
| `hub.poll_interval` | `HUB_POLL_INTERVAL` | `--hub-poll-interval` | `1.0` |
| `hub.default_wait` | `HUB_DEFAULT_WAIT` | `--hub-default-wait` | `30.0` |
| `hub.max_wait` | `HUB_MAX_WAIT` | `--hub-max-wait` | `90.0` |
| `a2a.enabled` | `A2A_ENABLED` | `--a2a-enabled` | `true` |
| `a2a.public_url` | `A2A_PUBLIC_URL` | `--a2a-public-url` | `None` (falls back to incoming request `base_url`) |
| `a2a.default_agent` | `A2A_DEFAULT_AGENT` | `--a2a-default-agent` | `None` (the sole agent when exactly one is configured) |
| `serving.*` | `TRANSPORT`, `HOST`, `PORT`, `LOG_LEVEL`, `GRACEFUL_TIMEOUT` | `--transport`, ... | `http`, `0.0.0.0`, `8000`, `INFO`, `15` |
| `telemetry.*` | `TELEMETRY_*` | `--telemetry-*` | `kubed-mcp` defaults |
| `delivery.*` | `DELIVERY_*` | `--delivery-*` | `kubed-mcp` defaults |

#### One URL picks the backend

There is no `auto` mode and no DSN helper: `STORE_URL` is `memory://` (the default, in-process burner-redis, lost on restart, one replica only) or `redis://` / `rediss://`. The store, the bus and Docket all read it (STO-2, BUS-2, TSK-3), so a deployment changes one variable to move every piece of state. Running more than one replica on `memory://` is a misconfiguration; `/health` reports the store's scheme so it is visible.

`hotline schema` prints the composed JSON Schema (committed as `config.schema.json` and guarded against drift by tests, matching `mcp-kb`).

---

## 4. State, Wake-ups and Work on `kubed-mcp`

### What Hotline takes from `kubed-mcp`

quick-mcp's Epic 8 (designed 2026-12-02, with Hotline as a named caller) puts the store, the bus, the queue and the tasks component in `kubed-mcp`. Hotline uses them and writes none of its own:

| Need | `kubed-mcp` piece | Requirements |
|---|---|---|
| Task and context records, compare-and-set, expiry | `kubed.mcp.store.Store` (`Inject[Store]`) | STO-1–14 |
| "Task X changed", to whoever waits now, on any replica | `kubed.mcp.bus.Bus` + `Store.update(..., notify=True)` | BUS-1–7 |
| Backend turns as background work with redelivery and cancel | Docket (`Inject[Docket]`), started by the tasks component; Hotline's turn function registered with `TasksComponent(work=[turn])` so every replica's worker knows it | QUE-1–3, QUE-10, TSK-9 |
| MCP tasks, the drain hook, the carried caller | `kubed.mcp.tasks.TasksComponent(before_drain=..., carry=...)` | TSK-1–8 |
| *(Epic 2)* Per-peer inboxes drained over HTTP | `kubed.mcp.queue.Inbox` | QUE-4–9 |

Hotline depends on `"kubed-mcp[tasks,store]"` (a base dependency, not an extra: Hotline can't run without the store) at the release candidate of quick-mcp Epic 8 (kubed-io/quick-mcp#109), which ships, in order, the store (#110), the tasks component (#111) and the bus with BUS-5's `notify=` (#112). The bus is in that release because Hotline is its caller. The inbox (#113) waits for Hotline Epic 2. #112's plan is written from this section once #111 merges, so a change to how Hotline uses `wait_for` or `notify` goes to the quick-mcp orchestrator before then. Today's servers are on `kubed-mcp>=0.8.0,<0.9`; the Epic 8 release is expected to be the next minor. Until it is out, sub-issues 2, 4, 5 and 6 wait; 1 (config) and 3 (backend adapter) don't need it (§10).

> **Why not a Hotline-local store first?** selenium-flow already hand-wrote one, Hotline's first draft wrote a second, and quick-mcp now has the shared one designed. A third copy "ready for extraction" would be extracted into something that already exists. Its specifics also differ: `memory://` is burner-redis, which has no `WATCH`/`MULTI`, so the compare-and-set is a Lua script (STO-7), not the `WATCH`/`MULTI` the draft described.

### Records and keys

All keys sit under the store's prefix (`hotline:` by default, STO-4). Values are JSON (STO-5): the domain models serialize with `model_dump(mode="json")`.

| Key | Value | Expiry | Written by |
|---|---|---|---|
| `task:<task_id>` | `TaskRecord` | `hub.task_ttl`, reset on every write | `Store.put` (create) / `Store.update(..., notify=True)` |
| `ctx:<caller>:<agent>:<context_id>` | `ContextRecord` | `hub.context_ttl`, reset on every write | `Store.update(..., create=True)` |
| `idx:caller:<caller>` | list of `[task_id, created_at]`, newest first, capped at 500 | `hub.task_ttl` | `Store.update(..., create=True)` |
| `idx:ctx:<caller>:<agent>:<context_id>` | list of `task_id`, newest first, capped at 100 | `hub.context_ttl` | `Store.update(..., create=True)` |

- **Creation** writes the task, then prepends to both indexes. An index entry whose task has expired reads as missing through `Store.get_many` and is dropped on the next update of that index. No sorted sets are needed, which matters because the store has none (quick-mcp's design keeps them out of `Store`) and burner-redis lacks `ZREVRANGE` and `ZRANGEBYSCORE … LIMIT`.
- **`ListTasks` / `list_tasks`** read one index and `get_many` the page. Filtering by state happens in Python over at most the cap. A caller with more than 500 live tasks sees the newest 500: stated in the A2A `ListTasks` docs, acceptable for a hub of agents.
- **`Store.keys()`** is never on a request path (it scans the keyspace, STO-9); it is for an admin sweep only.

### Waiting for a change

`wait_for_change(task_id, since_version, timeout)` is `Bus.wait_for(f"changed:task:{task_id}", check, timeout=timeout)` (BUS-4), where `check()` reads the record and returns it when `version > since_version` or the state is terminal or `input_required`, else `None`. The bus listens first and checks second, so a change that lands between the two is never missed. Every task write uses `notify=True` (BUS-5), so a waiter on replica B wakes when a turn on replica A finishes.

### Where a turn runs

A *turn* is one outbound backend exchange: the first message, a follow-up, or the answer to approvals. Every turn runs as **Docket work** keyed `turn:<task_id>:<turn>`, never in a request handler and never in an in-process `TaskGroup`:

| Front door | What it does |
|---|---|
| MCP `send_message`, tasks-capable client (Path A) | `fastmcp-tasks` already runs the tool as a Docket execution. That execution **runs the turn itself**: a task never waits on other work queued to the same Docket (QUE-10), since waiters holding every worker slot deadlock it, and more concurrency doesn't fix that. `runner_key` is that execution's Docket key. |
| MCP `send_message`, other clients (Path B) | Adds `hotline.turn(task_id, turn)` to Docket with key `turn:<task_id>:<turn>`, then waits on the bus in the request, up to the foreground cap. |
| A2A `SendMessage` / `SendStreamingMessage` | Same as Path B; the request waits on the bus as A2A's blocking rules say (§8). |

Consequences the builder must keep:
- **Cancel from anywhere:** cancel sets the record to `cancelled` through `Store.update` (so a racing completion loses or wins atomically) and calls `docket.cancel(runner_key)`, which reaches the worker on whichever replica holds it.
- **Redelivery is not a resend.** Docket delivers at least once: a replica that dies mid-turn has its work redelivered after the lease lapses (`redelivery_timeout`, 5 min by default; leases are renewed while the worker lives). An agent turn is not idempotent, so the guard holds on every path:
  - **The task id exists before the work is deferred.** For a new task, `carry=` (TSK-6, which runs before `fastmcp-tasks` snapshots the request) mints `tsk_…` and carries it as `hotline-carried-task`; Path A's execution creates the record under that id, or finds it on redelivery. Path B and A2A create the record before enqueueing. A continuation names its `task_id` in the arguments.
  - **A turn is claimed, then sent.** The runner claims turn N with one `Store.update`: it sets `runner_key` to its own Docket key and `turn = N` only if no other runner holds the task, then sets `backend_state.sent_turn = N` just before the POST.
  - **A redelivered runner** finds `runner_key` equal to its own key and `sent_turn == turn` with no result. It marks the task `failed` ("interrupted by a restart; send again") and does not send the message a second time. If `sent_turn` is behind `turn`, nothing was sent yet, so it sends normally.
- **Concurrency sizing:** one worker slot per running turn (a Path A call is its own turn). `tasks.concurrency` defaults to 20 in Hotline (kubed-mcp's default is 10), by subclassing the section under its key and passing it in `sections=`, restating `env=` and `arg=` (pydantic drops a redefined field's metadata, and the config refuses a subclass that loses them):
  ```python
  @config("tasks")
  class HotlineTasks(TasksSettings):
      concurrency: int = Field(20, env="TASKS_CONCURRENCY", arg="--tasks-concurrency")
  ```
- **`Docket` resolves only while serving** (QUE-3), so nothing in a component's `start` takes it.
- **Shutdown:** `TasksComponent(before_drain=[hub.stop])` marks turns that cannot finish within the drain as `failed` with a clear message, rather than leaving callers polling a task nobody runs.

### Health and boot

- `/health` includes `store: {scheme: "memory" | "redis", status}`; the URL itself never appears (STO-13).
- With `redis://`, the boot fails on an unreachable Redis (STO-10). With `memory://`, nothing is opened until first use.

### Settled with quick-mcp (2026-12-03)

1. **The bus ships in Epic 8's release** (#112, before the rc), with BUS-5's `notify=`. The inbox is #113, after Hotline Epic 2.
2. **A server raises a component's default by subclassing its section** under the same key (CFG-3, CMP-2), as `HotlineTasks` above.
3. **No task waits on work queued to its own Docket** (QUE-10), which is Path A's rule.
4. **Capability-aware tool visibility** (`HideWithoutCapability`): selenium-flow's `HideApps` and Hotline's `get_task` hiding are the same pattern. Not a blocker; Hotline writes its own middleware first, and it joins the candidates below.

### Candidates for quick-mcp beyond Epic 8

Hotline is the third server on `kubed-mcp`. A survey of selenium-flow and mcp-kb `main` (2026-12-03) found these written once per server, which Hotline would otherwise write a third time. None blocks Hotline Epic 1; each is a proposal for quick-mcp, and Hotline adopts whatever lands first. The quick-mcp orchestrator has taken the table to Dr K to prioritise; this table stays the source.

| # | Candidate | selenium-flow today | mcp-kb today | Hotline needs |
|---|---|---|---|---|
| 1 | **OpenAPI for custom routes**: routes declared with request/response models; `kubed-mcp` serves `/openapi.yaml` + `/openapi.json` and writes/checks the committed file (`python -m kubed.mcp.openapi --write/--check`, as `kubed.mcp.pyroscope` does) | `spec/builder.py` (842 lines, hand-built dict), `routes.py` serves both, `scripts/generate_openapi.py` | `spec/builder.py` (~430 lines), `routes.py`, `scripts/generate_openapi.py` | `/health`, `/agents`, Agent Cards, A2A, `/peers/*`, `/hooks/claude` |
| 2 | **`/health` as a component contribution**: each `Component` adds its status (a `health()` method) and `kubed-mcp` serves the aggregate | `/health`, `/started`, `/ready`, `/info` in `routes.py` | `/health` in `routes.py` | store scheme and status, agents |
| 3 | **Docs generation**: Tools page from the live server, Configuration page from the config schema, Endpoints page from the OpenAPI document, notes overlays, `--check` | `scripts/generate_wiki.py` (572 lines) | `scripts/generate_wiki.py` (666 lines) | `scripts/generate_wiki.py` (126 lines today, growing) |
| 4 | **`scripts/requirements.py`** (runtime/build requirements for the image from `pyproject.toml`) | 86 lines | 93 lines | 75 lines; the three differ only in comments |
| 5 | **The CLI**: `serve` / `schema` subcommands, config errors as a clean non-zero exit, the boot line | `main.py` (boot `SystemExit`) | `main.py` `split_command` (`serve \| schema`) | the same `split_command` |
| 6 | **Logging**: one root handler and format, FastMCP/uvicorn/httpx traffic held back unless `DEBUG` | `configure_logging` + `WIRE_LOGGERS` | `configure_logging` + `TRAFFIC_LOGGERS` | the same, plus `httpx` to backends |
| 7 | **Caller identity**: a header/query identity, optionally verified from an OIDC JWT claim, injected as `Inject[Principal]` and carried into task workers (TSK-6) | `Sf-Workspace`, OIDC issuer/audience/roles in config, `http/auth.py`, `principal.py`, `clients.Carry` | `Kb-*` scope headers | `Hotline-Agent`, with the gateway-claim caveat of §1 |
| 8 | **Masking URL userinfo and secrets** in published text and errors | `urls.without_userinfo`, `redaction.scrub_error` | `config.py` masking helpers | sanitized backend errors (§6.5) |
| 9 | **Progress heartbeats** for a long wait (`report_progress` every N seconds with a message) | `mcp/progress.py`, `mcp/waiting.py` | — | 5 s heartbeats in `send_message` |

Rows 1–4 are the largest duplication (well over 2,000 lines between the two servers) and the most mechanical to share. Row 7 matters most for correctness: today each server trusts its own header in its own way.

---

## 5. First Backend: Brand-Agnostic OpenAI Responses Adapter

Lives in `kubed/hotline/backends/openai_responses.py` implementing the `AgentBackend` protocol (`send`, `answer`, `cancel`).

### Why Config-Driven (No `/api/v1/agents` Auto-Discovery)

`/api/v1/agents` is an **n8n-specific** management API, not an OpenAI or A2A standard. Explicit YAML configuration keeps this adapter brand-agnostic across n8n standalone Agents, AI gateway backends, OpenAI's `/v1/responses`, and LiteLLM.

### What differs between providers (verified)

"OpenAI Responses-compatible" covers real differences. Each is a per-agent setting, never a check on the URL:

| | OpenAI `/v1/responses` | n8n Agent webhook channel (`/agent-webhook/<id>/responses`) |
|---|---|---|
| Continue a conversation | `previous_response_id` | `conversation` (a string or `{id}`); the response carries `conversation.id`. **`previous_response_id` is accepted and dropped**, so sending it alone silently starts a new conversation. An unknown `conversation` is a `404 conversation_not_found`. |
| `model` | required | accepted and dropped |
| `stream: true` | SSE events | **refused**: `400 unsupported_parameter` on `stream` |
| An approval request | output item `{"type": "mcp_approval_request", "id": "mcpr_…", "name", "arguments", "server_label"}`, only when the request configured an MCP tool with `require_approval` | output item `{"type": "approval_request", "id": "<tool call id>", "name", "display_name", "arguments", "supports_session_approval", "url"}`, **one per gated tool call**, after the message item |
| Response `status` while approval is pending | `completed` | `completed` |
| Answering it | a new `POST <url>` with `previous_response_id` and `input: [{"type": "mcp_approval_response", "approval_request_id": "mcpr_…", "approve": true}]`, **re-sending the same `tools`** | `POST <item.url>` with `{"approved": bool, "scope"?: "once" \| "session", "reason"?: str}`; the reply is a full Response (`status: "completed"`, `conversation.id`, `output`). An unknown run answers `404`, an already-answered one `approval_not_found`. |
| New input while an approval waits | — | cancels the waiting tool call; it never runs |
| Cancel a running response | `POST /v1/responses/{id}/cancel`, **background responses only** (`background: true`) | none |

Sources: n8n `packages/cli/test/integration/agents/webhook-channel.api.test.ts`, `…/integrations/__tests__/webhook-responses-api.test.ts` and `@n8n/agents` `APPROVAL_RESUME_SCHEMA` (n8n main, 2026-12); OpenAI's "MCP servers" and "Background mode" guides. Confirm against the n8n version actually deployed before the adapter's sub-issue closes. A gateway in front of n8n must pass `/approvals/...` through as well as `/responses`.

### Agent settings for the adapter

| Setting | Default | Meaning |
|---|---|---|
| `url` | required | The `…/responses` endpoint. |
| `continuity` | `previous_response_id` | Which cursor continues a conversation: `previous_response_id` or `conversation`. |
| `approvals_url` | `None` | Base URL for n8n-style approvals. An item's `url` is **not called as given**: Hotline takes the part after `/approvals/` and joins it to `approvals_url`. n8n builds that URL from its own public webhook base, which is neither the gateway Hotline called nor guaranteed to be trusted with the agent's token; joining keeps the credential on the configured origin. Without `approvals_url`, an `approval_request` item fails the turn with a message naming the setting. |
| `model` | `None` | Sent when set; required by OpenAI. |
| `body` | `{}` | Extra request fields merged into every request (`instructions`, `tools`, `store`, `background`, …). Hotline's own keys (`input`, the cursor, `stream`) win. Re-sending `tools` every turn is what makes OpenAI's approval continuation work. |
| `stream` | `false` | Consume SSE for progress. Only for providers that stream; n8n refuses it. |
| `auth`, `timeout` | none, 300 | As in §3. |

### Outbound Request Construction

- **Endpoint:** `POST <agent.url>`.
- **Headers:** `Content-Type: application/json`, plus auth when `agent.auth.type != "none"`:
  - `bearer`: `<agent.auth.header>: Bearer <token>` (default header `Authorization`)
  - `header`: `<agent.auth.header>: <token>` (e.g. `X-Api-Key`)
- **Body:** `body` from config, then:
  ```json
  {
    "input": "<user message text>",
    "previous_response_id": "<cursor; continuity: previous_response_id, omitted on the first turn>",
    "conversation": "<cursor; continuity: conversation, omitted on the first turn>",
    "model": "<agent.model, omitted when null/empty>",
    "stream": false
  }
  ```
- **SSE Streaming (`agent.stream: true`):**
  - Sends `"stream": true` with `Accept: text/event-stream`.
  - Handles `response.created` (captures `id`), `response.output_text.delta` (buffers text & emits progress via callback), `response.output_item.done` (captures message/approval/custom items), `response.completed`, `response.incomplete`, and `response.failed`.

### Response Normalization → A2A `TaskRecord`

| Responses API Field / Value | Hotline `TaskRecord` Mapping |
|---|---|
| `id` (`resp_...`) | `backend_state["response_id"]`; also the `ContextRecord` cursor when `continuity: previous_response_id` |
| `conversation.id` | `backend_state["conversation_id"]`; also the `ContextRecord` cursor when `continuity: conversation` |
| `status: "queued"` | `state = "submitted"` |
| `status: "in_progress"` | `state = "working"` |
| `status: "completed"` | **First** collect approval items (below). Otherwise `state = "completed"`, extract `output[]` items with `type == "message"` → join `output_text` chunks into the agent `Message`; attach non-text tool/function/structured outputs as `Artifact`s (skip `type == "reasoning"` items). |
| `status: "incomplete"` | **First** collect approval items; otherwise `state = "failed"` with `status_message` from `incomplete_details.reason`. |
| `status: "failed"` | `state = "failed"`, `status_message` from `error.message` (sanitized). |
| `status: "cancelled"` | `state = "cancelled"`. |
| HTTP 4xx/5xx in OpenAI's error shape (`{"error": {"type", "code", "param", "message"}}`, which n8n also uses) | `state = "failed"`, `status_message` from `error.code` and `error.message` (sanitized). |

### Human-in-the-Loop Approvals → `input_required`

Approval items are collected **before** finalizing `completed`/`incomplete`. Each becomes one `PendingInput`:

```json
{
  "input_id": "call-1",
  "kind": "approval",
  "prompt": "Assistant asks to run `Send email` with {\"to\": \"ana@example.com\"}",
  "options": ["approve", "reject"],
  "metadata": {"tool": "send_email", "session_scope": true}
}
```

- `input_id` is the item's `id`. `metadata.session_scope` is n8n's `supports_session_approval`.
- `backend_state["approvals"][input_id]` keeps what the answer needs: `{"kind": "openai" | "n8n", "path": "<part after /approvals/>"}`. Never returned to callers.
- The reply text of the same response (n8n puts a message item before the approvals) is kept as the agent `Message`, so the caller sees what the agent said alongside what it asks.

**Answering.** The caller sends `decision` (and optional `message` as the reason) for one `input_id`, or for the only pending input when there is one. One answer is one turn:
- **`openai`:** `POST <agent.url>` with `previous_response_id`, the configured `body` (its `tools` included) and `input: [{"type": "mcp_approval_response", "approval_request_id": input_id, "approve": decision == "approve"}]`, plus a text item for `message`. The response is normalized as above.
- **`n8n`:** `POST <approvals_url>/<path>` with the agent's auth and `{"approved": decision == "approve", "reason": message}` (`reason` only when rejecting with a message). The reply is a full Response, normalized as above; it may carry further approvals.
- While other inputs stay pending, the task stays `input_required` with the answered one removed.
- A plain `message` (no `decision`) to an `input_required` task is refused for every provider (§6.3): the caller answers the approvals or cancels the task first. *(My call: n8n would accept it and cancel the waiting tool calls, OpenAI's behaviour is unverified, and one rule for both keeps the adapter's branches simple.)* Cancelling an n8n task leaves its approvals pending in n8n until the next input on that conversation cancels them.
- Hotline offers approve/reject per call only. n8n's `scope: "session"` (approve for the rest of the conversation) is a later option, not Epic 1.

### Cooperative Cancellation (Shielded Cleanup)

When a task is cancelled (via MCP `tasks/cancel`, `get_task(cancel=True)`, or A2A `CancelTask`), on whichever replica receives it:
1. `Store.update` sets `state = "cancelled"` unless the task is already terminal; the losing side of a race with completion sees the other's state.
2. `docket.cancel(runner_key)` cancels the running turn wherever it runs (§4).
3. In the turn, `except anyio.get_cancelled_exc_class():` enters `with anyio.CancelScope(shield=True):` for cleanup, then re-raises:
   - Closes the outbound HTTP request. For a synchronous Responses call this is all the cancel there is.
   - When the agent's `body` sets `background: true` and a `response_id` is known, best-effort `POST <agent.url>/<response_id>/cancel` (2 s timeout; `404`/`405` are benign).

---

## 6. MCP Interface Design (Minimal & Capability-Adaptive)

### 6.1 Transport Scoping & Per-Request Headers / Query Params

Uses `kubed-mcp`'s `header_prefix="Hotline"` convention (header beats query param):

| Header | Query Param | Values | Purpose |
|---|---|---|---|
| `Hotline-Agent` | `?agent=` | slug (default `anonymous`) | Pins the caller's identity for task attribution, `ContextRecord` isolation, and (Epic 2) peer inbox routing. |
| `Hotline-Tasks` | `?tasks=` | `auto` \| `off` | Default `auto` (use MCP tasks when the client declares them). Overrides `io.modelcontextprotocol/tasks` handling (`off` strips/disables MCP task deferral and exposes `get_task` in `tools/list`). |
| `Hotline-Tools` | `?tools=` | `on` \| `off` | Default `on`. Set `off` for Claude Code sessions using the native `hotline` plugin mod so MCP tools stay out of model context while remaining callable by name. |
| `Hotline-Resources` | `?resources=` | `on` \| `off` | Standard `kubed-mcp` delivery toggle. |

### 6.2 Tool Surface & Middleware Filtering (`HotlineVisibilityMiddleware`)

**Epic 1 registers 3 tools total — showing only 2 to modern `tasks`-capable clients and 0 with `?tools=off`:**

Following `selenium-flow/mcp/apps.py` (`HideApps`), Hotline registers all 3 tools normally on `QuickMCP` and uses a single **`HotlineVisibilityMiddleware(Middleware)`** implementing `on_list_tools` and `on_call_tool`:
- In `on_list_tools`:
  - Off-request (e.g., `scripts/generate_wiki.py` calling `app.server.list_tools()`): returns **all 3 tools** so generated wiki documentation always documents the full surface.
  - When `Hotline-Tools == "off"`: returns **`[]`** (all tools hidden from `tools/list`, still callable via `_get_tool` / `tools/call`).
  - When client supports `io.modelcontextprotocol/tasks` AND `Hotline-Tasks != "off"`: omits **`get_task`** from `tools/list` (`[list_agents, send_message]` only).
  - Otherwise (legacy/non-tasks client, or `Hotline-Tasks: off`): returns **`[list_agents, send_message, get_task]`**.
- In `on_call_tool`:
  - If `Hotline-Tasks == "off"`: removes the client's per-request `io.modelcontextprotocol/tasks` extension settings so `send_message` runs via Path B rather than returning `CreateTaskResult`. `fastmcp-tasks` 4.2.6 decides on `context.client_extension_settings(TASKS_EXTENSION_ID) is not None` in its own `on_call_tool` (`fastmcp_tasks/extension.py`), so this middleware must run **before** the extension's and touches a FastMCP-internal field: the builder pins it with a test that fails when FastMCP moves it (the same discipline as TSK-4).

| Tool | Visible on `tasks`-capable client | Visible on legacy / non-tasks client | Visible with `?tools=off` | Static `ToolAnnotations` |
|---|---|---|---|---|
| `list_agents` | Yes | Yes | No *(callable)* | `readOnlyHint=True, destructiveHint=False, idempotentHint=True, openWorldHint=False` |
| `send_message` | Yes (`TaskConfig(mode="optional")`) | Yes (capped wait) | No *(callable)* | `readOnlyHint=False, destructiveHint=False, idempotentHint=False, openWorldHint=True` |
| `get_task` | **Hidden** *(uses native `tasks/get` + `tasks/cancel`)* | **Yes** | No *(callable)* | `readOnlyHint=False, destructiveHint=False, idempotentHint=True, openWorldHint=False` |
| *(Epic 2)* `check_inbox` | Yes *(when no hook)* | Yes | No | `readOnlyHint=False, destructiveHint=False, idempotentHint=False, openWorldHint=False` |

> **Why `send_message` instead of `call_agent` or `send_task`?**
> It matches **A2A 1.0's `SendMessage`**, **Claude Code's `SendMessage`**, and **Antigravity's `send_message`** — one verb across every protocol and harness.

### 6.3 Exact Tool Schemas

#### 1. `list_agents`

Discover configured backends (and in Epic 2, live registered peers).

**Inputs:**
```json
{
  "type": "object",
  "properties": {
    "status": {
      "type": "string",
      "enum": ["online", "busy", "offline", "all"],
      "default": "online",
      "description": "Filter agents by availability. Defaults to online."
    },
    "kind": {
      "type": "string",
      "enum": ["openai_responses", "peer", "a2a", "webhook", "github_dispatch"],
      "description": "Optional filter by backend kind."
    }
  },
  "additionalProperties": false
}
```

**Output (JSON text + `structuredContent`):**
```json
{
  "agents": [
    {
      "name": "assistant",
      "title": "Assistant",
      "description": "General-purpose assistant backed by an OpenAI Responses API endpoint.",
      "kind": "openai_responses",
      "status": "online",
      "capabilities": {
        "streaming": true,
        "multi_turn": true,
        "approvals": true,
        "push_notifications": false
      },
      "skills": [
        {"id": "general", "name": "General Assistant", "description": "..."}
      ]
    }
  ]
}
```

#### 2. `send_message`

Send a message to an agent—starting a new task, continuing a conversation (`context_id`), or replying to an `input_required` task (`task_id` + optional `decision`).

Decorated with `task=TaskConfig(mode="optional", poll_interval=timedelta(seconds=config.hub.poll_interval))`.

**Inputs:**
```json
{
  "type": "object",
  "required": ["to"],
  "properties": {
    "to": {
      "type": "string",
      "minLength": 1,
      "description": "Target agent name from list_agents."
    },
    "message": {
      "type": "string",
      "description": "Message text to send. Required unless answering an approval with decision."
    },
    "context_id": {
      "type": "string",
      "description": "Continue an existing multi-turn conversation with this agent."
    },
    "task_id": {
      "type": "string",
      "description": "Target a specific task (required when replying to an input_required pause)."
    },
    "decision": {
      "type": "string",
      "enum": ["approve", "reject"],
      "description": "Approval decision when replying to an input_required approval prompt. With decision, message is the reason given to the agent."
    },
    "input_id": {
      "type": "string",
      "description": "Which pending input the decision answers. Optional when the task has exactly one."
    },
    "wait_seconds": {
      "type": "number",
      "minimum": 0,
      "description": "Foreground clients only: max seconds to wait before returning a working handle (0 returns immediately; clamped to hub.max_wait). Ignored when running as an MCP background task."
    }
  },
  "additionalProperties": false
}
```

**Validation rules:**
- `to` must resolve to an enabled (`online`) agent; disabled agents raise an actionable `ToolError`.
- Must provide non-empty `message` OR `decision`.
- When `task_id` is provided:
  - Must exist, belong to the caller (or, in Epic 2, be addressed to a peer whose ID matches the replier), and have `task.agent == to`.
  - If `task.state` is already terminal (`completed`, `failed`, `cancelled`) or `working`: raise `ToolError` explaining the task cannot accept input in that state (use `context_id` to start a new turn instead).
  - If `task.state` is `input_required` and no `decision` is given: raise `ToolError` naming the pending `input_id`s (answer them or cancel the task).
- **One live task per context:** when `context_id` is given without `task_id` and the context's latest task is `working` or `input_required`, raise `ToolError` naming that task (wait for it, answer it, or cancel it). Two live tasks would fork a `previous_response_id` cursor, and on n8n the new input would silently cancel the old task's approvals. *(My call.)*
- **Unknown context:** a `context_id` with no `ContextRecord` for this caller and agent (never existed, expired, or belongs to another agent) raises `ToolError` (`Context 'ctx_...' not found for agent 'x'; omit context_id to start a new conversation.`). A2A answers the same with `-32602`. When the backend itself has lost the conversation (n8n `404 conversation_not_found`), the task fails with that message and the `ContextRecord` is deleted. *(My call.)*
  - If `decision` is provided when the task has no pending approval: raise `ToolError`.
  - If `decision` is provided without `input_id` while more than one input is pending: raise `ToolError` listing the pending `input_id`s. An `input_id` that isn't pending: raise `ToolError`.
- When `decision` is provided without `task_id`: raise `ToolError` (`"decision requires task_id for an input_required approval task."`).
- `wait_seconds` is clamped to `[0, config.hub.max_wait]` (defaulting to `config.hub.default_wait` when `None`).

**Execution behavior (dual-path):**

- **Path A — Running as an MCP background task (`ctx.is_background_task`):**
  - `TasksExtension` returns `CreateTaskResult` (`resultType: "task"`, `taskId`, `status: "working"`, `pollIntervalMs`) immediately.
  - The Docket execution runs the turn itself (§4: it does not enqueue a second task and wait on it) with **no foreground cap** (`wait_seconds` ignored), reports progress every 5s via `ctx.report_progress(elapsed, None, f"{agent} ({task_id}) working...")`, and returns the `TaskRecord` summary JSON below when done or paused at `input_required`.
- **Path B — Foreground / non-tasks client:**
  - `Hub` adds the turn to Docket (`turn:<task_id>:<turn>`, §4), then calls `wait_for_change(task_id, since_version=..., timeout=wait)` on the bus while emitting 5s MCP progress heartbeats.
  - If the turn reaches `completed`, `failed`, or `input_required` within `wait_seconds`, returns the full result inline.
  - If still `working` at `wait_seconds`, returns cleanly with `state: "working"`, `task_id`, `context_id`, and `status_message: "Still working; call get_task(task_id=...) to poll for completion."` — never throwing a timeout error.

**Output (JSON text + `structuredContent`):**
`reply` is derived as the concatenation of `TextPart`s from the **latest** `role == "agent"` message on the task (or `null` if none yet).

```json
{
  "task_id": "tsk_01J...",
  "context_id": "ctx_01J...",
  "agent": "assistant",
  "state": "completed",
  "reply": "Here is the summary...",
  "artifacts": [],
  "pending_inputs": [],
  "status_message": null
}
```

When `state == "input_required"`:
```json
{
  "task_id": "tsk_01J...",
  "context_id": "ctx_01J...",
  "agent": "assistant",
  "state": "input_required",
  "reply": null,
  "artifacts": [],
  "pending_inputs": [
    {
      "input_id": "call-1",
      "kind": "approval",
      "prompt": "Assistant asks to run `IMDb search` with {\"query\": \"Heat\"}",
      "options": ["approve", "reject"]
    }
  ],
  "status_message": "Waiting for approval: call send_message(to='assistant', task_id='tsk_01J...', decision='approve'|'reject')."
}
```

#### 3. `get_task` *(hidden on `tasks`-capable clients)*

Check status/result of a task, optionally long-poll briefly for completion, or cancel it.

**Inputs:**
```json
{
  "type": "object",
  "required": ["task_id"],
  "properties": {
    "task_id": {
      "type": "string",
      "minLength": 1,
      "description": "Task ID returned by send_message."
    },
    "wait_seconds": {
      "type": "number",
      "minimum": 0,
      "description": "Optional seconds to wait for a state transition before returning (clamped to hub.max_wait)."
    },
    "cancel": {
      "type": "boolean",
      "default": false,
      "description": "If true, request cooperative cancellation of the task."
    }
  },
  "additionalProperties": false
}
```

**Output:** Identical schema to `send_message` output.

### 6.4 MCP Resources & Instructions

- **Resources (optional read-only view):**
  - `agent://<name>` — full A2A `AgentCard` JSON for `<name>`.
  - `task://<task_id>` — full `TaskRecord` JSON (including message history & artifacts; scoped to the owning caller).
- **MCP `initialize` Instructions:**
  - `mcp.instructions(fn)` callback reads `Hotline-Agent` / `?agent=` via `kubed.mcp.request.request_values()` (not `Resolved`) to return concise (<800 chars) guidance naming the caller's pinned identity and available tools (`list_agents`, `send_message`).
- **Bundled Skill (`plugin/` via `mcp.add_plugin`):**
  - A short `hotline` skill (`SKILL.md`) teaching multi-turn `context_id` reuse, handling `input_required` approvals, and polling etiquette.

### 6.5 Error Contract

Errors are always actionable `ToolError` messages (never stack traces or leaked URLs/tokens):

| Condition | Error |
|---|---|
| Unknown agent name | `Unknown agent 'foo'. Available agents: assistant. Call list_agents to inspect.` |
| Disabled agent | `Agent 'foo' is currently offline.` |
| Unknown `task_id` or wrong caller | `Task 'tsk_...' not found.` |
| Invalid `send_message` state/args | Clear validation message (`Provide 'message'...`, `Task 'tsk_...' is already completed...`, `decision requires task_id...`). |
| Backend unreachable / 5xx / timeout | Task transitions to `failed` with sanitized `status_message` (URL userinfo & auth headers stripped); `send_message` returns the failed `TaskRecord` so the caller has the `task_id` and reason. |

---

## 7. Deep Dive: MCP Tasks Extension (`io.modelcontextprotocol/tasks`)

### What Already Exists vs. What Hotline Must Handle

Inspecting `kubed-mcp[tasks]` (`fastmcp-tasks`, implementing **SEP-2663 / MCP 2026-07-28**) established the following server and client capabilities:

| Capability | Status in `fastmcp-tasks` 4.2.6 (via `kubed-mcp[tasks]` 0.8) | Status in Live Clients (Dec 2026) |
|---|---|---|
| `resultType: "task"` (`CreateTaskResult`) | Supported (`TaskConfig(mode="optional"\|"required")`) | Claude Code `2.1.304+` (no longer labelled beta; enabled by Anthropic per kind of session): interactive terminal, Agent SDK and GitHub Actions runs; `-p --input-format stream-json` needs `CLAUDE_AUTO_BACKGROUND_TASKS=1` and must not set `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND=1` or `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS=0`. Non-fork subagents get tasks since `2.1.331`. Claude cloud sessions and claude.ai chats (Pro/Max/Ultra/Team) through claude.ai connectors. Not in Antigravity (`agy` 1.5.22) or Codex CLI (`0.172`, openai/codex#48617 open). Gemini Web: unverified. |
| `tasks/get` polling | Supported (reads Docket state + `statusMessage` from `ctx.report_progress`) | Supported by Claude Code. |
| `tasks/cancel` | Supported (cooperative cancellation of Docket worker) | Supported by Claude Code. |
| `tasks/update` (`input_required` guard loop) | Supported in `fastmcp_tasks.input_loop` via `InputRequiredToolResult` (end-and-reenter without blocking a worker; `InputRequiredToolResult` not yet re-exported by `kubed.mcp.protocol`) | **Interactive Claude Code answers it**: for an `input_required` task it resolves `inputRequests` (`elicitation/create`, `roots/list`) and sends `tasks/update {taskId, inputResponses}`. Under `-p` / the Agent SDK and in VS Code it **cancels** the task instead. Claude Code doesn't call `tasks/result` or `tasks/list`. |
| Distributed Redis backend | Supported (`TasksExtension(url="redis://...")` via Docket) | Server-side only; transparent to clients. |

### Exact Design Decisions for Hotline

1. **The tasks component, not a hand-wired `TasksExtension`.** Hotline passes `TasksComponent(before_drain=[hub.stop], carry=caller_headers, work=[turn])` (TSK-2, TSK-5, TSK-6, TSK-9). Its URL is the store's (TSK-3), so MCP tasks, Hotline's records and Hotline's turns share one `memory://` or `redis://`, and a stray `FASTMCP_DOCKET_URL` can't move them.
2. **No Hotline `tasks.enabled`.** Docket runs Hotline's turns (§4) whether or not a client uses MCP tasks, so the component is always on. Per request, `Hotline-Tasks: off` makes a tasks-capable client get the foreground path.
3. **Carry caller identity into Docket workers:** `carry=` returns `{"hotline-carried-agent": caller}` for each request that may start a task, after stripping any client-sent `hotline-carried-agent` (selenium-flow's `clients.Carry` does the same by hand today). A worker reads the caller with `request_values()` (FAC-9).
4. **Bridging `mcp_task_id` and A2A `task_id`:**
   - `fastmcp-tasks` generates an MCP `taskId` for the execution of one `send_message` call; Hotline generates a durable A2A `task_id` (`tsk_...`) in the store. They are different on purpose: an A2A task outlives one MCP call (it continues across approvals and follow-ups).
   - When `send_message` runs inside a Docket worker (`ctx.is_background_task`), it runs the turn (§4), updates the record, reports progress (`ctx.report_progress` → `tasks/get.statusMessage` naming `tsk_...`), and returns the serialized `TaskRecord` summary JSON.
   - If the client sends `tasks/cancel`, Docket cancels the execution; shielded cleanup (§5) closes the outbound turn and marks the A2A task `cancelled`.
5. **Handling `input_required` cleanly across today's clients:**
   - Parking an MCP task in `input_required` (via `InputRequiredToolResult`) works only where the client answers `tasks/update`. Interactive Claude Code does, and would show the approval as an elicitation; Claude Code under `-p`, the Agent SDK and VS Code **cancel** such a task, and every non-tasks client never sees it. Hotline's callers include headless runners, so one approval path that works everywhere comes first.
   - **Epic 1 rule:** When a backend pauses for approval (`state == "input_required"`), `send_message` finishes its current MCP call/task leg and returns the result with `state: "input_required"` and `pending_inputs` (keeping the A2A task in `TASK_STATE_INPUT_REQUIRED`). The caller replies with `send_message(to=..., task_id=..., decision="approve"|"reject", input_id=...)`.
   - **Later (not Epic 1):** answer approvals natively for clients that handle `tasks/update`: the task parks with an elicitation per pending input (`InputRequiredToolResult`, in `fastmcp.tools.base` as of FastMCP 4.2.6; `kubed-mcp` doesn't re-export it yet). It needs a way to tell an interactive client from a headless one per request, which no request carries today, so it waits for a real need. The tool schema doesn't change.

---

## 8. A2A 1.0 HTTP & JSON-RPC Surface (Epic 1)

Mounted directly on the `QuickMCP` Starlette/ASGI app alongside `/mcp`, `/health`, and `/openapi.yaml`. When `config.a2a.enabled` is `False`, all A2A routes return `404`.

### Caller Attribution on A2A Routes

`caller` on A2A requests resolves in order: `Hotline-Agent` header → `?agent=` query param → authenticated gateway header (if configured later) → `"a2a"`. The same self-assertion caveat as §1 applies.

### Protocol version

A2A 1.0 versions every request with the `A2A-Version` service parameter (a header, or a query parameter), and an empty value **means 0.3** (spec §3.2.6: "Agents MUST interpret empty value as 0.3 version"). The 0.3 wire is not the 1.0 wire with other method names: 0.3 has `kind`-discriminated parts, lowercase states and `configuration.blocking`. So Hotline serves **1.0 only** in Epic 1:
- `A2A-Version: 1.0` (or `1.0.x`): served.
- Empty or any other version: JSON-RPC error **`-32009` `VersionNotSupportedError`**, its message naming `1.0`.
- No v0.3 slash-method aliases (`message/send`, `tasks/get`, …): a 0.3 client can't be served correctly by renaming methods. A 0.3 adapter is a later, separate piece if a real 0.3 client needs one.

### Discovery Endpoints (A2A 1.0 Format)

A2A 1.0 has no directory of agents: an Agent Card is **one** agent, and a card with several `supportedInterfaces` is one agent over several bindings. So each configured agent gets its own card and endpoint:

| Method & Path | Purpose |
|---|---|
| `GET /agents/{name}/.well-known/agent-card.json` | The agent's A2A 1.0 `AgentCard`. `404` for unknown or disabled agents. |
| `GET /.well-known/agent-card.json` | The card of `a2a.default_agent` (or of the sole agent when exactly one is configured); `404` otherwise. |
| `GET /agents` *(JSON, not A2A)* | The roster, for people and tools that want the list (Epic 2's plugin mods read it too). |

Each card carries every field A2A 1.0 requires (`a2a.proto` `AgentCard`): `name`, `description`, `version` (Hotline's package version), `supportedInterfaces: [{"url": "<base>/agents/<name>/a2a", "protocolBinding": "JSONRPC", "protocolVersion": "1.0"}]`, `capabilities` (`streaming` per §8 below, `pushNotifications: false`), `defaultInputModes: ["text/plain", "application/json"]`, `defaultOutputModes: ["text/plain", "application/json"]`, and `skills`. `skills` is required: an agent configured without any gets one synthesized from its `name` and `description`.

*(Base URL resolution: `config.a2a.public_url.rstrip("/")` if set, otherwise derived from incoming `str(request.base_url).rstrip("/")`.)*

### JSON-RPC 2.0 Endpoint

- `POST /agents/{name}/a2a`: the agent is pinned by the URL path (a clean target for agentgateway `spec.a2a` backends).
- `POST /a2a`: the default agent's endpoint, under the same rule as the root card. Hotline does not route by `params.metadata` (non-standard) or `tenant` (A2A's `tenant` is set from the interface the client chose, so it can't pick among agents the card doesn't list).

**Supported A2A 1.0 methods:**

| Method | Behavior & Wire Rules |
|---|---|
| `SendMessage` | Extracts `message.contextId`, `message.taskId`, text parts, and an optional data part `{"decision": "approve" \| "reject", "inputId"?: str, "message"?: str}` → `Hub.send_message(...)`. **Blocking by default** (`configuration.returnImmediately` unset or `false`): the call waits until the task is terminal or interrupted (`TASK_STATE_INPUT_REQUIRED`), as A2A 1.0 §3.2.2 requires, with no Hotline cap (the agent's `timeout` bounds the turn). `returnImmediately: true` returns at once with `TASK_STATE_SUBMITTED` or `TASK_STATE_WORKING`. Honors `configuration.historyLength`. Returns `{"task": Task}`. |
| `SendStreamingMessage` | SSE of `StreamResponse` frames: a `task` first, then `statusUpdate` / `artifactUpdate`, closing after a terminal or interrupted state. |
| `SubscribeToTask` | SSE for an existing task, first frame the current `task` (required by A2A whenever `capabilities.streaming` is true). `-32004 UnsupportedOperationError` on a terminal task. |
| `GetTask` | Loads the record (scoped by `caller`), returns A2A `Task` honoring `historyLength`. Missing or another caller's task: **`-32001`** `TaskNotFoundError`. |
| `ListTasks` | The caller's tasks from its index (§4), filtered by `contextId` and `status`, paged by `pageSize` / `pageToken`. |
| `CancelTask` | Cancels as §5 does; returns the `Task` in `TASK_STATE_CANCELED`. Missing: **`-32001`**; already terminal: **`-32002`** `TaskNotCancelableError`. |
| Push-notification config methods, `GetExtendedAgentCard` | **`-32004`** (`UnsupportedOperationError`); the cards say `pushNotifications: false` and don't claim an extended card. |

`capabilities.streaming` is `true` for every agent: Hotline produces status frames from the store and bus even when the backend doesn't stream, so `SendStreamingMessage` and `SubscribeToTask` always work.

### Operational Endpoints

| Endpoint | Purpose |
|---|---|
| `GET /health` | Readiness probe returning `{status: "ok", service: "hotline", version, store: {scheme, status}, agents: {name: {kind, status}}}`. Always returns `200` while serving. |
| `GET /openapi.yaml` & `GET /openapi.json` | Generated OpenAPI 3.1 contract for `/health`, `GET /agents`, Agent Card discovery routes, and (Epic 2) `/peers/*` endpoints (linted by Redocly in `.github/workflows/lint.yml` and rendered to `wiki/Endpoints.md`). |

---

## 9. Interactive Peer Sessions & Harness Hooks (Epic 2 Architecture)

Epic 1 delivers the core hub, MCP + A2A 1.0 surfaces, and the `openai_responses` backend. **Epic 2** adds live interactive sessions (Claude Code, Antigravity, Codex CLI, and web clients) as first-class `kind: "peer"` agents in the exact same directory and task model.

### 9.1 Peer Registration, Naming, and Inbox HTTP API (Epic 2)

Every harness gives hooks an **immutable session UUID** on `stdin`, but handles human-readable names differently:

- **Canonical peer ID:** `<harness>:<uuid>` (e.g. `claude:8f2a...`, `agy:705c...`, `codex:c31b...`). Hooks always authenticate/poll by canonical ID, so renaming a session never orphans its inbox.
- **Human alias (`name`):** Auto-generated on registration (`<harness>-<repo>-<short4>`, or adopted from the session's title if present), unique in the directory, and renameable anytime.

Minimal HTTP control plane on Hotline for hooks (documented in `/openapi.yaml`). Command hooks for every harness run one small CLI shipped in the package, `hotline hook <harness> <event>`, which reads the harness's stdin JSON, calls these endpoints, and prints that harness's output format; the per-harness quirks below live in it, not in shell scripts:

| Endpoint | Called by | Purpose |
|---|---|---|
| `GET /agents` | Plugin mods (e.g. Claude `session.start`) | Lightweight JSON roster (`list_agents` over HTTP without an MCP handshake). |
| `POST /peers/register` | `SessionStart` (or lazy `PreInvocation`) | Upserts `peer_id`, `harness`, `alias`, `workspace`, `title`, `status`; refreshes TTL (`peer_ttl`, e.g. 5 min). Returns `{peer_id, alias}`. |
| `POST /peers/{peer_id}/heartbeat` | `PostToolUse` / `UserPromptSubmit` | Refreshes TTL, updates `title`/`status`. |
| `POST /peers/{peer_id}/inbox/take` | `hotline hook` (command hooks) | `Inbox.take` (QUE-4) of the peer's box: returns `{messages: [{id, from, task_id, text}]}`, or `204 No Content` when empty. The hook acks with `POST /peers/{peer_id}/inbox/ack {ids}` after printing them, so a hook that dies mid-way gets them again (`retake`, QUE-5). |
| `POST /hooks/claude` | Claude Code `type: "http"` hooks | Speaks Claude's hook protocol as-is: the body is Claude's own hook input (`hook_event_name`, `session_id`, `session_title`, …; it can't be customised), and the answer is hook-output JSON (`hookSpecificOutput.additionalContext`) or an empty `204`. Lets Claude Code skip a command hook entirely. |
| `POST /peers/{peer_id}/reply` | Reply hook / tool | Posts an agent reply back to `task_id`, completing the sender's A2A `TaskRecord` through `Store.update(notify=True)`, which wakes its waiters over the bus (§4). |
| `DELETE /peers/{peer_id}` | `SessionEnd` | Marks peer `offline` cleanly. |

*(Caller authorization for Epic 2 peer replies: when a peer replies to an incoming task where `task.agent` equals that peer's `alias` or `peer_id`, `Hub` permits the write even though `caller != task.caller`, and hooks include `peer_id` or call `POST /peers/{peer_id}/reply` rather than relying on a static MCP header.)*

### 9.2 Provider 1: Claude Code (`claude`) — Native Proxy Mod + Lifecycle Hooks

#### A. Native Illusion: Proxying `Agent` and `SendMessage` in a Mod

Claude Code's `Agent` tool takes a `subagent_type`; the available types reach the model in a system message, populated by `$.agent.register(...)` and filtered by `on('agent.offer', ...)`. (Claude Code also has `ListAgents` and a cross-session `SendMessage {to, message}` since `2.1.224`, but those address Claude sessions, not Hotline agents.) A `hotline` Claude plugin mod (`hooks/hooks.json` `"modules": ["./register.ts"]`) makes remote Hotline agents behave like native subagents with **zero extra MCP tools** (`?tools=off` on the `hotline` MCP server):

1. **Roster Discovery (`session.start` + periodic refresh + `/hotline` command):**
   - Calls `GET /agents` via `$.http.fetch` using the session/runner token (`$.http.fetch` returns `text`; there is no `.json()`).
   - Registers each remote agent via `$.agent.register({ name: card.name, description: card.description, prompt: '<unused — intercepted>' })` → appears to Claude as `hotline:<name>`. Names must match `[A-Za-z0-9_-]{1,64}`, which Hotline's slug rule satisfies.
   - Uses `on('agent.offer', ...)` to return `{ isOffered: false }` for any `hotline:*` agent that goes offline. This is the only way to drop one: a registered agent can't be unregistered.
   - Registers `/hotline` via `$.command.register` to refresh the roster or rename the session alias.

2. **Dispatch Interception (`on('tool.call', { tool: 'Agent' })`):**
   - Non-`hotline:` `subagent_type` → `return next(e)`.
   - `hotline:<agent>` → **short-circuits `next(e)`** and calls Hotline `send_message` with `Hotline-Agent: claude:<session_id>`, returning `{ result: ... }` with the reply (or a `hotline:<task_id>` handle + background poll if async).
   - *(Pre-Epic 2 spike required: a `tool.call` handler may return `{ result }` without calling `next`, but core validates it against the `Agent` tool's output schema, so the exact shape must be proven on the installed version.)*

3. **Follow-up Interception (`on('tool.call', { tool: 'SendMessage' })`, or the `session.send` hook):**
   - Non-`hotline:` `to` → `return next(e)`.
   - `hotline:...` → **short-circuits `next(e)`**, resolving `to` (`hotline:<task_id>` handle or `hotline:<agent>`), and routes to Hotline `send_message`.
   - *(Spike: the mods type file on anthropics/claude-code main also has a `session.send` hook returning `{ isDelivered }`, a cleaner interception point, and `$.prompt.submit({ text, wait: false })`, which could push inbound messages into a running turn without polling hooks. Neither is confirmed on the installed `2.1.332`; prefer them if they are.)*

#### B. Inbound Message Delivery & Session Naming in Claude Code

| Lifecycle Event | Handler | Exact Action |
|---|---|---|
| `SessionStart` | `classic.SessionStart` / `command` | Reads `session_id` and `session_title` from the hook input (the transcript's `custom-title` / `ai-title` lines are needed only for the generated title); calls `POST /peers/register`; returns `{ sessionTitle }` if newly assigned (honoured on startup, resume and fork only) + `additionalContext`. |
| `UserPromptSubmit` | `classic.UserPromptSubmit` / `http` (`POST /hooks/claude`) / `command` | Takes unread messages for `claude:<session_id>`; returns `hookSpecificOutput.additionalContext` when there are any, and syncs a changed `session_title`. |
| `PostToolBatch` | `classic.PostToolBatch` / `command` | Drains inbox mid-turn (the pattern proven in headless runner channel hooks) and injects unread messages as `additionalContext` before the next model step. |
| `Stop` | `classic.Stop` / `command` | Checks `stop_hook_active` first (`if (input.stop_hook_active) return {}` to avoid infinite loops), then drains once; blocks stop once (`decision: "block"`, which requires a `reason`) if urgent unread mail arrived. |
| `SessionEnd` | `classic.SessionEnd` / `command` | Best-effort `DELETE /peers/claude:<session_id>` (SessionEnd hooks share a 1.5 s budget, so fire and forget). |

### 9.3 Provider 2: Google Antigravity (`agy`) — Plugin Hooks (`hooks.json`)

Antigravity supports declarative plugins (`plugin.json` + root `hooks.json` + `mcp_config.json` + `skills/`) with synchronous **`type: "command"` hooks only** and **camelCase JSON**. The hook process runs in the folder holding `hooks.json`, while the stdin `cwd` field is the agent's working directory. `hooks.json`'s top-level keys are hook names, each wrapping its events.

- **Outbound:** Calls Hotline MCP tools directly (`list_agents`, `send_message`, `get_task`).
- **Inbound & Session Naming:**
  - `SessionStart`: Reads `conversationId` + `workspacePaths`; calls `POST /peers/register` (adopting the title from `product.v1.ConversationService/GetConversation`, sent with the `x-antigravity-csrf-token` header: `annotations.title`, else `state.summary`. The docs give `ANTIGRAVITY_LS_ADDRESS` / `ANTIGRAVITY_CSRF_TOKEN` to the agent's shell commands; whether hooks get them is unverified, so the workspace fallback must work alone); emits `injectSteps` (`systemMessage`).
  - **`PreInvocation`** *(fires before every model step, including mid-turn)*: Lazily registers resumed chats; takes unread messages (`1s` fail-open); if unread messages exist, outputs `{"injectSteps": [{"systemMessage": {"systemMessage": "...", "metadata": {"user_markdown": "📩 **Hotline message from `<from>`**"}}}]}`.
  - `Stop`: Checks `continuationActive` first; if clear and unread mail arrived, returns `{"decision": "continue", "reason": "..."}`. *(No `SessionEnd` event exists in Antigravity, so peer TTL handles cleanup.)*

### 9.4 Provider 3: OpenAI Codex CLI (`codex`) — Lifecycle Hooks (`hooks.json`)

Codex CLI (`0.172+`) reads `~/.codex/hooks.json` with the events under a top-level `"hooks"` object, **`type: "command"`** (or `mcp_tool`) handlers, and snake_case stdin (`session_id`, `transcript_path`, `cwd`; `turn_id` on turn-scoped events only). Plain stdout is injected as context only for `SessionStart` and `UserPromptSubmit`; other events must print JSON.

- **Outbound:** Connects to Hotline in `~/.codex/config.toml` (`[mcp_servers.hotline]`) and invokes MCP tools directly.
- **Inbound & Session Naming:**
  - `SessionStart`: Registers `codex:<session_id>` with `POST /peers/register`; writes Hotline alias to `stdout`.
  - `UserPromptSubmit`: Takes unread messages; writes them to plain `stdout`.
  - `PostToolUse` (`matcher: ".*"`): Rate-limited drain (once every ~3 s via a `$TMPDIR` timestamp file) for mid-turn delivery, printing `{"hookSpecificOutput": {"additionalContext": "..."}}` (plain stdout is ignored here).
  - `Stop`: Final drain + `online` heartbeat; with unread mail it prints `{"decision": "block", "reason": "<messages>"}`, which continues the turn with `reason` as a new prompt. *(Headless `codex exec` uses `--dangerously-bypass-hook-trust` or pre-trusted user hooks.)*
  - `SessionEnd`: Best-effort `DELETE /peers/codex:<session_id>`.

### 9.5 Provider Comparison Summary

| Capability | Claude Code (`claude`) | Antigravity (`agy`) | Codex CLI (`codex`) | Web Clients (Claude / Gemini) |
|---|---|---|---|---|
| **Outbound mechanism** | Native `Agent` + `SendMessage` via plugin mod (`?tools=off`), OR direct MCP tools | Direct MCP tools | Direct MCP tools | Direct MCP tools |
| **Mid-turn inbound injection** | `PostToolBatch` + `UserPromptSubmit` + `Stop` | `PreInvocation` (`injectSteps`) + `Stop` | `UserPromptSubmit` + rate-limited `PostToolUse` | Pull only (`check_inbox` / `get_task`) |
| **Canonical session key** | `claude:<session_id>` | `agy:<conversationId>` | `codex:<session_id>` | Transport-pinned `?agent=<name>` |
| **Human title source** | `session_title` in hook input | `ConversationService` (or workspace fallback) | Workspace fallback | Query param / header |
| **MCP `tasks` extension** | `2.1.304+` (`tasks/get`, `tasks/cancel`; `tasks/update` interactive only; subagents since `2.1.331`) | Fallback (`get_task` visible) | Fallback (`get_task` visible) | Claude.ai: tasks through connectors; Gemini: unverified |

---

## 10. Proposed Epic 1 Breakdown (GitHub Issues & Sub-Issues)

Each sub-issue is one focused, testable PR into the Epic's family branch (`issue-<epic>`), reminding implementers to keep `kubed/` PEP 420 (`no __init__.py`) and update `[tool.setuptools].packages` in `pyproject.toml` (`tests/test_packaging.py` enforces both). **Waits on** names the quick-mcp Epic 8 issue a sub-issue needs released first. Epic 8 is built in quick-mcp by its own agent flow, not by this epic; Hotline's part is to wait for it and to tell the quick-mcp orchestrator before #111 merges if its use of the bus changes. Sub-issue 2 moves the dependency to the Epic 8 release. Sub-issues 1 and 3 need nothing and can start now.

- **Epic 1:** *Core Hub, A2A 1.0 + MCP Surface, and OpenAI Responses Backend*
  1. **Sub-issue 1 — Config schema and CLI subcommands.** *Waits on: nothing.*
     - Bump `kubed-mcp` to `>=0.8.0,<0.9` (as selenium-flow and mcp-kb are) in the dependency, the `telemetry` extra and `test_packaging`'s guard.
     - `kubed/hotline/config.py` on `kubed-mcp`'s `load_config`: Hotline's `hub`, `a2a` and `agents` sections (`AgentConfig` with `enabled`, `auth`, `continuity`, `approvals_url`, `model`, `body`, `stream`, URL userinfo rejection, slug rule). `store` and `tasks` are `kubed-mcp`'s and arrive with the Epic 8 upgrade; until then the schema has neither.
     - `main.py` with `split_command` (`serve | schema`, as mcp-kb's); `config.schema.json` + drift test + `examples/config.yaml`; drop the baked `ENV TRANSPORT/HOST/PORT` from the Dockerfile.
  2. **Sub-issue 2 — Domain model and records.** *Waits on: quick-mcp#110 (`Store`).*
     - Move `kubed-mcp` to the Epic 8 release candidate (`kubed-mcp[tasks,store]`).
     - `kubed/hotline/domain/` (`AgentCard`, `TaskRecord` with `version`, `turn`, `runner_key`, `pending_inputs`; `ContextRecord`; `TaskState`; `Part`, `Message`, `Artifact`, `PendingInput`) and `kubed/hotline/records.py`: create/update/get/list over `Store` with the key layout and index records of §4. Tests run on `memory://` and on a real Redis (the STO-14 pattern), covering expiry, compare-and-set under racing writers, index caps and pruning, and caller isolation.
  3. **Sub-issue 3 — `openai_responses` backend adapter.** *Waits on: nothing.*
     - `kubed/hotline/backends/` (`AgentBackend` protocol, `BackendRegistry`, `OpenAIResponsesBackend` over `httpx.AsyncClient`): both `continuity` modes, the `body` merge, optional SSE, approval collection for both item shapes with the `approvals_url` join rule, answers for both, error-shape mapping, shielded cancellation.
     - Tested against in-process mock ASGI servers that reproduce §5's table: an n8n-like server (drops `previous_response_id`, refuses `stream`, emits several `approval_request` items, answers `{approved}`, `404 conversation_not_found`) and an OpenAI-like one (`mcp_approval_request`, `mcp_approval_response`, background cancel).
  4. **Sub-issue 4 — Hub and MCP surface.** *Waits on: the quick-mcp Epic 8 rc (#111 `TasksComponent`, #112 bus).*
     - `kubed/hotline/hub.py`: directory lookup, task creation and continuation, turns as Docket work (§4: Path A runs the turn in its own execution, Path B and A2A enqueue `turn:<task_id>:<turn>`), `sent_turn` redelivery guard, cancel by `runner_key`, `before_drain` stop.
     - `TasksComponent(carry=..., before_drain=..., work=[turn])`, the `HotlineTasks` section, `HotlineVisibilityMiddleware` (ordered before the tasks extension, §6.2), `list_agents` / `send_message` / `get_task`, `agent://` and `task://` resources, instructions, bundled `hotline` skill. Remove `hello-world`. Update `scripts/generate_wiki.py` (`Tools.md`, `Configuration.md`).
  5. **Sub-issue 5 — A2A 1.0 surface, `/openapi.yaml`, `/health`.** *Waits on: sub-issue 4.*
     - Per-agent cards and `POST /agents/{name}/a2a`, the default-agent root card and `/a2a`, `GET /agents`; `A2A-Version` handling (`-32009`); `SendMessage` (blocking per A2A 1.0, `returnImmediately`), `SendStreamingMessage`, `SubscribeToTask`, `GetTask`, `ListTasks`, `CancelTask`, `-32001` / `-32002` / `-32004`.
     - `/health` with store scheme and agent status; `GET /openapi.yaml` + `/openapi.json` + `scripts/generate_openapi.py` + Redocly lint in `.github/workflows/lint.yml` + `Endpoints.md` in `generate_wiki.py`.
     - Conformance check against the A2A project's own SDK client (`a2a-sdk`) as a test dependency, so "A2A 1.0" is tested by someone else's reading of the spec, not only ours.
  6. **Sub-issue 6 — Packaging and end-to-end tests.** *Waits on: sub-issue 5.*
     - `kubed-mcp[tasks,store]` is a base dependency (Hotline always needs the store, STO-12, and pydocket already requires `redis` unconditionally); the image adds `--extra telemetry`. A clean wheel install carries no `pyroscope`.
     - In-process ASGI tests across MCP (tasks-capable and legacy clients) and A2A JSON-RPC/SSE against the mock backends, on `memory://`, plus a two-replica test on one Redis: a task started on replica A is read, woken and cancelled from replica B.

---

## 11. Explicit Design Calls & Checkpoints

Items settled as our explicit design calls (easy to override before filing):
- **Bootstrap `hello-world` tool removal:** Replaced by `list_agents`, `send_message`, and conditional `get_task` in Sub-issue 4 so the production tool surface stays minimal.
- **Build on quick-mcp Epic 8, not a local store:** Hotline's state, wake-ups and work are `kubed-mcp`'s `Store`, `Bus` and Docket (§4). Sub-issues that need them wait for the release.
- **Turns are Docket work keyed by task and turn:** so any replica can cancel, and a redelivered turn fails instead of re-sending.
- **HITL `input_required` in Epic 1:** Completes the current MCP call/task leg with `state: "input_required"` and resumes via `send_message(task_id=..., decision=..., input_id=...)`, because headless Claude Code, the Agent SDK and VS Code cancel a parked task and other clients never see one (§7).
- **Provider differences are config, not detection:** `continuity`, `approvals_url`, `body`, `stream` per agent.
- **Approval URLs are joined to `approvals_url`, never followed:** the agent's credential only goes to the configured origin.
- **No n8n `/api/v1/agents` discovery:** Kept strictly config-driven so `openai_responses` stays vendor-neutral.
- **A2A 1.0 only, one card per agent:** `A2A-Version` other than 1.0 gets `-32009`; no 0.3 aliases; no routing by metadata. A2A `caller` defaults to `"a2a"` (or `Hotline-Agent` when supplied).
- **A2A blocking means blocking:** no Hotline cap on a blocking `SendMessage`; `returnImmediately` is the client's way out.
- **Drop baked `ENV TRANSPORT/HOST/PORT` in `Dockerfile` (Sub-issue 1):** Matches `selenium-flow` so container config files aren't silently shadowed by image defaults.

---

## 12. Review log

What the 2026-12-03 review changed, and why. Everything below was checked against a primary source named in the status note.

| Was | Now | Why |
|---|---|---|
| Hotline-local `TaskStore` (Memory + Redis `WATCH`/`MULTI`), `store.backend: auto`, a `redis:` section, `kubed-mcp>=0.6,<0.7` | `kubed-mcp`'s `Store`, `Bus`, `TasksComponent`, Docket on one `STORE_URL`; the Epic 8 release | quick-mcp's Epic 8 designs exactly these with Hotline as a caller; sf and kb are already on 0.8; `memory://` (burner-redis) has no `WATCH`/`MULTI` |
| ZSET indexes per caller/context | capped JSON index records via `Store.update` | the store has no sorted sets, by design; burner-redis lacks `ZREVRANGE` |
| Turns in a Hub-owned `anyio` TaskGroup | Docket work keyed `turn:<task_id>:<turn>`; Path A runs its turn in its own execution | cancel from any replica; no waiter-holds-a-slot deadlock; at-least-once redelivery needs a no-resend guard |
| n8n continues by `previous_response_id`; approvals `POST approvals_url {session_id, approval_id, decision}` | `continuity: conversation`; `approval_request` items with a `url`, answered `{approved, reason}`; several per response | n8n's webhook channel source: drops `previous_response_id`, refuses `stream`, emits one `approval_request` per gated call |
| One `pending_input` | `pending_inputs` + `input_id` on `send_message` | multiple approvals per response |
| Cancel via `POST /responses/{id}/cancel` | only for OpenAI background responses; otherwise close the request | OpenAI background-mode guide |
| `TASK_STATE_CANCELLED` | `TASK_STATE_CANCELED` | `a2a.proto` |
| `configuration.blocking`, capped at `max_wait` | `returnImmediately`; blocking waits to terminal/interrupted | A2A 1.0 §3.2.2 |
| v0.3 slash aliases accepted | 1.0 only; `-32009` otherwise | empty `A2A-Version` means 0.3, whose wire differs beyond method names |
| Hub card aggregating agents; `POST /a2a` routed by `params.metadata.agent` | one card per agent; root card = default agent; `GET /agents` roster | an A2A card is one agent; metadata routing is non-standard |
| No `SubscribeToTask` | added | required when `capabilities.streaming` is true |
| Card missing `version`, `defaultInputModes`/`OutputModes`; `skills` optional | all present; a skill synthesized when none configured | required fields in `a2a.proto` |
| `StoreUnavailable` → exit code 3 "matching selenium-flow" | boot fails non-zero | sf raises `SystemExit(message)` (exit 1) |
| Claude Code tasks "beta, main session only", no `tasks/update`, not on claude.ai | `2.1.304+`; subagents since `2.1.331`; interactive answers `tasks/update`, headless cancels; claude.ai via connectors | Claude Code docs and CHANGELOG to `2.1.334` |
| "No `ListAgents` built-in" | `ListAgents` / `SendMessage` exist (sessions, not Hotline agents) | `2.1.224` |
| `type: "http"` hook posting `{peer_id}` to `/peers/inbox/drain`, answered `{messages}` | `POST /hooks/claude` speaking Claude's hook protocol | an http hook's body is Claude's hook input and can't be customised |
| Codex: root-level event keys, plain stdout everywhere, no SessionEnd | events under `"hooks"`, JSON output except SessionStart/UserPromptSubmit, `SessionEnd` exists | developers.openai.com/codex/hooks |
| Antigravity: `cwd` = hooks dir; `ConversationService/GetConversation` via env | process cwd vs stdin `cwd`; `product.v1.ConversationService/GetConversation` + `x-antigravity-csrf-token`; env in hooks unverified | `agy` 1.5.22 shipped docs |
| Caller identity "pinned at the transport layer" | same, with the self-assertion caveat | a header proves nothing unless the gateway sets it |

**Builder check (same day).** A fresh reader planned Epic 1 from this document. Its questions were settled as follows; the items marked *my call* are open to Dr K's override:

- **Packaging:** `kubed-mcp[tasks,store]` is a base dependency, since the store is required and pydocket brings `redis` anyway. Sub-issue 1 bumps to 0.8 now.
- **Streaming:** a card's `streaming` is always `true` (Hotline's own frames), and the backend's own streaming is `metadata.backend_streaming`.
- **`Hotline-Tasks`:** takes `auto | off` only.
- **One live task per context.** *My call.*
- **A plain message to an `input_required` task is refused.** *My call.*
- **An unknown or expired `context_id` is an error.** *My call.*
- **The context index includes the agent.**
- **No resend on redelivery:** the task id is minted in `carry=` before the work is deferred, and a turn is claimed by `runner_key` before it is sent.

## Open questions for Dr K

- **Cancel without `get_task` (Epic 7, MCP-8, MCP-18).** With one tool, a cancel has nowhere to
  go. Ruled for now, *(proposed)*, and marked Open in MCP-8 and MCP-18 on #63's branch:
  `send_message(task_id=…, decision="cancel")`, beside approve and reject; waiting is
  `a2a://tasks/{id}?wait=<seconds>`. `get_task` still cancels today (its `cancel` flag). Confirm,
  or pick another shape.
