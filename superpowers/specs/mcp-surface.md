# MCP surface

What an MCP client sees: request headers, the tools in each of three modes (a directory, one tool
per agent, or hidden), their inputs and outputs, how a long turn reaches the caller, resources,
instructions and errors. Served over Streamable HTTP at `/mcp` and stdio, through `kubed-mcp`.

## Use cases

- A coding agent reads `a2a://agents`, sends one agent a message, and gets the agent's message
  inline within 30 seconds.
- A long turn returns a working handle instead of a timeout, and the caller reads
  `a2a://tasks/{task_id}?wait=` until it settles.
- A client that supports MCP tasks gets the turn as a task and never reads `a2a://tasks/{task_id}`.
- A session that drives Hotline through a plugin mod hides every tool from the model but can still
  call them.
- A caller that wants one tool per agent sends `Hotline-Tools: agents` and
  `Hotline-Agents: reviewer=selenium-flow/code-245,bar`. Its model sees two tools, `reviewer` and
  `bar`, each one agent, with nothing to list first.
- A caller in the directory mode sends `Hotline-Agents: selenium-flow/*`, and `a2a://agents` shows
  it only that namespace.
- A kagent 1.0 agent can't name an agent outside kagent as a tool. It binds Hotline as a
  `RemoteMCPServer` whose URL is `…/mcp?tools=agents&agents=agy-ide&agent=foo`, and its model sees
  one tool, `agy-ide`, that sends to the Antigravity session joined under that name.
- A client sends `Hotline-Tenant: work` and sees only the `work` tenant's agents, mail
  and tasks; with no header it is in `default`.
- A session in `cluster` sends `Hotline-Agents: */actions-*,label:team=party` and its
  directory is every `actions-*` agent and every agent labelled `team=party`.

## Request values

**MCP-1.** The server's header prefix is `Hotline` (`QuickMCP(header_prefix=…)`). A
request's values, header beating query parameter:

| Header | Query | Values | Default |
|---|---|---|---|
| `Hotline-Agent` | `agent` | a name or `<namespace>/<name>`, each a slug (a bare name is `default/<name>`, MAIL-2), or *(proposed)* a session's `member_id` (MBR-10) | `anonymous`, which is `default/anonymous` |
| `Hotline-Tenant` | `tenant` | a slug (TNT-2) | `default` |
| `Hotline-Tasks` | `tasks` | `auto \| off` | `auto` |
| `Hotline-Tools` | `tools` | `directory \| agents \| off` (MCP-4) | `directory` |
| `Hotline-Agents` | `agents` | a comma-separated selection (MCP-23) | every agent |
| `Hotline-Member-Key`, `Hotline-Member-Token` | none | a member's key and its token (MBR-7) | none |

`Hotline-Resources` and the other delivery inputs are `kubed-mcp`'s (DLV).

A bad `Hotline-Agent`, `Hotline-Tasks`, `Hotline-Tools` or `Hotline-Tenant` value is
refused, naming the header. A bad `Hotline-Agents` is MCP-23's. On a worker the mode and the
selection come from the carry (`hotline-carried-tools`, `hotline-carried-agents`), so
`?tools=agents&agents=…` survives path A (MCP-16).

**MCP-2.** `Hotline-Agent` is the caller: tasks, contexts and listings are scoped to
it. It is never a tool argument. The caller is an address, so `alice` and `default/alice` are one
caller and `cluster/cluster-15` is its own. It is self-asserted, and every caller without it is
`anonymous`, one shared identity. A connection with `Hotline-Member-Key` and `Hotline-Member-Token`
that resolve to a member has that member's address as its caller instead, whatever `Hotline-Agent`
says; a raw `Hotline-Carried-Member` never does. The address comes only from the key and token. A
self-asserted address that names a member is the same caller as that member's own address, but it
never takes the member's mail (`check_inbox` reads the key and token only). The member routes
(`/members/...`) never read `Hotline-Agent` or `?agent=`: the member is its key and token, and a
header sent there is ignored, not refused. A deployment that needs callers kept apart has its
gateway set it on every request from a verified token claim and drop the client's: a request with no
header names its caller with `?agent=`, so a gateway that sets the header only on some routes strips
`agent` from the query on the rest. A client that wants its own mail pair and tasks sets
`Hotline-Agent` (or `?agent=`). *(proposed)* A hook sends its session's name in its repository's
namespace (MCP-1). The built `hotline hook claude` (MBR-8) sends nothing on the MCP connection, so
a self-registered session still answers as its connection's caller; how it should identify itself
is open (MBR-8).

