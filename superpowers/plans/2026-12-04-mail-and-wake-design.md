# Mail and wake design (2026-12-04)

> **History.** A brainstorm with Dr K on 2026-12-04, held in the cluster's agent-flow radar
> session, on how a message reaches an agent that may not be running, then checked against the
> session's whole thread by a second reader and against the sources by two research passes. Its
> requirements are in the spec, those built without a mark and the rest as *(proposed)*:
>
> - the new [Mail](mail) area (MAIL-1 to MAIL-20);
> - the new [Responses binding](responses-binding) area (RSB-1 to RSB-11);
> - [Members](members): MBR-1 to MBR-3, MBR-5, MBR-15 to MBR-22;
> - [A2A](a2a): A2A-2, A2A-5, A2A-7, A2A-9, A2A-15, A2A-17 to A2A-23;
> - [Domain](domain): DOM-1, DOM-3, DOM-8, DOM-9; [State](state): STA-1's keys;
> - [Config](config): CFG-4, CFG-8, CFG-9, CFG-13 to CFG-16, and `conversations_url`;
> - [Backends](backends): BCK-1, BCK-4, BCK-5, BCK-10, BCK-16, BCK-22, BCK-24 to BCK-30;
> - [MCP surface](mcp-surface): MCP-1, MCP-3, MCP-4, MCP-11, MCP-20, MCP-23 to MCP-28 (§3.14,
>   added later the same day).
>
> **Overtakes:** in [2026-12-03-hotline-design](2026-12-03-hotline-design), Epic 3's
> `github_dispatch`, `redis_queue` and `webhook` backends (§1) become wake events that something
> outside Hotline answers (§4 here). The outbound `a2a` backend stays.
>
> **Extended by [2026-12-08-tenants-and-mesh-design](2026-12-08-tenants-and-mesh-design):** every
> box, wake, bus topic and task here lives inside an A2A tenant (TNT), and §3.1's namespace says
> where an agent's name comes from and bounds nothing.
>
> **Renamed later the same day (§3.15):** what this design calls a *peer* is a **member** in the
> spec (`MBR-*`, `hotline member join`, `/members/*`, the `members` config section). This page keeps
> its original words.
>
> **Built since:** members (MBR-1 to MBR-3, MBR-15 to MBR-22) and boxes and mail (MAIL-1 to MAIL-6,
> MAIL-15, and MAIL-16's `expire:` timer), then wakes (#16: MAIL-7 to MAIL-10, MAIL-17, MAIL-18,
> MAIL-20, MAIL-21 and MAIL-19's wake channels; A2A-19's `params.wake` stays proposed). Claude Code's hooks are built
> (#18: MBR-6, MBR-8, MBR-16's binding, MBR-19's `hotline hook`, MBR-21's key file and MBR-22's
> notice); Antigravity's and Codex's are not, nor MBR-9's `POST /hooks/claude`. The bus's `send` and
> `task.<caller>` are not planned; the `a2a` backend and the Responses binding are still
> *(proposed)*.
>
> **Not planned (2026-12-09, Dr K):** the bus's `send` and `task.<caller>` (§4 here; MAIL-11 to
> MAIL-13, `bus_ingress`) are dropped: nothing outside Hotline writes into its store or bus, "like
> adding to a DB and bypassing the API". Apps send over A2A on HTTP and watch with SSE; the wake
> topics stay, internal to Hotline.
>
> **Overtaken:** by the repo's `docs/superpowers/plans/2026-12-08-messages-not-replies.md` (MAIL-3,
> MAIL-5, MBR-5): there is no reply, an answer is a send. `undelivered_ttl` is
> `members.answer_timeout` for the task and `members.message_ttl` for the message, and "never picked
> up" is a task that `failed` with `no answer from <agent>`. `peer_key`, `peer_token` and `PEER-*`
> are `member_key`, `member_token` and `MBR-*`. The tenants design
> (2026-12-08-tenants-and-mesh-design) overtakes §3.1's reading of a namespace, and the
> resources-first design (2026-12-08-resources-first-design) overtakes §3.14's `list_agents` and
> `get_task`; both live on later wiki branches. Read the spec, not §3.1 to §3.3. **Do not execute:
> this design is history.**
>
> Calls marked *(my call)* are the writer's, not Dr K's, and are open to his correction.

## 1. Intent

Hotline is how anything sends a message to any agent, and it depends on neither n8n nor GitHub.
Dr K's picture: his Claude Code in code-server, Claude Code on his work laptop, Gemini in the
browser, an agent hosted on kagent, and a Claude Code or Antigravity turn on a GitHub Actions
runner can all message each other, as A2A intends.

Two things make that hard:

- Most of those agents can't run an HTTP server. A CLI session gets mail through its harness's
  hooks, and a runner turn exists only while its job runs.
- An agent may not be running when its message arrives, and something has to start it.

The cluster's agent flow (n8n) keeps its own part. It knows why a comment on an issue matters and
which agent it is for, which A2A can't express. It decides who gets a message and asks Hotline to
deliver it. Hotline stores the message, signals that the addressee needs waking, and hands the
message over when the agent asks for its mail. Something else does the waking: an n8n workflow
that dispatches a GitHub workflow, a KEDA scaler, or kagent.

## 2. What A2A 1.0 says (researched 2026-12-04)

Read from a2a-protocol.org (spec 1.0.0 and its topic pages), kagent's docs and repository,
agentgateway's docs, and a2abridge.

- **How a message travels.** Request and response: the sender is a client and calls the receiving
  agent's URL from its Agent Card. A2A 1.0 has three protocol bindings, and a card lists the ones
  an agent serves (`supportedInterfaces[].protocolBinding`):
  - JSON-RPC 2.0 over HTTP: one `POST` endpoint, the method in the body;
  - gRPC: the same methods;
  - HTTP+JSON: the same methods as paths, such as `POST /message:send`.

  Streaming is Server-Sent Events on the HTTP bindings and server streaming on gRPC. WebSocket is
  not a binding. Webhooks appear only as push notifications, server to client. Hotline serves
  JSON-RPC (A2A-5); peers sit behind it, so how a message reaches a session (inbox and hooks) is
  outside A2A.
