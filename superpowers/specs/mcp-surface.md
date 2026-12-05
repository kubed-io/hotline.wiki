# MCP surface

What an MCP client sees: request headers, the tools in each of three modes (a directory, one tool
per agent, or hidden), their inputs and outputs, how a long turn reaches the caller, resources,
instructions and errors. Served over Streamable HTTP at `/mcp` and stdio, through `kubed-mcp`.

## Use cases

- A coding agent lists agents, sends one a message, and gets the reply inline within 30 seconds.
- A long turn returns a working handle instead of a timeout, and the caller polls it.
- A client that supports MCP tasks gets the turn as a task and never sees `get_task`.
- A session that drives Hotline through a plugin mod hides every tool from the model but can still
  call them.
- A caller that wants one tool per agent sends `Hotline-Tools: agents` and
  `Hotline-Agents: reviewer=selenium-flow/code-245,bar`. Its model sees two tools, `reviewer` and
  `bar`, each one agent, with nothing to list first.
- A caller in the directory mode sends `Hotline-Agents: selenium-flow/*`, and `list_agents` shows it
  only that namespace.
- A kagent 1.0 agent can't name an agent outside kagent as a tool. It binds Hotline as a
  `RemoteMCPServer` whose URL is `…/mcp?tools=agents&agents=agy-ide&agent=foo`, and its model sees
  one tool, `agy-ide`, that sends to the Antigravity session joined under that name.

## Request values

**MCP-1.** *(proposed)* The server's header prefix is `Hotline` (`QuickMCP(header_prefix=…)`). A
request's values, header beating query parameter:

| Header | Query | Values | Default |
|---|---|---|---|
| `Hotline-Agent` | `agent` | a slug, or a session's `member_id` (MBR-1) | `anonymous` |
| `Hotline-Tasks` | `tasks` | `auto \| off` | `auto` |
| `Hotline-Tools` | `tools` | `directory \| agents \| off` (MCP-4) | `directory` |
| `Hotline-Agents` | `agents` | a comma-separated selection (MCP-23) | every agent |

`Hotline-Resources` and the other delivery inputs are `kubed-mcp`'s (DLV).