## Tools and visibility

**MCP-3.** Four tools are registered: `list_agents`, `send_message`, `get_task` and `check_inbox`
(MBR-7), which is listed in the `directory` and `agents` modes only on a connection with the member
key header. `kubed-mcp`'s `list_resources` and `read_resource` are registered with them and listed
in the `directory` mode only. In the `agents` mode one more tool per selected agent is listed
(MCP-25 to MCP-28); those are made per request, never registered. *(proposed)* It becomes:
`send_message` is the one tool Hotline registers, and `list_agents`, `get_task` and `check_inbox`
go; the agent list, a task and the inbox are the `a2a://` resources (MCP-19). A client that can't
read resources gets `kubed-mcp`'s `list_resources` and `read_resource`, listed in the `directory`
and `agents` modes alike, under DLV-6: `Hotline-Resources: off`, `?resources=off`, the config's
`delivery` and the known-clients table decide.

**MCP-4.** `HotlineVisibility` decides `tools/list` from the mode, `Hotline-Tools`:

| Mode | Listed | For |
|---|---|---|
| `directory` | `list_agents`, `send_message`, `get_task`, `list_resources`, `read_resource` and `check_inbox` with the member key header; *(proposed)* `send_message`, `kubed-mcp`'s `list_resources` and `read_resource` when DLV-6 delivers them, and `check_inbox` with the member key header | a model that picks among many agents at run time |
| `agents` | one agent tool per selected agent (MCP-25), `get_task`, and `check_inbox` with the member key header; *(proposed)* the agent tools, each `send_message` with `to` bound, `kubed-mcp`'s `list_resources` and `read_resource` when DLV-6 delivers them, and `check_inbox` with the member key header | a model given a fixed set of agents, as kagent gives its agents (one tool per member) |
| `off` | nothing | a plugin mod that calls the tools itself (MBR-10) |