- **Offline agents.** The spec has nothing on offline, sleeping or woken agents: no inbox, no
  queue, no store-and-forward, no scale-from-zero. The remote agent is assumed reachable. The
  nearest text is generic: temporary-failure codes and `Retry-After`.
- **Send.** `SendMessage` blocks until the task is terminal or interrupted, unless
  `configuration.returnImmediately` is `true`. A task in `TASK_STATE_SUBMITTED` is "submitted and
  acknowledged", so a stored message that nobody has picked up fits that state. The spec has no
  state for "never picked up".
- **Push notifications.**
  - **Flow:** `taskPushNotificationConfig` in a send, or `CreateTaskPushNotificationConfig`
    later, gives the server a webhook. The server POSTs a `StreamResponse` there on each
    update. It runs server to client only.
  - **Server duties:** it MUST authenticate to the webhook and SHOULD guard against SSRF.
  - **Webhook duties:** it checks `token` and guards against replay.
- **Peers.**
  - **Direction:** A2A is client to server. An agent that receives messages must itself be an
    A2A server, or have one stand in for it.
  - **Discovery:** the Agent Card at `/.well-known/agent-card.json`, curated registries (no
    standard API) or direct configuration.
- **kagent.**
  - **Routing:** its controller serves A2A per agent at `/agents/{namespace}/{name}` (gRPC uses
    `tenant` = `namespace/name`).
  - **State:** sessions are A2A contexts, kept in PostgreSQL. Get and List read stored state
    without waking anything.
  - **Waking:** a `SandboxAgent` is suspended at every turn boundary and resumed by its next
    message. That is the same idea as waking here, inside one product.
- **agentgateway.**
  - **What it does:** it proxies A2A, rewrites a card's `supportedInterfaces` to point at
    itself, and applies auth.
  - **What it doesn't:** it keeps no state and wakes nothing. It goes in front of Hotline, and
    neither replaces the other.
- **Always-on A2A servers with no wake.** Gemini CLI's `a2a-server` package is experimental,
  long-lived, bearer-only and loopback-only. ADK's `to_a2a()` wraps an agent in a Starlette app
  with in-memory task and push stores. Neither wakes anything. kagent's `SandboxAgent` is the only
  prior art for waking.
- **a2abridge** (prior art, MIT).
  - **Shape:** each CLI agent gets a bridge that is both an MCP server and an A2A peer.
  - **Delivery:** it delivers through an inbox that a hook injects into the next prompt. A
    message sent before the session connects waits in the inbox.
  - **Its author's lesson:** "agents need a queue with hooks, not a chat client". Hotline's
    peers design (PEER) already has that shape.

## 3. Decisions

### 3.1 Every agent has an address with a namespace *(my call)*

*(Overtaken: a namespace says where a name comes from and bounds nothing; the tenant is the
boundary. See the tenants design.)*

An agent is addressed `<namespace>/<name>`, after kagent's shape:

- Configured agents are in namespace `default` unless their entry names another.
- A peer's namespace is its workspace: the repository's name, the same one selenium-flow's
  `Sf-Workspace` and project-docs' folder use.
- The A2A routes gain `/agents/{namespace}/{name}/…`. `/agents/{name}/…` keeps meaning
  `default/{name}`, so Epic 1's routes don't change.

The reason is that n8n has to build an address from what it knows (repository, issue number, role)
and hit the same agent the runner registered. `selenium-flow/code-245` is that address.

### 3.2 Peers can join under a name chosen before the harness starts (Dr K)

A runner job already has a true start and end: the runner's job-started and job-completed hooks.
So the job, not n8n, says when a turn starts and ends:

1. **Before the harness starts,** the job-started hook runs `hotline peer join` with the namespace,
   the name and labels. The labels are the role, repository, number, run id and attempt, job name,
   pod name and harness. This reserves the name and locks the session to it. The command writes
   `HOTLINE_PEER=<namespace>/<name>` into the job's environment.
2. **When the harness starts,** its `SessionStart` hook (`hotline hook claude SessionStart`) sees
   `HOTLINE_PEER` and binds its session id to that peer. It does not mint an alias from a title.
3. **When the job ends,** the job-completed hook runs `hotline peer leave`. A pod that dies first
   expires with its TTL (PEER-2).

A second join to a held name replaces the presence, so a re-run of the same job takes over its
name. Labels make the directory searchable: n8n's "who is working on selenium-flow#245?" becomes
`GET /agents?namespace=selenium-flow&label=number=245`. That takes callback's `live` and `ended`
bodies, and its `agent-flow:live:*` records, out of n8n.

Interactive sessions (code-server, a laptop) still register the PEER-1 way, with an alias from
their title.

### 3.3 Mail is stored and forwarded

A message to an agent that isn't running is stored, not refused. Its task stays in
`TASK_STATE_SUBMITTED`, the state A2A already has for "acknowledged, not yet worked", until the
peer takes the message (`WORKING`) or `undelivered_ttl` passes. It then fails with "never picked
up", and `Retry-After` stays reserved for Hotline itself being down.

Which names accept mail before anyone holds them is per namespace:

- **`mailbox: registered`** (the default): only a live or recently expired peer has a box.
- **`mailbox: open`**: any well-formed name has one, so n8n can write to `selenium-flow/code-245`
  before the job that will be that turn exists.

### 3.4 Hotline signals, others wake (Dr K)

When mail lands for an agent with no live presence, Hotline publishes a wake event. It never
starts anything itself. Hotline stays independent of GitHub and n8n, and every way of starting an
agent is a waker outside it:

- **The event:** `{agent, namespace, name, labels, task_id, message_id, waiting, attempt}` on the
  bus topic `wake`, and to the namespace's `wake.webhook` when one is configured.
- **Once, then a state** (Dr K): the wake is sent once, and the box records `pending`. A waker
  may claim it, `claimed` with what it did, such as the run it dispatched *(my call)*. A one-shot
  timer set when the wake goes out marks the box `stuck` if the agent hasn't joined by
  `wake.stuck_after` *(my call)*. Redriving is a deliberate act: a backup poller or a person
  finds stuck boxes with `GET /agents?wake=stuck` and calls `POST /peers/{peer_key}/wake`. New
  mail to a stuck box redrives it too *(my call)*. Hotline never repeats a wake on a timer. An
  earlier draft repeated it every `wake.interval`, and this replaced it the same day.
