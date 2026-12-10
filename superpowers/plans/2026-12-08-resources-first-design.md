# Resources first design (2026-12-08)

> **History.** A design talk with Dr K on 2026-12-08, the same day as
> [2026-12-08-tenants-and-mesh-design](2026-12-08-tenants-and-mesh-design), whose tenant and
> selection every read here honours. It is Epic 7, #63, and waits on kubed-io/quick-mcp#176
> (resource libraries), whose design is `2026-12-08-resource-libraries-design` in quick-mcp's
> docs. Its requirements are in the spec as *(proposed)*: MCP-3, MCP-4, MCP-6 to MCP-8, MCP-11,
> MCP-13, MCP-18 to MCP-22, MCP-24, MCP-29 and the new MCP-32 to MCP-34 in
> [MCP surface](mcp-surface), MBR-7 and MBR-10 in [Members](members), A2A-5's card address in
> [A2A](a2a), and MAIL-3's answer hint and MAIL-11 in [Mail](mail).
>
> **Wait and cancel:** `get_task`'s `wait_seconds` is `a2a://tasks/{task_id}?wait=<seconds>`, and
> its `cancel` is `send_message`'s `decision="cancel"` (MCP-8, MCP-18).
>
> **Build order:** Epic 6 first (its tenant and selection are honoured here), and the resource
> libraries of quick-mcp; the plugin hook of MBR-10 follows this epic.
>
> **Built:** the `a2a://` library (#64, 2026-12-09): `a2a://agents`, its cards and
> `a2a://tasks/{task_id}?wait=`; `send_message` is the one tool, and
> cancel is its `decision="cancel"` (a controller ruling of 2026-12-09, which Dr K may overturn).
> `?wait=` is capped by `hub.max_wait` in the waits hook, and the directory takes no filters
> (RES-25). Each `a2a://agents` row carries a member's wake, as `list_agents` did. The
> gateway-prefix proof (#67) stays *(proposed)*.
>
> **Built:** the inbox (#65, 2026-12-09): `a2a://inbox`, whose rows show a message's sender and
> task but never its text, `a2a://inbox/{message_id}`, and the unlisted `a2a://inbox/_next`, which
> acks only what it gave (its own reader) and takes no `?wait=` (a special cannot wait in kubed-mcp
> 0.12). A lost answer is acked by the next `_next` read (MCP-32); a retry after a lost answer
> therefore loses that message, which is Dr K's to revisit (an explicit ack address can be added
> without breaking this). `check_inbox` goes.
>
> **Built:** hints as addresses (#66, 2026-12-09): a `send_message` result ends with
> `resource_link`s, `a2a://tasks/{task_id}` for a task still working and `a2a://inbox/_next` with
> how many messages `_next` has not given yet, for a proven member. Neither link carries `?wait=`. A
> hint never fails the send: a failed count drops its link, and any other failure drops every link.
> Hotline writes the gateway prefix where kubed-mcp 0.12 writes none (a path A result, a refusal, a
> miss's reason), and names no absolute address where nothing writes one (a parameter's description,
> the `resources/list` descriptions). The instructions fit 800 characters as a client receives them,
> behind a prefix of up to 16. A gateway target named `hotline` leaves the skill's address
> unwritten, a kubed-mcp bug (quick-mcp#205); the deployment doc recommends another target name.
>
> **Built:** end to end (#67, 2026-12-09): on the real worker, behind `hl+`, a caller and a member
> use only `send_message` and the `a2a://` resources, on both paths and both engines. They read
> the directory, a card and a task. `_next` gives each message once and ends at null. Every
> address they are handed carries the prefix once. A lost `_next` answer comes back through
> `a2a://inbox` and its own address until the next `_next` read, which acks it; `_next` never
> gives it again, so §2.3's "comes back once idle" holds only for a hook's retake. That stays
> Dr K's to revisit, as an explicit ack address. A gateway target named `hotline` waits on
> quick-mcp#205.
>
> **Built:** MCP tasks replace `decision` (#100, 2026-12-10): `send_message` answers a task with
> `inputs`, several at once, each pending input carrying its `value_schema`, and a reply without
> `inputs` accepts every pending input; A2A takes the same `{inputs}` data part. `cancel_task`
> stands in for `tasks/cancel`, listed only to a client without MCP tasks, so the `decision="cancel"`
> above is gone. On path A the MCP task parks at an input and resumes on `tasks/update`. A
> `tasks/cancel` at a parked input only dismisses it, because headless Claude Code cancels a task
> that asks and `tasks/cancel` gives no reason; the task ends by an answer, `cancel_task` or
> `hub.input_timeout`. A resumed result ends with an `Answered:` line. `answer_id` hashes the turn
> that asked, so an agent that re-asks with the same input ids at a later turn gets a new answer
> (fixed in #100's fix wave).
>
> **Overtakes:** the `list_agents`, `get_task` and `check_inbox` tools; the `task://` and `card://`
> resources.

## 1. Intent

Dr K: "in the end the most important tool is `send_message`, right? The rest are just
resources."
- The inbox list and an inbox item, the agent list and its cards and details are all standard
  MCP resources, under the normal rules, like skills, agents and prompts.
- Whether the resource tools are shown is decided as it is for skills: by header, parameter,
  client and config.
- Like mcp-kb and selenium-flow, Hotline exposes kubed-mcp's `list_resources` and
  `read_resource`, not its own list and get tools.
- Tool definitions, hints and instructions name resources freely, by their scheme.
- The hints are decoupled from the tools: `send_message` can end with "your inbox has 2 left,
  here is the URI".
- A read can move along a queue: the same URI gives the next message on every read.

## 2. Decisions

### 2.1 One tool (Dr K)

- `send_message` is the one Hotline tool. Approvals are answered through it, as now (`decision`).
- Agents mode (MCP-4) keeps its tool per agent, each `send_message` with `to` filled in.
- `list_agents`, `get_task` and `check_inbox` go. A client that can't read resources gets
  kubed-mcp's `list_resources` and `read_resource` under the delivery rules (DLV-6). That covers
  `Hotline-Resources: off`, `?resources=off`, the config's `delivery` and the known-clients table.

### 2.2 One scheme, `a2a://` (Dr K: "that is what schemes are for in a URI")

Every resource is an A2A object, or a folder of them, as the request's tenant (TNT) and selection
(MCP-23) see it:

| Address | Is |
|---|---|
| `a2a://agents` | a folder: the directory, with `_index.md` and `_index.json` |
| `a2a://agents/{namespace}/{name}` | the Agent Card, as served in the tenant |
| `a2a://tasks/{task_id}` | one of the caller's tasks |
| `a2a://inbox` | a folder: the caller's mail, read-only, with `_index.md` and `_index.json` |
| `a2a://inbox/{message_id}` | one message, read-only |
| `a2a://inbox/_next` | the cursor (§2.3) |

- An `_`-name is special, as `_index.md` and `_manifest` are in a plugin folder (Dr K).
- The inbox exists for a caller that is a member (member headers, MBR-7). For anyone else it is
  not found.
- These are registered as an `a2a://` resource library (quick-mcp#176), beside the `hotline`
  plugin, so kubed-mcp lists them, renders the folders' indexes and writes the gateway's prefix
  into every address (GW).

### 2.3 `a2a://inbox/_next` moves along the box (Dr K's question, my design)

- A read **acknowledges the messages it last gave this member** (`Inbox.pending`), then takes the
  next one: first one idle past the retake window, then a new one (MBR-4's order). It returns that
  message, its own address `a2a://inbox/{id}`, and how many remain.
- A read that finds nothing acknowledges and returns an empty result naming `a2a://inbox`.
- **At least once:** a lost result leaves the message unacknowledged, and it comes back once idle.
  Acknowledging on the read itself would lose it instead.
- `_next` is never listed (an unlisted special, quick-mcp#176), so a client that reads what it
  lists consumes nothing. `a2a://inbox` and `a2a://inbox/{id}` never consume (`Inbox.peek`).
- The MCP spec says nothing about reads having side effects, and clients read on demand. Only
  this one special has one, and it is named for it.

### 2.4 Hints are addresses (Dr K)

- A `send_message` result names what to read next, as a text line and as a `resource_link` with
  annotations. For example:
  - "2 more in your inbox: a2a://inbox/_next", to a member;
  - `a2a://tasks/{id}` for a task still working.
- Instructions, tool descriptions and the `hotline` skill name addresses freely. Behind a
  gateway, each one carries the request's prefix (`hotline+a2a://…`).

## 3. Later

Subscribing to `a2a://inbox`: a new message sends `notifications/resources/updated`. It pairs
with #16's wakes, once kubed-mcp supports subscriptions.