With no request (the wiki generator) the registered tools are listed, `check_inbox` among them. In
every mode, a client whose `tools/list` request declares `io.modelcontextprotocol/tasks` in its
`_meta` (SEP-2133's per-request capabilities), with `Hotline-Tasks: auto`, isn't shown `get_task`; a
declaration on a call alone doesn't hide it. *(proposed)* With `get_task` gone, no listing depends on
the tasks extension. Every tool, listed or not, still runs when called by
name with `tools/call`: a mode changes what the model sees, never what can be called.

**MCP-5.** With `Hotline-Tasks: off`, the middleware removes the client's per-request
tasks extension settings before the tasks extension's own `on_call_tool` reads them, so the call
runs as path B (MCP-13). It runs before that middleware, and a test pins the FastMCP field it
touches, failing when FastMCP moves it.

**MCP-6.** Annotations:

| Tool | readOnly | destructive | idempotent | openWorld |
|---|---|---|---|---|
| `list_agents` | true | false | true | false |
| `send_message` | false | false | false | true |
| `get_task` | false | false | true | false |

*(proposed)* The table keeps only `send_message`, its annotations unchanged: a read of a resource
has no effect to annotate.

## `list_agents`

**MCP-7.** Inputs: `status` (`online | busy | offline | all`, default `online`) and
`kind` (a backend's kind, optional). Output: `{agents: [card, …]}` with DOM-1's fields except
`metadata`, as text and `structuredContent`. *(proposed)* The tool goes; `a2a://agents` is the
directory (MCP-19). It lists every agent in the request's tenant and selection, whatever its
status, as `GET /agents` does. Each row's name is the agent's address as `display` shows it (what
`to` takes), its description `<title> (<status>). <description>`, and its `_meta` carries
`io.kubed.hotline/status`, `io.kubed.hotline/kind`, `io.kubed.hotline/labels` and
`io.kubed.hotline/wake`. The wake is a member's box's wake state (MAIL-8), as `GET /agents` shows
it, or null; a member with one reads `<title> (<status>, wake <state>). <description>`. A library
address takes no query (RES-25), so the folder has no filters; `GET /agents` keeps them (HTTP-2).

## `send_message`

**MCP-8.** Inputs, with `additionalProperties: false`:

| Input | Type | Meaning |
|---|---|---|
| `to` | string, required | The agent's address; a bare name is in `default` (MAIL-2) |
| `message` | string | The text; required unless `decision` is given. With `decision`, the reason given to the agent |
| `context_id` | string | Continue that conversation |
| `task_id` | string | The task being answered |
| `decision` | `approve \| reject` | An approval answer; *(proposed)* or `cancel`, which cancels the task |
| `input_id` | string | Which pending input `decision` answers; optional when there is one |
| `wait_seconds` | number `>= 0` | Path B only: how long to wait before returning a working handle |

*(proposed)* `decision="cancel"` cancels the task as STA-13 does; it is the one way to cancel when
`get_task` goes (MCP-18), and an agent tool takes it too (`reviewer(task_id=…,
decision="cancel")`). The task must be the caller's and `to`'s, or it is `Task 'tsk_…' not found.`
(MCP-9). It needs `task_id` (`decision='cancel' requires task_id.`), takes no `message`, `input_id`
or `context_id` (`decision='cancel' takes no message, input_id or context_id.`), and ignores
`wait_seconds`. A controller ruling of 2026-12-09, which Dr K may overturn.

**MCP-9.** Validation, each failure a `ToolError` with the text given or one as plain:
- `to` must name an agent (`Unknown agent 'foo'. Available agents: a, b. Call list_agents to
  inspect.`) that is enabled (`Agent 'foo' is currently offline.`). *(proposed)* The refusal ends
  `Read a2a://agents to inspect.` (MCP-24).
- `message` or `decision` is given.
- `decision` needs `task_id` (`decision requires task_id for an input_required approval task.`).
- A `task_id` must exist, belong to the caller and have `agent == to`; otherwise
  `Task 'tsk_…' not found.`
- A task that is terminal or `working` takes no input; the message says to use `context_id` for a
  new turn.
- A task that is `input_required` takes only a `decision`; the message names its pending
  `input_id`s.
- With several inputs pending, `decision` needs an `input_id` that is pending.
- A `context_id` with no context record for this caller and agent:
  `Context 'ctx_…' not found for agent 'x'; omit context_id to start a new conversation.`
- A `context_id` whose latest task is `working` or `input_required`: refused, naming that task.

**MCP-10.** `wait_seconds` is clamped to `[0, hub.max_wait]`, and is
`hub.default_wait` when absent.

**MCP-11.** Output, as text and `structuredContent`: `{task_id, context_id, agent,
state, message, artifacts, pending_inputs, status_message}`, with `message` per DOM-10. In
`input_required`, `status_message` says how to answer, naming the tool the call came through:
`Waiting for approval: call send_message(to='a', task_id='tsk_…', decision='approve'|'reject').`, or
from an agent tool `Waiting for approval: call reviewer(task_id='tsk_…',
decision='approve'|'reject').` In the `agents` mode `via` is the agent's tool even for
`send_message` called by name; for an agent with no tool it is `send_message`. `get_task` and the
message of a call say the same: the prompt is derived on every call from the caller's mode and
selection, never stored. *(proposed)* `get_task` becomes a read of `a2a://tasks/{task_id}`, which
returns this output: the read and the message of a call say the same, and the prompt names
`decision` (`approve`, `reject`) as it does today.

## The selection and agent tools

A2A has no operation that lists agents: each card describes one agent, and finding cards is left
to registries the spec doesn't define. So clients that reach many agents keep their own list, in
one of two shapes: one tool that takes the agent's name (ADK's `transfer_to_agent`, Claude Code's
`Agent` tool), or one tool per agent. The `directory` mode is the first, with a list the model reads
when it wants, so agents can come and go; the `agents` mode is the second. The selection serves
both.

**MCP-23.** `Hotline-Agents` (or `?agents=`) is a comma-separated list, spaces around items
ignored. Each item is `[<alias>=]<selector>`, where the selector is an address
(`selenium-flow/code-245`), a bare name (`default/<name>`, MAIL-2), a glob or a label test.
Without it the selection is every configured agent in the request's tenant (TNT-4); any item,
`*/*` included, reaches the members as well. With no selection `list_agents` and `GET /agents` still list
the members (*(proposed)* `a2a://agents` in place of `list_agents`), but the `agents` mode lists
tools for the configured agents only. The members are
read from the store on every call; there is no cache. It is matched on every `tools/list` and `tools/call`
against the configured agents, whatever their `enabled` flag, and against the members, whatever
their presence. An exact item is matched against every name with a box (MAIL-4) too: mail to an
absent member waits, so its tool stays listed while it's offline. A glob or a label never selects
an open name nobody holds. An item that matches nothing adds nothing. Empty items (`a,,b`) are
skipped, and the rest are named by position (`item 2`), quoted only when the text is safe to quote.

A selector may also be:
- a glob, where `*` matches any run of slug characters in either part: `cluster/cluster-*`,
  `*/cluster-*`, `*/reviewer`; a bare glob is in `default` (`*` is `default/*`), and every agent
  is `*/*`. A name is never decoded;
- `label:KEY=VALUE`, an agent whose label has that value, or `label:KEY`, one that has the key;
  the key and the value follow MBR-18, and the `label:` prefix keeps it apart from
  `alias=address`.

An item may join conditions with `;`, and all must hold (AND): `*/cluster-*;label:team=party`. An
agent selected by any item is selected (OR). Repeating the header or the parameter adds items, so
it is OR too. An item with an alias is one exact address and nothing else: no glob, no label, no
`;`. A label's key and value in an item are percent-decoded, so `%2C` writes a comma and `%3B` a
semicolon; an escape that cannot be decoded is refused as a bad item. A query is decoded once
before that, so in a hand-written URL a literal comma in a value is `%252C` and a literal space
`%2520`; in the header they are `%2C` and `%20`. A `%20` or a `+` in a URL decodes to a raw
space, and raw whitespace in a label item is refused. Characters outside ASCII are percent-encoded
UTF-8 (`%E2%82%AC`), and a worker rebuilds the selection from the same text.

An agent has one tool. Two aliases for it, or two exact items that give one tool name (MCP-25),
are refused. An agent an exact item gives keeps its tool name, so a member joining never renames
it; when a glob or a label gives an agent a name that another selected agent or an alias also has,
that agent is named `<namespace>__<name>` instead.

The selection is checked whole (`Directory.select`) on every `tools/list`, `tools/call` and
`task://` read whenever one is given, in every mode, and by `GET /agents`. `card://` reads one
card by its address, which involves no tool name, so it does not check a clash. *(proposed)* It
becomes: on every `tools/list` and `tools/call`, and on every `a2a://` read, a card's too. A
folder read and a completion run none of the server's read middleware in `kubed-mcp`, so the
library's hooks apply the tenant and the selection themselves, and refuse a bad one as a miss
carrying its text. A refusal is invalid params (-32602) naming
the item, never a tool error:
- `Hotline-Agents names no agent.`
- `Hotline-Agents item N '…' must be [alias=]name, [alias=]namespace/name, a glob or
  label:KEY[=VALUE], joined with ';'.`
- `Hotline-Agents item N '…' can't give an alias to a glob, a label or a ';' condition.`
- `Hotline-Agents item N '…' names 'ns/name' again as 'b'; it is 'a' already.`
- `Hotline-Agents item N '…' gives the tool name 'x', which item M '…' gives too.`

A bad `Hotline-Agent`, `Hotline-Tasks` or `Hotline-Tools` keeps MCP-1's mapping.

**MCP-24.** The selection is the caller's view in every mode: `list_agents` lists only selected
agents, and `send_message` to one outside it fails as an unknown agent (MCP-9), the message naming
the selection: `Unknown agent 'x'. Available agents in this session's Hotline-Agents selection: a,
b. Call list_agents to inspect.` The list is less any agent whose accepts leave the caller out
(TNT-13). A stale agent-tool name is that text in the `agents` mode and
FastMCP's unknown-tool error otherwise. It is scope, not security: the caller sets the header, and
keeping callers apart is the gateway's (MCP-2). *(proposed)* With the `a2a://` resources (MCP-19),
`a2a://agents` lists only selected agents, and the refusal ends `Read a2a://agents to inspect.`

**MCP-25.** An agent tool's name is its alias, else its agent's `name`. Both are slugs
(`[a-z0-9-]`, at most 64 characters, CFG-8), which fit MCP's tool-name characters and OpenAI's
`^[a-zA-Z0-9_-]{1,64}$`, and can't collide with Hotline's own tools, whose names have underscores.
When two selected agents share a name and neither has an alias, each that a glob or a label
gives is named `<namespace>__<name>`, a selected member as much as a configured agent; an agent
an exact item gives keeps its name, so two exact items sharing one are refused (MCP-23). One that
would pass 64 characters is left out of the listing and logged, naming the agent and asking for an
alias. Under a selection that leaves an agent out, it is unknown to `card` and `send_message`
too: an agent is in scope only when the selection lists it as a tool. *(proposed)* It is unknown
to `a2a://agents` and `send_message`.

**MCP-26.** An agent tool is `send_message` with `to` bound to its agent's address. Its input schema
is MCP-8's without `to` (and without `required` when nothing is left in it); its validation is
MCP-9's, its output MCP-11's, its annotations `send_message`'s (MCP-6), and it runs on both paths
with the same tasks, progress and cancel (MCP-12 to MCP-17). Its `title` is the agent's `title`. Its
description is the agent's card `description`, then `Skills: <the card's skill names>.` when it has
configured skills (neither the default skill nor a member's `mail` skill counts), then `Sends a
message to <address> through Hotline; pass context_id to continue a conversation.`, cut to 1024
characters, the description first so the last lines survive. A call that passes `to` is refused:
`<tool> sends only to its own agent; it takes no 'to'.`

**MCP-27.** The visibility middleware makes each agent tool on `tools/list` by copying
`send_message`'s registered `Tool` with its name, title, description and input schema changed. On
`tools/call` it rewrites a call to an agent tool into a `send_message` call with `to` set, before
the tasks middleware reads the call (MCP-5's ordering), so path A, progress and `carry=` see
`send_message`. Agent tools are callable by name in every mode. A test
proves a tasks-capable client gets a `CreateTaskResult` from an agent tool.

**MCP-28.** *(proposed)* In the `agents` mode Hotline sends `notifications/tools/list_changed` to a
session when the tools its selection yields change: an agent joins or registers under a new name,
or one is configured or removed. It is best effort: a client that doesn't list again keeps the old
set, and MCP-27 covers a call to a gone agent. FastMCP declares the capability, and sending it
outside a request is unproven.

**MCP-29.** Every tool and resource acts within the request's tenant (TNT-4):
`list_agents`, `send_message`, `get_task`, `check_inbox`, `task://` and `card://`. A task or agent
of another tenant is unknown. *(proposed)* With the `a2a://` resources (MCP-19) these become
`send_message` and the `a2a://` resources, `a2a://agents`, `a2a://agents/{namespace}/{name}`,
`a2a://tasks/{task_id}` and `a2a://inbox`.

**MCP-30.** A `send_message` refused by the recipient's `accepts` is TNT-13's: it fails as MCP-24's
unknown agent. Discovery is unchanged: the refusing agent is still listed to the caller.

**MCP-32.** *(proposed)* A read of `a2a://inbox/_next` moves along the caller's box. It first
acknowledges the messages it last gave this member (`Inbox.pending`, QUE-14), then takes the next
one: a message idle past the retake window first, then a new one (MBR-4's order). It returns that
message, its own address `a2a://inbox/{message_id}` and how many remain. When the box has nothing it
acknowledges and returns an empty result that names `a2a://inbox`. Delivery is at least once: a
lost result leaves the message unacknowledged, and it comes back once idle. `_next` is never listed
(RES-10), so a client that reads what it lists consumes nothing. `a2a://inbox` and
`a2a://inbox/{message_id}` never consume (`Inbox.peek`, QUE-13). `_next` is the only resource with
an effect.

**MCP-33.** *(proposed)* A `send_message` result names what to read next, as a line of text and as
a `resource_link` with annotations (RES-11): `a2a://inbox/_next` to a member with mail waiting
("2 more in your inbox"), and `a2a://tasks/{task_id}` for a task still working. Behind a gateway
each address carries the request's prefix (RES-14).

**MCP-34.** *(proposed)* The inbox is for a caller that is a member (member headers, MBR-7). For any
other caller `a2a://inbox` and every address under it are not found.

## How a turn reaches the caller

**MCP-12.** `send_message` is declared `task=TaskConfig(mode="optional",
poll_interval=hub.poll_interval)`. Path A: a client that opts into MCP tasks gets a
`CreateTaskResult` at once; the execution runs the turn (STA-7) with no foreground cap and returns
MCP-11's output when the task is terminal or `input_required`.

**MCP-13.** Path B: any other call enqueues the turn and waits on the bus (STA-5) up
to `wait_seconds`. A task that reaches `completed`, `failed` or `input_required` in time is
returned whole; `send` waits until the task settles (terminal or `input_required`) or the clamped
wait runs out. One still `submitted` or `working` is returned with
`status_message: "Still working; call get_task(task_id=…) to poll for completion."`, never an error.
*(proposed)* It becomes `Still working; read a2a://tasks/{task_id}?wait=30 for completion.`
*(proposed)* The same address comes as a `resource_link` too (MCP-33).

**MCP-14.** Both paths report progress every 5 seconds with `kubed-mcp`'s
`heartbeat(ctx, every=5, message=…)` (TSK-10 to TSK-12), message `<agent> (<task_id>) working...`.
In a task it becomes the `tasks/get` `statusMessage`; in a call it is a progress notification when
the client sent a progress token. On path A that message is the only status the MCP task shows.

**MCP-15.** An `input_required` task ends the MCP call or task leg and returns its
pending inputs; the caller answers with another `send_message`. Hotline does not park an MCP task
in `input_required` for `tasks/update` (headless Claude Code, the Agent SDK and VS Code cancel such
a task).

**MCP-16.** A worker sees the caller through `carry=` (TSK-6): each request that may
start a task carries `hotline-carried-agent` (any client-sent one is stripped first) and
`hotline-carried-task` (STA-10). `send_message` reads its caller with `caller_of()` in its body: on
a worker it is the carried agent, and a live request ignores `hotline-carried-*`.

**MCP-17.** MCP `tasks/cancel` on a path A task cancels the turn as STA-13 does.

## `get_task`

**MCP-18.** Inputs: `task_id` (required), `wait_seconds` (clamped as MCP-10, default
`0`), `cancel` (boolean, default `false`). It returns MCP-11's output; with `wait_seconds` it waits
for a change (STA-5) first; with `cancel` it cancels (STA-13) and returns the result. A task that
doesn't exist or belongs to another caller is `Task 'tsk_…' not found.` *(proposed)* The tool
goes. *(proposed)* Reading `a2a://tasks/{task_id}` (MCP-19) returns the task now, as MCP-11's
output. `?wait=` takes `kubed-mcp`'s durations (RES-17): `30`, `30s`, `1500ms`, `2m`. It takes no
fraction, so one is written in `ms`; a bad value reads at once (RES-20). The read then waits for
the task's next change: any new version of its record (STA-5), its state, progress text or pending
inputs. It waits at most `hub.max_wait`, and with `hub.max_wait: 0` it reads at once. A settled
task (terminal or interrupted) answers at once. The scope is `get_task`'s: the request's tenant
and the caller; the selection is checked whole but does not hide the caller's own task. Cancelling
is an action, so it stays on the one tool: `send_message(to=…, task_id=…, decision="cancel")`
(MCP-8).

## Resources, instructions, skill

**MCP-19.** Resources: `card://{namespace}/{name}` is the agent's A2A card (A2A-5), and
replaces `agent://`, which kubed-mcp's PLUG-72 reserves for plugins. Its URLs are relative while
`a2a.public_url` is unset, and it is served only with `a2a.enabled`. `task://<task_id>` is the
caller's task record without `backend_state`, and not found for any other caller. *(proposed)* It
becomes: every resource is an `a2a://` address, registered as a resource library (`kubed-mcp`'s
RES) beside the `hotline` plugin, in the request's tenant (TNT-4) and selection (MCP-23), and
`task://` and `card://` go:

| Address | Is |
|---|---|
| `a2a://agents` | a folder: the directory, with `_index.md` and `_index.json` |
| `a2a://agents/{namespace}/{name}` | the Agent Card, as served in the tenant (A2A-5) |
| `a2a://tasks/{task_id}` | one of the caller's tasks, as `task://` was; with `?wait=` it waits for a change (MCP-18) |
| `a2a://inbox` | a folder: the caller's mail, read-only, with `_index.md` and `_index.json` |
| `a2a://inbox/{message_id}` | one message, read-only |
| `a2a://inbox/_next` | the cursor (MCP-32) |

A name that starts with `_` is a special, as `_index.md` and `_manifest` are in a plugin folder.
`kubed-mcp` lists the library, renders the folders' indexes and writes the gateway's prefix into
every address (GW, RES-14).

*(proposed)* A miss names nothing: an agent that is absent, in another tenant or outside the
selection, and a task that is absent, in another tenant or another caller's, is the plain
`Resource not found: '<uri>'`, the same whichever it is. Only a refusal in scope says why: a disabled agent's card (`Agent 'x' is currently offline.`),
or the card with A2A off. The card is served only with `a2a.enabled`; with it off,
`a2a://agents/{namespace}/{name}` misses with a reason that says A2A is not served here, and the
folder still lists. Its interface URLs are relative while `a2a.public_url` is unset.

**MCP-20.** The server instructions, under 800 characters, are written for each handshake from the
caller's mode, and name the caller's identity (from `request_values()`, shown with `display`) and
its mode's tools: `list_agents` and `send_message` in the `directory` mode. A connection with member
headers gets no "You are …" sentence, because a tool call resolves the member and the handshake
can't. In the `off` mode they say only that Hotline is driven by a plugin. In the `agents` mode they
say that each tool except `get_task` sends to one agent, and name none. *(proposed)* The
instructions, the tool descriptions and the `hotline` skill name addresses (`a2a://agents`,
`a2a://inbox/_next`) in place of the tools that go (MCP-3), and in the `agents` mode say that each
tool sends to one agent. Behind a gateway each address carries the request's prefix (GW, RES-14).

**MCP-21.** A bundled `hotline` skill teaches reusing `context_id`, answering
approvals and polling etiquette. *(proposed)* It teaches reading `a2a://tasks/{task_id}?wait=…`
in place of polling, and cancelling with `decision="cancel"`.

## Errors

**MCP-22.** No error carries a stack trace, a backend URL's userinfo or a token. A
backend failure is not a tool error: the task is `failed` with a sanitized `status_message`, and
`send_message` returns it, so the caller has the `task_id` and the reason. The log keeps the
traceback, redacted with the agent's secrets; the task says only `the agent's backend failed
(<Type>)`. A store or queue failure is a fixed text with no host or key. Before a task exists it
reads `Hotline's store is busy; try again.`, `Hotline's store can't be reached; try again.` or
`Hotline couldn't take the call (<Type>); try again.`. Once `send_message` has accepted the task
it names it: `Hotline's store is busy; poll get_task(task_id='<id>').`, `Hotline's store can't
be reached; poll get_task(task_id='<id>').` or `Hotline couldn't finish the call (<Type>); poll
get_task(task_id='<id>').` *(proposed)* Each becomes `read a2a://tasks/<id>` in place of
`poll get_task(task_id='<id>')`: `Hotline's store is busy; read a2a://tasks/<id>.`, `Hotline's
store can't be reached; read a2a://tasks/<id>.` or `Hotline couldn't finish the call (<Type>);
read a2a://tasks/<id>.` A read of an `a2a://` address that meets a store failure is a miss with a
fixed text too, never the failure's own.