- **Who answers:** an n8n workflow subscribed to `wake` that dispatches the agent
  workflow on GitHub, a KEDA scaler, or kagent.

A send to a configured agent, a Responses agent in n8n say, publishes no wake. Dr K said it could
be sent either way, perhaps for telemetry; its task's changes on `task.<caller>` serve that
(MAIL-20) *(my call)*.

This replaces Epic 3's `github_dispatch`, `redis_queue` and `webhook` backends. Those were
"send" backends for agents that are really mailboxes waiting for a wake.

### 3.5 Mail in and out without HTTP (Dr K)

Hotline also runs over stdio, so a sender can't count on a URL. Delivery goes through the shared
store whatever the transport: a stdio Hotline on `redis://` reads and writes the same boxes as the
HTTP one. A stdio Hotline on `memory://` is an island, and the docs say so.

Mail in and out on the bus (both best effort; pub/sub keeps nothing):

- **In: `send`.**
  - **Message:** `{to, from, message_id, text, context_id?, task_id?, metadata?}`.
  - **Who handles it:** every Hotline subscribes, and the `message_id` ensures exactly one
    creates the task.
  - **The task's id** is derived from the `message_id`, so the sender can look the task up
    later.
- **Out: `task.<caller>`.** It carries `{task_id, agent, state, message?}` on every
  state change of the caller's tasks.

n8n can publish and subscribe on Redis natively, but can't write a stream without a Code node
(its Redis node has no XADD). Its Redis Trigger runs on n8n's main pod only, so an event published
while main restarts is lost. That is the gap `stuck` (3.4) covers. The literal channels are
`hotline:bus:<topic>` (MAIL-19). So the bus is the n8n-friendly door, and the HTTP routes the
reliable one. A durable `hotline:send` stream was considered and is left out until something
needs it.

### 3.6 Push notifications are supported *(my call)*

A sender that doesn't wait, such as an n8n lane, needs the result somewhere. A2A's own answer is a
push webhook, so Hotline supports it rather than answering `UnsupportedOperationError`. The
webhook's host must be on the allowlist `a2a.push_hosts`, which is how Hotline meets the spec's
SSRF guard. The bus topic in 3.5 is the same news, best effort, for subscribers on Redis.

### 3.7 Where Hotline bends A2A (Dr K: "we can bend the rules where it's worth it")

Every bend is carried so that a stock A2A client still works:

- **The extension.** A peer's card declares the extension
  `https://github.com/kubed-io/hotline/wiki/Mail` (`required: false`). Its fields ride in
  `metadata` under `hotline`: labels, presence and the waiting count.
- **Long-held `SUBMITTED`.** A task may sit in `SUBMITTED` for as long as `undelivered_ttl`. The
  spec puts no bound on it.
- **Namespaced paths.** Routes are namespaced the way kagent's are. The card's
  `supportedInterfaces[].url` is the full path, so a client that reads the card never builds one.

### 3.8 Backends: Responses first, A2A as the standard one (Dr K, 2026-12-04)

- **`openai_responses` stays the first backend.** n8n Agents, OpenAI and LLM gateways speak it.
  They are always on, so a send to them never waits on a wake. Hotline still publishes their
  tasks' state (MAIL-12) for anyone watching.
- **The outbound `a2a` backend is the standard one.** Its entry names only the remote agent's card
  URL. Hotline reads the card and picks, from `supportedInterfaces`, the first binding it
  implements (JSON-RPC first), with that interface's URL and protocol version. Every request is
  A2A as the spec writes it: the `A2A-Version` header, PascalCase methods and ProtoJSON enums
  (BCK-24 to BCK-26). Only for A2A agents does the card decide how they are reached. For anything
  else, the entry's `kind` still picks the backend.