*Built by #6:* `Hotline-Agent`, `Hotline-Tasks` and the `directory` and `off` values of
`Hotline-Tools`; a bad value is refused, naming the header. *Open:* `Hotline-Agents` and the
`agents` mode (#33).

**MCP-2.** `Hotline-Agent` is the caller: tasks, contexts and listings are scoped to
it. It is never a tool argument. It is self-asserted; a deployment that needs callers kept apart
has its gateway set it from a verified token claim and drop the client's.

## Tools and visibility

**MCP-3.** *(proposed)* Three tools are registered: `list_agents`, `send_message`, `get_task`.
The bootstrap `hello-world` tool is removed. With members, `check_inbox` (MBR-7) is registered too
and listed in the `directory` and `agents` modes. In the `agents` mode one more tool per selected
agent is listed (MCP-25 to MCP-28); those are made per request, never registered.

*Open:* `check_inbox` is Epic 2's and the `agents` mode is #33's (its branch raises
`NotImplementedError`, and the client sees that text). The three tools are built.

**MCP-4.** *(proposed)* `HotlineVisibilityMiddleware` decides `tools/list` from the mode,
`Hotline-Tools`:

| Mode | Listed | For |
|---|---|---|
| `directory` | `list_agents`, `send_message`, `get_task` | a model that picks among many agents at run time |
| `agents` | one agent tool per selected agent (MCP-25), and `get_task` | a model given a fixed set of agents, as kagent gives its agents (one tool per member) |
| `off` | nothing | a plugin mod that calls the tools itself (MBR-10) |

With no request (the wiki generator) the three registered tools are listed. In every mode, a
client that declares `io.modelcontextprotocol/tasks` with `Hotline-Tasks: auto` isn't shown
`get_task`, and every tool, listed or not, still runs when called by name with `tools/call`: a mode
changes what the model sees, never what can be called.

*Open:* the `agents` mode is #33's; `directory` and `off` are built by #6.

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

## `list_agents`

**MCP-7.** Inputs: `status` (`online | busy | offline | all`, default `online`) and
`kind` (a backend's kind, optional). Output: `{agents: [card, …]}` with DOM-1's fields except
`metadata`, as text and `structuredContent`.

## `send_message`

**MCP-8.** Inputs, with `additionalProperties: false`:

| Input | Type | Meaning |
|---|---|---|
| `to` | string, required | The agent's address; a bare name is in `default` (MAIL-2) |
| `message` | string | The text; required unless `decision` is given. With `decision`, the reason given to the agent |
| `context_id` | string | Continue that conversation |
| `task_id` | string | The task being answered |
| `decision` | `approve \| reject` | An approval answer |
| `input_id` | string | Which pending input `decision` answers; optional when there is one |
| `wait_seconds` | number `>= 0` | Path B only: how long to wait before returning a working handle |

**MCP-9.** Validation, each failure a `ToolError` with the text given or one as plain:
- `to` must name an agent (`Unknown agent 'foo'. Available agents: a, b. Call list_agents to
  inspect.`) that is enabled (`Agent 'foo' is currently offline.`).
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

**MCP-11.** *(proposed)* Output, as text and `structuredContent`: `{task_id, context_id, agent,
state, reply, artifacts, pending_inputs, status_message}`, with `reply` per DOM-10. In
`input_required`, `status_message` says how to answer, naming the tool the call came through:
`Waiting for approval: call send_message(to='a', task_id='tsk_…', decision='approve'|'reject').`, or
from an agent tool `Waiting for approval: call reviewer(task_id='tsk_…',
decision='approve'|'reject').`

*Open:* the agent-tool wording is #33's; `send_message` and `get_task` are built.

## The selection and agent tools

A2A has no operation that lists agents: each card describes one agent, and finding cards is left
to registries the spec doesn't define. So clients that reach many agents keep their own list, in
one of two shapes: one tool that takes the agent's name (ADK's `transfer_to_agent`, Claude Code's
`Agent` tool), or one tool per agent. The `directory` mode is the first, with a list the model reads
when it wants, so agents can come and go; the `agents` mode is the second. The selection serves
both.

**MCP-23.** *(proposed)* `Hotline-Agents` is a comma-separated list, spaces around items ignored.
Each item is `[<alias>=]<selector>`, where the selector is an address (`selenium-flow/code-245`),
a bare name (`default/<name>`, MAIL-2) or `<namespace>/*` (every agent in that namespace). Without
it the selection is every agent. It is matched on every `tools/list` and `tools/call` against the
configured agents and every name with a box (MAIL-4), whatever its presence: mail to an absent
member waits, so its tool stays listed while it's offline. An item that matches nothing adds
nothing. An item that doesn't parse, an alias on a `<namespace>/*` selector, or two items that give
one tool name (MCP-25) fail the request with invalid params naming the item.

**MCP-24.** *(proposed)* The selection is the caller's view in every mode: `list_agents` lists only
selected agents, and `send_message` to one outside it fails as an unknown agent (MCP-9), the
message naming the selection. It is scope, not security: the caller sets the header, and keeping
callers apart is the gateway's (MCP-2).

**MCP-25.** *(proposed)* An agent tool's name is its alias, else its agent's `name`. Both are slugs
(`[a-z0-9-]`, at most 64 characters, CFG-8), which fit MCP's tool-name characters and OpenAI's
`^[a-zA-Z0-9_-]{1,64}$`, and can't collide with Hotline's own tools, whose names have underscores.
When two selected agents share a name and neither has an alias, both are named
`<namespace>__<name>`; one that would pass 64 characters is left out of the listing and logged,
naming the agent and asking for an alias.

**MCP-26.** *(proposed)* An agent tool is `send_message` with `to` bound to its agent's address. Its
input schema is MCP-8's without `to`; its validation is MCP-9's, its output MCP-11's, its
annotations `send_message`'s (MCP-6), and it runs on both paths with the same tasks, progress and
cancel (MCP-12 to MCP-17). Its `title` is the agent's `title`. Its description is the agent's card
`description`, then `Skills: <the card's skill names>.` when it has skills, then
`Sends a message to <address> through Hotline; pass context_id to continue a conversation.`, cut
to 1024 characters.

**MCP-27.** *(proposed)* The visibility middleware makes each agent tool on `tools/list` by copying
`send_message`'s registered `Tool` with its name, title, description and input schema changed. On
`tools/call` it rewrites a call to an agent tool into a `send_message` call with `to` set, before
the tasks middleware reads the call (MCP-5's ordering), so path A, progress and `carry=` see
`send_message`. A call to an agent tool whose agent no longer matches the selection fails as
MCP-9's unknown agent. A test proves a tasks-capable client gets a `CreateTaskResult` from an agent
tool.

**MCP-28.** *(proposed)* Hotline declares `tools.listChanged`. In the `agents` mode it sends
`notifications/tools/list_changed` to a session when the tools its selection yields change: an
agent joins or registers under a new name, or one is configured or removed. It is best effort: a
client that doesn't list again keeps the old set, and MCP-27 covers a call to a gone agent. The
plan proves FastMCP can send it outside a request; if it can't, this waits.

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
doesn't exist or belongs to another caller is `Task 'tsk_…' not found.`

## Resources, instructions, skill

**MCP-19.** *(proposed)* Resources: `agent://<namespace>/<name>` is the agent's A2A card (A2A-5);
`task://<task_id>` is the caller's task record without `backend_state`, and not found for any other
caller.

*Open (#7):* `agent://` is reserved by kubed-mcp's PLUG-72 in a server with a plugin, so its card
URI moves to #7, which picks the scheme; #6 serves no `agent://`. `task://` is unchanged and built.

**MCP-20.** *(proposed)* The server instructions, under 800 characters, name the caller's identity
(from `request_values()`) and its mode's tools: `list_agents` and `send_message`, or the agent
tools by name. In the `off` mode they say only that Hotline is driven by a plugin.

*Open:* the `agents` mode's text is #33's.

**MCP-21.** A bundled `hotline` skill teaches reusing `context_id`, answering
approvals and polling etiquette.

## Errors

**MCP-22.** No error carries a stack trace, a backend URL's userinfo or a token. A
backend failure is not a tool error: the task is `failed` with a sanitized `status_message`, and
`send_message` returns it, so the caller has the `task_id` and the reason. The log keeps the
traceback, redacted with the agent's secrets; the task says only `the agent's backend failed
(<Type>)`.
