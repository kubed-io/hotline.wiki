# MCP surface

What an MCP client sees: request headers, three tools and when each is listed, their inputs and
outputs, how a long turn reaches the caller, resources, instructions and errors. Served over
Streamable HTTP at `/mcp` and stdio, through `kubed-mcp`.

## Use cases

- A coding agent lists agents, sends one a message, and gets the reply inline within 30 seconds.
- A long turn returns a working handle instead of a timeout, and the caller polls it.
- A client that supports MCP tasks gets the turn as a task and never sees `get_task`.
- A session that drives Hotline through a plugin mod hides every tool from the model but can still
  call them.

## Request values

**MCP-1.** *(proposed)* The server's header prefix is `Hotline` (`QuickMCP(header_prefix=…)`). A
request's values, header beating query parameter:

| Header | Query | Values | Default |
|---|---|---|---|
| `Hotline-Agent` | `agent` | slug | `anonymous` |
| `Hotline-Tasks` | `tasks` | `auto \| off` | `auto` |
| `Hotline-Tools` | `tools` | `on \| off` | `on` |

`Hotline-Resources` and the other delivery inputs are `kubed-mcp`'s (DLV).

**MCP-2.** *(proposed)* `Hotline-Agent` is the caller: tasks, contexts and listings are scoped to
it. It is never a tool argument. It is self-asserted; a deployment that needs callers kept apart
has its gateway set it from a verified token claim and drop the client's.

## Tools and visibility

**MCP-3.** *(proposed)* Three tools are registered: `list_agents`, `send_message`, `get_task`.
The bootstrap `hello-world` tool is removed.

**MCP-4.** *(proposed)* `HotlineVisibilityMiddleware` decides `tools/list`:
- with no request (the wiki generator): all three;
- `Hotline-Tools: off`: none, while `tools/call` still runs each;
- a client that declares `io.modelcontextprotocol/tasks` with `Hotline-Tasks: auto`:
  `list_agents` and `send_message`;
- otherwise all three.

**MCP-5.** *(proposed)* With `Hotline-Tasks: off`, the middleware removes the client's per-request
tasks extension settings before the tasks extension's own `on_call_tool` reads them, so the call
runs as path B (MCP-13). It runs before that middleware, and a test pins the FastMCP field it
touches, failing when FastMCP moves it.

**MCP-6.** *(proposed)* Annotations:

| Tool | readOnly | destructive | idempotent | openWorld |
|---|---|---|---|---|
| `list_agents` | true | false | true | false |
| `send_message` | false | false | false | true |
| `get_task` | false | false | true | false |

## `list_agents`

**MCP-7.** *(proposed)* Inputs: `status` (`online | busy | offline | all`, default `online`) and
`kind` (a backend's kind, optional). Output: `{agents: [card, …]}` with DOM-1's fields except
`metadata`, as text and `structuredContent`.

## `send_message`

**MCP-8.** *(proposed)* Inputs, with `additionalProperties: false`:

| Input | Type | Meaning |
|---|---|---|
| `to` | string, required | The agent's `name` |
| `message` | string | The text; required unless `decision` is given. With `decision`, the reason given to the agent |
| `context_id` | string | Continue that conversation |
| `task_id` | string | The task being answered |
| `decision` | `approve \| reject` | An approval answer |
| `input_id` | string | Which pending input `decision` answers; optional when there is one |
| `wait_seconds` | number `>= 0` | Path B only: how long to wait before returning a working handle |

**MCP-9.** *(proposed)* Validation, each failure a `ToolError` with the text given or one as plain:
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

**MCP-10.** *(proposed)* `wait_seconds` is clamped to `[0, hub.max_wait]`, and is
`hub.default_wait` when absent.

**MCP-11.** *(proposed)* Output, as text and `structuredContent`:
`{task_id, context_id, agent, state, reply, artifacts, pending_inputs, status_message}`, with
`reply` per DOM-10. In `input_required`, `status_message` says how to answer:
`Waiting for approval: call send_message(to='a', task_id='tsk_…', decision='approve'|'reject').`

## How a turn reaches the caller

**MCP-12.** *(proposed)* `send_message` is declared `task=TaskConfig(mode="optional",
poll_interval=hub.poll_interval)`. Path A: a client that opts into MCP tasks gets a
`CreateTaskResult` at once; the execution runs the turn (STA-7) with no foreground cap and returns
MCP-11's output when the task is terminal or `input_required`.

**MCP-13.** *(proposed)* Path B: any other call enqueues the turn and waits on the bus (STA-5) up
to `wait_seconds`. A task that reaches `completed`, `failed` or `input_required` in time is
returned whole. One still `working` is returned with
`status_message: "Still working; call get_task(task_id=…) to poll for completion."`, never an error.

**MCP-14.** *(proposed)* Both paths report progress every 5 seconds with `kubed-mcp`'s
`heartbeat(ctx, every=5, message=…)` (TSK-10 to TSK-12), message `<agent> (<task_id>) working...`.
In a task it becomes the `tasks/get` `statusMessage`; in a call it is a progress notification when
the client sent a progress token.

**MCP-15.** *(proposed)* An `input_required` task ends the MCP call or task leg and returns its
pending inputs; the caller answers with another `send_message`. Hotline does not park an MCP task
in `input_required` for `tasks/update` (headless Claude Code, the Agent SDK and VS Code cancel such
a task).

**MCP-16.** *(proposed)* A worker sees the caller through `carry=` (TSK-6): each request that may
start a task carries `hotline-carried-agent` (any client-sent one is stripped first) and
`hotline-carried-task` (STA-10).

**MCP-17.** *(proposed)* MCP `tasks/cancel` on a path A task cancels the turn as STA-13 does.

## `get_task`

**MCP-18.** *(proposed)* Inputs: `task_id` (required), `wait_seconds` (clamped as MCP-10, default
`0`), `cancel` (boolean, default `false`). It returns MCP-11's output; with `wait_seconds` it waits
for a change (STA-5) first; with `cancel` it cancels (STA-13) and returns the result. A task that
doesn't exist or belongs to another caller is `Task 'tsk_…' not found.`

## Resources, instructions, skill

**MCP-19.** *(proposed)* Resources: `agent://<name>` is the agent's A2A card (A2A-5);
`task://<task_id>` is the caller's task record without `backend_state`, and not found for any other
caller.

**MCP-20.** *(proposed)* The server instructions, under 800 characters, name the caller's identity
(from `request_values()`) and the tools `list_agents` and `send_message`.

**MCP-21.** *(proposed)* A bundled `hotline` skill teaches reusing `context_id`, answering
approvals and polling etiquette.

## Errors

**MCP-22.** *(proposed)* No error carries a stack trace, a backend URL's userinfo or a token. A
backend failure is not a tool error: the task is `failed` with a sanitized `status_message`, and
`send_message` returns it, so the caller has the `task_id` and the reason.