- **More A2A bindings later** (Dr K: "hotline could send those three protocols as backends …
  every header, body, param is all to spec"). JSON-RPC comes first. gRPC and HTTP+JSON are wanted
  and come later, each sent to the letter of its binding (BCK-24).
- **No raw webhook backend** *(my call)*. Dr K called a webhook "a good standard backend". The thread
  then found that what he meant is covered by the A2A bindings and Responses. A target that speaks neither Responses nor A2A gets an adapter, or
  serves A2A itself. n8n has no A2A of its own (its docs don't mention it, as of 2.49), so an n8n
  workflow that should be an A2A agent would implement the JSON-RPC methods in a webhook workflow
  *(my guess; untested)*.

**Why not an n8n webhook behind the gateway as the A2A agent?** (Dr K asked, 2026-12-04.)
agentgateway's `a2a` type routes to whatever answers at `host:port`. It doesn't translate, so the
n8n webhook would itself have to be an A2A server, and A2A is a contract, not a POST:

- the card on a `GET` of `/.well-known/agent-card.json`;
- the JSON-RPC methods with their shapes, error codes and the `A2A-Version` check;
- stored tasks for `GetTask` and `ListTasks`;
- SSE for the streaming methods;
- `INPUT_REQUIRED` for approvals.

An n8n workflow could build most of it per agent: webhooks, a Switch on the method, a Data Table of
tasks, and Message an Agent. Two parts fail or are unknown:

- **Approvals.** n8n's Agent docs say they fail inside Message an Agent ("Suspend/resume is not
  supported in workflow execution context").
- **Streaming.** Whether a webhook can hold SSE open is untested.

Hotline does all of it once, for every agent. Toward n8n it speaks the Responses webhook n8n
Agents already have, approvals included.

### 3.9 Hotline behind agentgateway (Dr K asked, 2026-12-04)

- **What the installed agentgateway offers (v1.8.1).** `AgentgatewayBackend.spec` has an `a2a`
  type with only `host` and `port`, beside `ai` (LLM providers, including a custom Responses
  provider), `mcp` and `static`.
- **What its `a2a` type does.** It routes to an A2A server that already exists, applies policies
  and auth, and rewrites the Agent Card so `url` and `supportedInterfaces` point at the gateway.
  It does not turn a Responses endpoint into A2A. Its `ai` type translates between LLM APIs, not
  into A2A. Sources: the CRD schema in the cluster, and agentgateway.dev's "Connect to an agent".
- **So the translation lives in Hotline, and Hotline sits behind the gateway as an `a2a`
  backend.** A route on the gateway sends `/agents/...` to Hotline. Hotline serves each agent's
  card and JSON-RPC there, Responses agents (n8n) and peers alike. The gateway adds auth and
  metrics, and rewrites the cards to its own address. kagent's agents would be added the same
  way, or reached through Hotline's `a2a` backend.
- **Also in the CRD:** `dynamicForwardProxy`, not read yet. The gateway's A2A docs still show the
  legacy `tasks/send`, so whether its A2A detection and metrics recognise 1.0's PascalCase methods
  is unknown.
- **Checked in agentgateway's source** (`crates/agentgateway/src/a2a/mod.rs`, 2026-12-04):
  - **When it rewrites.** It rewrites a card only on a backend with an A2A policy, for a GET
    ending in `/.well-known/agent.json` or `/agent-card.json`. For 1.0 it rewrites each
    `supportedInterfaces[].url`.
  - **Paths survive.** The base is the original request URL, so the gateway's path prefix is
    kept. With a URL rewrite on the route, the backend's path is swapped back for the matched
    prefix by whole segments. So Hotline's per-agent paths survive.
  - **1.0 is understood.** It reads 1.0 JSON-RPC results (`result.task` or `result.message`) for
    metrics.
  - **Headers and streams.** Nothing in it touches `A2A-Version`, so the header passes as any
    header does. A non-JSON (SSE) response skips body inspection; that it isn't buffered is
    inferred, not read.
- **To verify when it's deployed:** an SSE stream through the gateway arrives unbuffered.

### 3.10 Responses as a fourth A2A binding (Dr K, 2026-12-04)

The OpenAI Responses format is open enough to carry A2A. A2A 1.0 allows a custom binding:
`protocolBinding` is "an open form string", a custom binding "SHOULD be identified by a URI", and
section 12 says it MUST implement every core operation, keep the data model and semantics
equivalent, and be documented completely. This is a custom *binding*, a way of carrying A2A. The
Mail extension (A2A-19) is an *extension*, extra behaviour on top of a binding. Both are legitimate
A2A.

The full binding is its own spec area, [Responses binding](responses-binding) (RSB-1 to
RSB-11). It was written from OpenAI's API reference (`openai/openai-openapi`) on 2026-12-04, and
that corrected the first mapping in three places:

- **Listing.** OpenAI has no endpoint that lists responses, so `GET /responses` (`ListTasks`) is
  Hotline's addition to the binding.
- **Approvals.** Responses has no state for a pause. An approval pause is `status: completed` with
  `mcp_approval_request` items (`id`, `server_label`, `name`, `arguments` as a JSON string). It is
  answered with `mcp_approval_response` items (`approval_request_id`, `approve`, an optional
  `reason`).
- **Resume and cancel.** OpenAI resumes a stream with
  `GET /responses/{id}?stream=true&starting_after=<sequence_number>`, only for a response created
  with both `background` and `stream`, and cancels only background responses. Hotline streams any
  task, because it replays from its own record.

Two halves, of different weight:

- **Consuming the binding.** That is the `openai_responses` backend Epic 1 already builds, with
  its provider fields for partial servers. n8n's webhook channel has no streaming and no GET or
  cancel. Nothing in Epic 1 changes *(my call: its plan is written and ready)*. Later, an `a2a`
  entry whose card lists the binding's URI is handled by that backend (BCK-24's binding choice).
- **Serving the binding.** Every Hotline agent, peers included, also answers at
  `/agents/{namespace}/{name}/responses`, and its card lists that interface with the binding's
  URI. Then the OpenAI SDKs, n8n's OpenAI nodes, and agentgateway's `ai` backend (a custom
  Responses provider, the way Bubbles is wired) can all reach any Hotline agent. agentgateway
  could front Hotline both ways, as an `a2a` backend and as a Responses provider.

The binding is documented on its own wiki page, `Responses-binding`, which is also its URI. The
first cut of the spec is A2A-20 to A2A-23.

### 3.11 Both directions through the gateway (Dr K's use case, 2026-12-04)

The case: kagent serves A2A agents `foo` and `bar` behind agentgateway. Gemini in an IDE, Claude
Code on a runner, and an OpenAI-backed n8n Agent don't speak A2A, so Hotline bridges them, and
Hotline sits behind the gateway as an `a2a` backend.

- **foo → Claude on the runner.**
  1. foo finds Claude's card at
     `…/agents/selenium-flow/code-245/.well-known/agent-card.json`, by configuration or a
     registry. A2A has no other way.
  2. foo calls `SendMessage` there. The gateway routes Hotline's prefix to Hotline, and Hotline
     takes it as JSON-RPC (A2A-5): its own routes beside `/mcp`, not FastMCP's.
  3. Then the mail path runs: box, wake, join, the hook takes the mail, and the reply completes
     foo's task.
  4. No per-agent registration with the gateway: one route covers every agent Hotline has, peers
     that join later included.
- **The n8n Agent → bar.** The n8n Agent lists agents through Hotline's MCP, which shows only
  Hotline's directory: its configured agents and peers.
  - **Not a mesh.** Being behind the gateway puts Hotline in no mesh: agentgateway keeps no
    catalog, and A2A defines no registry API.
  - **Today:** bar is reachable once it has an `a2a` entry naming its card (BCK-24), one entry
    per remote agent.
  - **Dr K's ruling:** remote agents are entered by hand. What follows was the candidate, and
    it is not built.
  - **The gap:** automatic discovery of remote agents. The candidate was pluggable
    *directory sources*, entry points like the backends. They would be a static list, a list of
    card URLs, and kagent's own listing (it also serves its agents over MCP, with
    `list_agents`), each producing `a2a` entries.
- **What "mesh" means (researched 2026-12-04).**
  - **A vendor term.** "Agent mesh" is Solo.io's word for secured, observed transport and policy
    for agent traffic, on agentgateway and Istio Ambient. It is not a CNCF or A2A term.
  - **Discovery is a separate piece.** Solo's own post calls discovery the "missing piece"
    and names a separate registry (agentregistry) for it. Being behind the gateway tells Hotline
    nothing about other agents. The gateway has no agent catalog, and its `a2a` backend is a
    reverse proxy per destination.
  - **So hand entries are the expected pattern.** Hotline's hand-written `a2a` entries
    (Dr K's ruling above) are the usual way. Gemini CLI configures its remote agents the same
    way, one card URL each.
- **Correction: kagent can't call a card URL today.** kagent 1.0 tools bind only `mcp` (a
  `RemoteMCPServer`) or a `subAgent` in its own namespace. kagent#820 (a `RemoteAgent` type) was
  closed as not planned, and its PR unmerged. The Go and Python ADKs have a runtime remote A2A tool,
  but no CRD exposes it. So foo reaches Claude on the runner through Hotline's MCP, not A2A: a
  `RemoteMCPServer` (`kagent.dev/v1alpha3`'s API group per its API reference; `url` and
  `description` required, `protocol` `STREAMABLE_HTTP` by default or `SSE`, auth `actorJwt` or
  `tokenPassthrough`) pointing at Hotline's MCP through the gateway, bound as an `mcp` tool on
  foo, and foo calls `send_message`. kagent v1.0.1's shape is
  `apiVersion: api.kagent.dev/v1alpha3`, `kind: RemoteMCPServer`, `spec: {url, description,
  protocol, timeout, …}`. An agent binds it as
  `tools: [{mcp: {server: {kind: RemoteMCPServer, name: …}, tools: […]}}]`.
  The mail path behind it is unchanged.
- **MCP clients.**
  - **Gemini CLI** is a native A2A client, but its docs' inline-card example says
  `protocolVersion: "0.3.0"` and nothing states 1.0 support. Hotline serves 1.0 only and refuses a
  request with no `A2A-Version` (A2A-3, which A2A reads as 0.3). Test Gemini CLI against Hotline
  before counting on this path. If it speaks only 0.3, the choices are 0.3 aliases (a bend) or
  MCP.
- **Gemini CLI's files:** `.gemini/agents/*.md` files with `kind: remote` and
    `agent_card_url` (or `agent_card_json`), plus `auth`. It could reach kagent's agents and
    Hotline's agents directly by their cards, with no Hotline MCP in between.
  - **Gemini Code Assist in the IDE** documents only MCP servers in `~/.gemini/settings.json`.
    Nothing says it reads `~/.gemini/agents`. **Claude Code** has no A2A client either. MCP is the
    sure path for both.
- **One MCP endpoint for both, through the gateway.** agentgateway's virtual MCP multiplexes
  several MCP targets into one server, prefixing tool names with the target's name. One gateway
  MCP endpoint that federates Hotline's `/mcp` and kagent's `/mcp` (which has its own
  `list_agents` and `invoke_agent`) would give Gemini in the IDE both sets of agents. Neither side
  has to know the other. This is an option to try, not a decision.
- **Registries that exist, if a directory source ever returns.**
  - The AGNTCY Directory finds A2A workloads by a Kubernetes label and fetches their cards
    (gRPC).
  - Google's Agent Registry holds A2A agents.
  - Solo's agentregistry is aimed at MCP servers and skills.
  - The MCP registry holds MCP servers only.
- **kagent's own A2A** is `GET /agents/{namespace}/{name}/.well-known/agent-card.json` and
  `POST /agents/{namespace}/{name}` (JSON-RPC, streaming included), plus gRPC, on port 8083. Every
  call needs `A2A-Version: 1.0`.
- **Path collision.** kagent's controller also serves `/agents/{namespace}/{name}`. On one gateway
  host, kagent and Hotline each need their own prefix or host, and the card rewrite must keep the
  path (3.9).

### 3.12 Backends are connections, agents choose one (Dr K, 2026-12-04)

Config separates the connection from the agent, the way a card's `supportedInterfaces` separate
an A2A agent from how it is reached:

- **`backends`** are named connections (CFG-15). One `n8n` entry of kind `openai_responses`
  carries the URL with placeholders, auth, continuity and approvals for every n8n Agent. One
  `kagent` entry of kind `a2a` carries the card URL pattern and auth for every kagent agent.
- **`agents`** name a backend and fill its placeholders with `params` (CFG-8, CFG-16), plus the
  few settings their kind lets an agent set for itself, such as `model`. Adding an n8n Agent is a
  few lines, matching Dr K's ruling that remote agents are registered by hand.

**Resolution** *(my call)*: at load, each agent and its backend entry merge into one value of the
backend's config model, with the agent's own fields over the backend's and the placeholders
filled (BCK-27). A backend's methods still receive one `agent`, as the skeleton's do, so the
Responses adapter's plan changes in its config types, not its logic.

**Static first** (Dr K, 2026-12-04): backends and agents are written in the config. Agents
choosing a backend through a registry is welcome later, as another way to fill the same two
lists, not a change to their shape.

**Cost:** Epic 1's sub-issues #3 (config and CLI) and #5 (the Responses adapter) are open and
unbuilt, but their plans (2026-12-03) and the skeleton's `AgentConfig`, `HttpAgentConfig` and
`OpenAIResponsesAgent` were written for the old shape, where each agent carried its own
connection. Revise both plans to this shape before either is built *(my call)*.

### 3.13 Later: more events, and n8n made native (Dr K, 2026-12-04)

Once the basics work:

- **More events.** n8n does a lot asynchronously, so Hotline can publish more of what happens
  for others to answer. Each event gets a stable shape, as `wake` and
  `task.<caller>` have.
- **An optional n8n package that makes n8n native.** Backends are entry points (BCK-20), so it
  installs beside Hotline without touching the core. Dr K's comparison: the agent flow's
  `@n8n/workflow-sdk` files against just sending webhooks and events that n8n happens to listen
  for.
  - **The core stays generic.** It emits hooks and events, and knows nothing of n8n.
  - **The package knows n8n.** It calls n8n's API for Agents, sessions and approvals. It also
    ships, and keeps in step, the n8n workflows it relies on: the wake listener and the result
    handler.
  - **The SDK is JavaScript and Hotline is Python.** So the package carries those workflows as
    SDK files or JSON and pushes them through n8n's REST API, or works through n8n's own MCP
    server, which already calls agents and creates workflows from code.

  Its two possible halves, to be chosen then:
  - **Hotline's side, Python** (for example `kubed-hotline[n8n]`): an `n8n` backend kind on n8n's
    API. It could list n8n's Agents to fill `agents`, and use sessions and executions. Epic 1
    kept n8n's agent listing out so the core stays brand-agnostic; a plugin is where it can
    live.
  - **n8n's side, TypeScript:** a community node to send to Hotline, and a trigger on Hotline's
    events, so workflows answer wakes and results with nodes, not HTTP and Redis plumbing.

### 3.14 A2A has no list; tools in three modes (Dr K, 2026-12-04)

Dr K asked whether A2A is a mesh, how a kagent agent knows about another, and what its
"send message" really does. Read in the sources on 2026-12-04:

- **"Mesh" isn't A2A's word.** It is vendors' and networks': Solo.io's "agent mesh" (agentgateway
  and kagent are Solo's) secures and observes agent traffic; Solace Agent Mesh and
  `google/agentmesh` are other products. Solo's own post calls discovery, naming and resolution
  "the missing pieces to A2A".
- **A2A has one card per agent and no list.** Section 8: "A2A Servers MUST make an Agent Card
  available", one per agent; several agents on one host are several base paths, each with its
  card. Discovery is a well-known URL you already know, a registry ("The current A2A
  specification does not prescribe a standard API for curated registries"), or direct
  configuration. Attempts at a list: A2A PR #642 (`/.well-known/api-catalog`, RFC 9727) was
  closed unmerged on 2026-09-01 and is on neither `main` nor `dev-1.1`; issue #2276
  (`/.well-known/agent-card-list.json`, 2026-10-01) is open; discussion #741 (a registry) is a
  discussion. An IETF survey (draft-jimenez-dawn-discovery-landscape-00) says "A2A now allows an
  api-catalog"; that is the closed PR, not the spec.
- **agentgateway has no list.** Every card path in it is in `crates/agentgateway/src/a2a/mod.rs`
  (eed1537): it recognizes a card GET, rewrites its URLs and strips the suffix to find the base.
  Its admin `config_dump` shows configured backends, an operator's view. kagent lists its own
  agents through its REST API, not through A2A.
- **A kagent agent knows a peer because a person wrote it down.**
  - **kagent 0.x** (`v1alpha2`): an Agent's `tools: [{type: Agent, agent: {name, namespace}}]`
    became a `remote_agents` entry (`{name, description, url}`) in its runtime config, and the
    runtime made each one a function tool named after the peer (`go/adk/pkg/agent/agent.go`,
    `NewKAgentRemoteA2ATool`). The model saw a tool `bar(request)`, never A2A.
  - **kagent 1.0** (`v1alpha3`, checked at v1.0.1 and main 4cb8e88) dropped that binding. An
    AgentTemplate's `tools` are each `mcp` (a server, optionally narrowed to some of its tools,
    optionally `requireApproval`) or `subAgent` (`{name, description, templateRef}`, a
    same-namespace AgentTemplate compiled into the parent's own runtime); `agentRef` to a
    running Agent is commented "deferred".
  - **How 1.0 sends to a subagent** (`go/core/internal/translator/adkconfig/builder.go`,
    `go/adk/pkg/agent/agent.go`, `go/harness/claude/config/config.go`): on the kagent (Google
    ADK) harness the child's config is appended to the parent's `SubAgents` and built into the
    same `llmagent` (`llmagent.Config.SubAgents`). The model hands over with ADK's built-in
    `transfer_to_agent(agent_name)`, and control passes in-process, sharing the root runner's
    session store. On the Claude harness the child is a local subagent passed with `--agents`
    (`{description, prompt, model}`), reached with Claude Code's `Agent` tool. No A2A, no
    network. The A2A tool below is still in 1.0's
    runtimes, but nothing in the 1.0 controller fills `remote_agents`. (Corrected 2026-12-04:
    this section first described 0.x as current.)
  - So in kagent 1.0 the only way out to an agent elsewhere is an MCP server, which is Hotline.
- **What that tool does** (`go/adk/pkg/tools/remote_a2a_tool.go`, kagent 4cb8e88; it is what any
  A2A client library does):
  1. Once, lazily: resolves the card with `a2a-go`'s resolver (a base URL with no path gets
     `/.well-known/agent-card.json`; one with a path is the card's URL), takes the card's
     description when none was configured, and builds a client from the card with only the
     `JSONRPC` transport. The client picks the card's `supportedInterfaces` in order.
  2. Each call: one blocking `SendMessage` with a `ROLE_USER` message of one text part, carrying
     the tool's one shared `contextId` (a new one per call when `isolateSessions`). Headers:
     `A2A-Version`, `A2A-Extensions` activating `https://kagent.dev/extensions/hitl/v1`,
     `x-kagent-source: agent`, `x-user-id`, `x-kagent-parent-context-id`,
     `x-kagent-root-context-id`, optionally the caller's token, and W3C trace context.
  3. The answer: a `Message`'s text is the tool result; a completed `Task`'s text is too, with
     usage; a failed one's text is the error; an `input-required` one with the HITL payload
     pauses the parent for a person, and the decision goes back as a second `SendMessage` on the
     task with the payload under the extension's metadata key.
  4. The URL it calls is kagent's own A2A gateway in the controller (`go/core/internal/a2agateway`,
     prefix `/agents/`, port 8083), not agentgateway. agentgateway is only in the path when a URL
     points at it.

So everything that reaches many agents keeps its own list: kagent's tool bindings, Gemini
CLI's `~/.gemini/agents` files, Claude Code's `ListAgents` for its own sessions. Hotline's
`list_agents` is that list across platforms, the only one in Dr K's setup, and its `a2a` backend
(#24) is the same client the kagent tool is, started by config instead of a model.

**Decisions:**

- **A card has no metadata or labels.** A2A 1.0's `AgentCard` is `name`, `description`,
  `supportedInterfaces`, `provider`, `version`, `documentationUrl`, `capabilities` (`streaming`,
  `pushNotifications`, `extensions`, `extendedAgentCard`), `securitySchemes`,
  `securityRequirements`, `defaultInputModes`, `defaultOutputModes`, `skills`, `signatures` and
  `iconUrl`. Tags exist only on skills (`skills[].tags`, required, with `examples`). The one place
  for data of your own is an extension's `params`, so Hotline's labels, presence, waiting count
  and wake state move from a `metadata.hotline` the card doesn't have into the Mail extension's
  `params` (A2A-19, MAIL-8, PEER-18).
- **Three kinds of agent behind one `send_message`** (Dr K's reading, confirmed): a configured
  agent on an `a2a` backend, relayed to a real A2A server such as kagent's (#24); a configured
  agent on a shim backend such as `openai_responses` (n8n, OpenAI); and a peer, a harness session
  that joined and has a box (Epic 2). The caller can't tell them apart: Hotline looks up the
  agent's kind and sends. Two of Dr K's cases:
  - **Gemini in the IDE to kagent's foo.** The IDE speaks MCP only, so it calls
    `send_message(to="kagent/foo")`, or a `foo` tool in the `agents` mode. Hotline sees foo is on
    the `a2a` backend and sends a `SendMessage` to kagent's gateway. It isn't a byte relay:
    Hotline keeps its own task and holds kagent's `contextId` as the context's cursor.
  - **kagent's foo to the IDE session.** kagent 1.0 can't name a non-kagent agent as a tool, so foo
    binds Hotline as a `RemoteMCPServer` in the `agents` mode with `agents=agy-ide`, and its model
    sees a tool `agy-ide`, the shape 0.x's `type: Agent` had. The session receives it as mail through its
    harness's hooks (#20 for Antigravity). Anything that speaks A2A, Gemini CLI or an ADK
    `RemoteA2aAgent`, reaches the same session at its Hotline card URL instead.
- **Three tool modes, one setting** (Dr K: two modes, then "a third mode for hidden"):
  `Hotline-Tools: directory | agents | off` (MCP-4). `directory` is `list_agents` and
  `send_message`; `agents` is one tool per agent, kagent's shape; `off` is the existing hidden
  mode the Claude plugin mod uses (PEER-10). `on` was the old name for `directory`; nothing is
  built, so there's no alias.
- **A selection serves both modes** (Dr K: "a header/arg that lists the agents"):
  `Hotline-Agents`, with aliases and `<namespace>/*` (MCP-23). It scopes `list_agents` and
  `send_message` too *(my call)*, so a model never sees an agent it can't reach; it isn't
  security (MCP-24).
- **An agent tool is `send_message` with `to` bound** *(my call)*: one validator, one output, both
  execution paths, made by rewriting the call in the middleware (MCP-26, MCP-27). Its input is
  `message`, not kagent's `request`, so the two modes read alike.
- **The `a2a` backend's wire is written out** (BCK-24 to BCK-26), and **kagent's approvals are
  answered** (BCK-30), since a kagent agent with a tool that needs approval pauses in
  `input-required` with that extension's payload.

Dr K, after reading how ADK and Claude Code list their subagents: "i like list_agents … because
yes agents can come and go and they do with your own claude list agents". The `directory` mode
stays the default, its list read when the model wants it rather than printed into the prompt.

**Later:**
- A toggle for `list_agents` itself (Dr K: "we can have a toggle to turn it on and off too
  possibly"), for example `list_agents` beside the agent tools in the `agents` mode, or
  `Hotline-Tools` taking a list of tool groups.
- kagent's tool reuses one `contextId` per tool for its lifetime; Hotline's agent tool leaves it to
  the model's `context_id`. A shared context per caller and agent can be a header later.
- kagent's `ask_user` questions, and its call-chain headers.
- If A2A adopts a list (#2276 or another), Hotline serves it beside its cards: it already holds the
  list.

### 3.15 Members join a pool; peers and subagents stay in the harness (Dr K, 2026-12-04)

Dr K, reading Claude Code's own `ListAgents`: it lists the orchestrator under "Peer sessions".
Checked in the pod: the orchestrator and this session are two `claude` processes (1069952 and
1156459) under one VS Code extension host, each with a socket in the pod-local `/tmp/cc-socks/`.
ListAgents finds peers there and `SendMessage` uses those sockets. Dr K's levels:

| Level | Shares | Reached by |
|---|---|---|
| Subagent | the parent's process and conversation | the harness (the `Agent` tool) |
| Peer | the machine and the harness's host | the harness (`ListAgents`, `SendMessage`) |
| Session | `/claude` only, e.g. a GHA runner in another pod | nothing built in |
| Member | nothing: any harness, any A2A endpoint | nothing built in |

**Decision** (Dr K: "hotline doesn't really have peers or subagents because those are reserved
for in harness … we are joining the members into a hotline pool"): every agent is in Hotline's
pool, and one that joins it itself is a **member**. The Peers area is now Members (`MBR-*`, same
numbers), with `hotline member join`, `/members/{member_key}`, `member_token`, `HOTLINE_MEMBER*`,
`kind: "member"` and the `members` config section (`MEMBERS_*`). Hotline uses neither "peer" nor
"subagent". The `hotline:<name>` agents the Claude plugin mod shows (MBR-10) are still presented as
subagent types, because that is Claude Code's surface, not Hotline's word.

**Per connection** (Dr K: "each mcp config uses the standard quickmcp headers, params, etc style to
say what agents are in that mcp connections list"): that is `Hotline-Agents` or `?agents=` (MCP-23),
`kubed-mcp`'s request values, so each MCP server entry in a client's config carries its own
selection, mode and caller.

**Later:** tags (Dr K: "then later on we can have tags too, then we list the tags and any agents
with those tags are pulled"). A selector by label, such as `label:role=code`, would pull every
agent with that label. Members already have labels (MBR-18) and `GET /agents` filters on them
(HTTP-2); configured agents would need `labels` in their config entry too.

## 4. The agent flow's side (outside Hotline, for context)

- **Choosing the agent.** An n8n lane subscribes to issue comments, decides which agent the
  comment is for, and sends it to that agent's address through Hotline.
- **Waking.** An n8n wake workflow subscribes to `wake`. For a `selenium-flow/code-*`
  agent it dispatches the agent workflow on GitHub, with the labels as the payload, and claims the
  wake with the run it started, or a failed claim when the dispatch is refused.
- **Redriving.** The orchestrator, today a headful Claude session, reads stuck boxes with
  `GET /agents?wake=stuck`, sees who claimed what, and redrives with `POST /peers/{peer_key}/wake`.
- **The runner's part.**
  - **Join and leave:** the job-started and job-completed hooks run `hotline peer join` and
    `leave`.
  - **Mail:** the harness's hooks take mail with `hotline hook`. That replaces the agent-flow
    channel's listener and inbox; its `reply` tool stays until peer replies (PEER-5) cover it.
- **Results.** They come back on `task.agent-flow`, or a push webhook.

## 5. Epics

| Epic | Change |
|---|---|
| 1 | Unchanged |
| 2 | Also: namespaces, `peer join` and `leave`, labels and directory search, open mailboxes, store-and-forward, wake events, `send` and `task.<caller>`, push notifications *(my call: these go here because the peers need them; Dr K may split them out)* |
| 4 *(my call)* | The Responses binding served (3.10): the `/responses` routes on every agent, the binding's page, and its interface on every card |
| 3 | The outbound `a2a` backend (3.8), for agents that serve A2A themselves, kagent's among them. `github_dispatch`, `redis_queue` and `webhook` are gone (3.4 and 3.8) |

## 6. The builder check (2026-12-04)

A fresh reader planned from this page and the spec and asked eight questions. Settled by the
writer *(my calls)*, now in the spec:

| Question | Settled as |
|---|---|
| How long a `registered` box outlives its peer | The record stays `undelivered_ttl` after presence ends, so mail to a finished turn waits and wakes (MAIL-4) |
| Which identity the peer routes use, and renames | An opaque `peer_key` minted at join or registration keys the box, record and presence; routes use it; addresses resolve to it (MAIL-6, PEER-21) |
| Taking over a name | Each presence has a `peer_token`; a re-join mints a new one, so the replaced session loses the box (PEER-22) |
| Who runs timers, expiry and the bus subscriber | One-shot Docket work (`stuck:` and `expire:`) on at least one serving Hotline; the CLI's store mode sends nothing (MAIL-16) |
| How the task id is derived for `send` | `tsk_` plus 32 hex digits of SHA-256 of `from`, newline, `message_id`, created once with `Store.update(create=True)` (MAIL-11) |
| Configured agents and peers sharing names | Only peers have boxes; a configured agent's name can't be joined and is never an open mailbox (MAIL-15) |
| What counts as presence, and when the first wake goes | Join starts presence; the wake goes when mail lands with no wake state; later mail raises `waiting` (MAIL-7, MAIL-18) |
| A blocking send to a present peer | Waits at most `hub.max_wait`, then returns the task as it stands (A2A-18) |

All eight are settled and in the spec. The words `peer`, `peer_key` and `undelivered_ttl` in the table
are `member`, `member_key` and `members.message_ttl` there.

## 7. Dr K's answers (2026-12-04)

1. **Addresses: yes.** A peer's namespace is its repository's name, and a runner turn is
   `<role>-<number>`, so `selenium-flow/code-245`. The agent-flow orchestrator builds addresses
   that way.
2. **Epic shape:** delegated to the agent-flow orchestrator, which plans the issues with this
   design's writer. Section 5 is the starting proposal.
3. **Push webhooks:** left to the orchestrator and the writer. The proposal is to keep A2A-17 in
   the spec and build it last in Epic 2, so it can be cut without touching anything else.
4. **Who may join a namespace:** gateway auth is enough (PEER-22 stands).
5. **Remote agents registered by hand:** confirmed (directory sources are not built).

Deeper questions stay open on purpose. The agent flow collects them as the sub-issues are specced,
planned and built (each turn's open questions), so they are answered when the work reaches them.

## Decisions since

- **12-09, #16, MAIL-21:** the `lapse:` timer fires 1 second after the presence expires, so the
  store has dropped the presence key by then (`LAPSE_MARGIN`).

## Open questions for Dr K

- **#16, wake auth (MAIL-17, MAIL-18).** The claim and redrive routes take no member token (the
  waker, e.g. n8n, is not the member), and the wake event carries `member_key` (MAIL-7). So any
  caller the gateway admits to a tenant can claim a member's wake or redrive it. Today that is
  accepted until the auth epic (#50). Option: a separate waker secret for claim now.
  - The risk (final review, 12-09): (a) a claim suppresses a wake, hiding the box for one
    `stuck_after`; (b) a redrive repeats at will while the agent is absent, each one a wake event
    plus a webhook POST, with no rate limit, so it can start runner jobs or flood the webhook. No
    token, message text, webhook URL or webhook header leaks.
  - Cheapest guard: `409` on a redrive of a `pending` or `claimed` wake younger than
    `stuck_after`. Not built.
- **#18, Q1: a self-registered session cannot answer as itself (MBR-8).** Its MCP connection opens
  before the hook registers it, so its `send_message` goes out as `anonymous` (or what its config
  says) and the sender's task waits until `answer_timeout`. The runner path (a joined member, with
  `mcp.json` headers) works. Options: (a) `CLAUDE_ENV_FILE` exports the member's variables and the
  session answers with `hotline member send` from Bash; (b) a `headersHelper` finds the state file
  through `CLAUDE_CODE_SESSION_ID`; (c) #19's `Hotline-Agent: claude:<session_id>`, resolved by
  the hub. Which, and in which issue? Self-registration stays in (it receives mail); the spec
  says its answer goes out as the connection's caller.
- **#18, Q5: a tool call over 5 minutes fires no hook (MBR-8).** A joined runner's presence
  lapses and a wake goes out for a live session. Options: a heartbeat loop in the runner's job, or
  a longer TTL for joined members. Today it is a "Later" note.
- **#18, Q12: harness facts for talent-show `kubed-harness`.** `session_title` appears only on
  `SessionStart` and `UserPromptSubmit`, and only for a custom title; `CLAUDE_CODE_SESSION_ID` is
  in a hook's environment. Verified by a live `claude -p` (2.1.332). Add them there in a separate
  change?
