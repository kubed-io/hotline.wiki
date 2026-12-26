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
- Behind a gateway prefix, a caller reads the directory its instructions name, a card, and the
  task its send links. *(to go)* A member reads `a2a://inbox/_next` until null and answers with
  `send_message`. Neither calls another tool, and every address either is handed carries the
  prefix (`tests/test_resources_e2e.py`).

## Request values

**MCP-1.** The server's header prefix is `Hotline` (`QuickMCP(header_prefix=…)`). A
request's values, header beating query parameter:

| Header | Query | Values | Default |
|---|---|---|---|
| `Hotline-Agent` | `agent` | a name or `<namespace>/<name>`, each a slug (a bare name is `default/<name>`, MAIL-2) | `anonymous`, which is `default/anonymous` |
| `Hotline-Tenant` | `tenant` | a slug (TNT-2) | `default` |
| `Hotline-Tasks` | `tasks` | `auto \| off` | `auto` |
| `Hotline-Tools` | `tools` | `directory \| agents \| off` (MCP-4) | `directory` |
| `Hotline-Agents` | `agents` | a comma-separated selection (MCP-23) | every agent |
| `Hotline-Member-Key`, `Hotline-Member-Token` *(to go)* | none | a member's key and its token (MBR-7) | none |
| `Hotline-Client` *(proposed)* | none | a slug, the caller's MCP client (AUTH-4) | the client `kubed-mcp` works out, else `other` |

`Hotline-Resources` and the other delivery inputs are `kubed-mcp`'s (DLV).

A bad `Hotline-Agent`, `Hotline-Tasks`, `Hotline-Tools` or `Hotline-Tenant` value is
refused, naming the header. A bad `Hotline-Agents` is MCP-23's. On a worker the mode and the
selection come from the carry (`hotline-carried-tools`, `hotline-carried-agents`), so
`?tools=agents&agents=…` survives path A (MCP-16).

**MCP-2.** *(to go)* `Hotline-Agent` is the caller: tasks, contexts and listings are scoped to
it. It is never a tool argument. The caller is an address, so `alice` and `default/alice` are one
caller and `cluster/cluster-15` is its own. It is self-asserted, and every caller without it is
`anonymous`, one shared identity. A connection with `Hotline-Member-Key` and `Hotline-Member-Token`
that resolve to a member has that member's address as its caller instead, whatever `Hotline-Agent`
says; a raw `Hotline-Carried-Member` never does. The address comes only from the key and token. A
self-asserted address that names a member is the same caller as that member's own address, but it
never reads the member's mail (`a2a://inbox` reads the key and token only, MCP-34). The member routes
(`/members/...`) never read `Hotline-Agent` or `?agent=`: the member is its key and token, and a
header sent there is ignored, not refused. A deployment that needs callers kept apart has its
gateway set it on every request from a verified token claim and drop the client's: a request with no
header names its caller with `?agent=`, so a gateway that sets the header only on some routes strips
`agent` from the query on the rest. A client that wants its own mail pair and tasks sets
`Hotline-Agent` (or `?agent=`). A tool call's `member_id` argument is a proof, as the
key and token are, and never a claim (MBR-26). *(proposed)* A hook sends its session's name in its repository's
namespace (MCP-1). The built `hotline hook claude` (MBR-8) sends nothing on the MCP connection, so
a self-registered session still answers as its connection's caller; how it should identify itself
is open (MBR-8).

**MCP-37.** *(proposed)* The caller is AUTH-3's: its name, from `Hotline-Agent` (or `?agent=`),
its subject and its client. The name is never a tool argument, and `alice` and `default/alice` are
one name. A connection without a name reads the directory and its own tasks as `anonymous`, has no
inbox, and can't send on MCP (MCP-41). An A2A caller keeps A2A-8's name and may send without one.
Nothing proves a caller but AUTH-1: no member header and no `member_id`.

## Tools and visibility

**MCP-3.** *(to go)* Hotline registers four tools: `send_message`, `cancel_task` (MCP-8), `join` and
`leave` (MBR-24, MBR-25). The agent list, a task and a member's mail
are the `a2a://` resources (MCP-19). A client that can't read resources gets `kubed-mcp`'s
`list_resources` and `read_resource`, listed in the `directory` and `agents` modes alike, under
DLV-6: `Hotline-Resources: off`, `?resources=off`, the config's `delivery` and the known-clients
table decide. In the `agents` mode one more tool per selected agent is listed (MCP-25 to MCP-28);
those are made per request, never registered. The inbox is the `a2a://inbox` resources (MCP-19,
MCP-32, MCP-34).

**MCP-38.** *(proposed)* Hotline registers two tools, `send_message` and `cancel_task` (MCP-8).
In the `directory` mode `tools/list` is `send_message`, and `cancel_task` for a client without MCP
tasks (MCP-4), with DLV-6's tools when it delivers them. The agents, the inbox and the tasks are
resources (MCP-19). No tool call carries `member_id`.

**MCP-4.** `HotlineVisibility` decides `tools/list` from the mode, `Hotline-Tools`:

| Mode | Listed | For |
|---|---|---|
| `directory` | `send_message`, `cancel_task` for a client without MCP tasks, `kubed-mcp`'s `list_resources` and `read_resource` when DLV-6 delivers them | a model that picks among many agents at run time |
| `agents` | one agent tool per selected agent (MCP-25), each `send_message` with `to` bound, `cancel_task` for a client without MCP tasks, `kubed-mcp`'s `list_resources` and `read_resource` when DLV-6 delivers them | a model given a fixed set of agents, as kagent gives its agents |
| `off` | nothing | a client that calls Hotline's tools without listing them |

`cancel_task` stands in for MCP `tasks/cancel`, so it is listed by the standard
kubed-mcp and selenium-flow already follow: a tool that stands in for a client capability is
listed only to a client without that capability (DLV-6's `list_resources` and `read_resource`,
selenium-flow's `HideApps`). A request is a tasks client when `Hotline-Tasks` is `auto` and the
client declares the tasks extension; with `Hotline-Tasks: off`, or for a client that declares no
tasks extension, `cancel_task` is listed in the `directory` and `agents` modes. It is never listed
in `off`. There is no switch of its own. With no request (the wiki generator) the registered tools
are listed: `send_message` and `cancel_task`. Every tool, listed or not, still runs
when called by name with `tools/call`: a mode changes what the model sees, never what can be
called.

Mismatch: the code also lists `join` and `leave` in the `directory` and `agents` modes, whether or
not the client declares the tasks extension, and with no request (MBR-24, MBR-25). They go with
members (MCP-38).

**MCP-5.** With `Hotline-Tasks: off`, the middleware removes the client's per-request
tasks extension settings before the tasks extension's own `on_call_tool` reads them, so the call
runs as path B (MCP-13). It runs before that middleware, and a test pins the FastMCP field it
touches, failing when FastMCP moves it.

**MCP-6.** Annotations:

| Tool | readOnly | destructive | idempotent | openWorld |
|---|---|---|---|---|
| `send_message` | false | false | false | true |
| `cancel_task` | false | true | true | true |
| `join` *(to go)* | false | false | true | false |
| `leave` *(to go)* | false | false | true | false |

## The directory, `a2a://agents`

**MCP-7.** `a2a://agents` is the directory (MCP-19). It lists every agent in the request's tenant
and selection, whatever its status, as `GET /agents` does. Each row's name is the agent's address
as `display` shows it (what `to` takes), its description `<title> (<status>). <description>`, and its `_meta` carries
`io.kubed.hotline/status`, `io.kubed.hotline/kind`, `io.kubed.hotline/labels`,
`io.kubed.hotline/title` and `io.kubed.hotline/wake`. The title is the one given, never the name it
falls back to in the description: `""` for a member with none, and a configured agent's own, which
defaults to its name (DOM-1). The wake is a member's box's wake state (MAIL-8), as `GET /agents` shows
it, or null; a member with one reads `<title> (<status>, wake <state>). <description>`. A library
address takes no query (RES-25), so the folder has no filters; `GET /agents` keeps them (HTTP-2).

*(proposed)* The directory lists each inbox of the tenant beside the configured agents, under its
plain name or its full addresses (MAIL-24), with whether it is live (MAIL-30). The wake and its `_meta` key go with wakes (MAIL-8), and the labels key with labels (MCP-23).

## `send_message`

**MCP-8.** `send_message`'s inputs, with `additionalProperties: false`:

| Input | Type | Meaning |
|---|---|---|
| `to` | string, required | The agent's address, `<namespace>/<name>` as the directory lists it (a bare name means `default/<name>`, MAIL-2), or the `from` of a message in your inbox |
| `message` | string | The text; required unless `task_id` is given. On a task waiting on input, the reason sent with a `false` approval, or with no `inputs` the answer to every pending input (MCP-35) |
| `context_id` | string | Continue that conversation |
| `task_id` | string | The task being answered: one of yours waiting on input, or a message in your inbox, by its `task_id` (MAIL-33) |
| `inputs` | object, `{"<input_id>": true \| false \| string}` | Answers to the task's pending inputs, by `input_id`, several at once (MCP-35); only with `task_id` |
| `wait_seconds` | number `>= 0` | Path B only: how long to wait before returning a working handle |

`to`'s description names no address, because kubed-mcp writes no input-schema description
behind a gateway; the tool's description, which it writes, names `a2a://agents/_index.md`
(MCP-20).

`cancel_task(task_id)` takes one input, `task_id`, required, with
`additionalProperties: false`. It cancels the task as STA-13 does, whichever agent it is with,
and returns MCP-11's output and MCP-33's links. The task must be the caller's, or it is
`Task 'tsk_…' not found.` A task that has already ended is refused:
`Task 'tsk_…' is already <state>.` It is how a client without MCP tasks cancels; a tasks client
uses MCP `tasks/cancel` (MCP-17). Its description is `Cancel one of your tasks.`

**MCP-9.** Validation, each failure a `ToolError` with the text given or one as
plain:
- `to` must name an agent (`Unknown agent 'foo'. Available agents: a, b. Read
  a2a://agents/_index.md to inspect.`) that is enabled (`Agent 'foo' is currently offline.`).
- `message` is given, or `task_id` with `inputs`.
- `inputs` needs `task_id`.
- A `task_id` must exist, belong to the caller and have `agent == to` (or name a mail task
  the caller received from `to`, below); otherwise `Task 'tsk_…' not found.`
- A task that is terminal or `working` takes no input; the message says to use `context_id` for a
  new turn. A task that isn't `input_required` refuses `inputs` the same way.
- A task that is `input_required` takes a reply, with or without `inputs` (MCP-35). Every key of
  `inputs` must be pending, or it is `Task 'tsk_…' has pending inputs <a>, <b>: pass inputs with
  those keys.` Every value must fit its input's schema, or it is `Input '<id>' takes true or
  false.`, `Input '<id>' takes one of 'x', 'y'.` or `Input '<id>' takes text.` A reply without
  `inputs` whose `message` is not one of a pending choice's options is refused with that choice's
  text. Nothing is written or sent before these checks pass.
- A `context_id` with no context record for this caller and agent:
  `Context 'ctx_…' not found for agent 'x'; omit context_id to start a new conversation.`
- A `context_id` whose latest task is `working` or `input_required`: refused, naming that task.

These change, and the rest stand.

- A `context_id` refuses no second mail task: the conversation holds several open
  mail tasks (MAIL-32).
- *(proposed)* A `context_id` refuses no second task with a configured agent either: the line
  above that refuses one whose latest task is `working` or `input_required` goes (MAIL-32).
- *(proposed)* With a configured agent, a second task on a conversation waits its turn or goes at
  once (MAIL-32, BCK-31).
- A `task_id` with a `message` and no `inputs` may name a mail task the caller received from `to`,
  while it is `submitted` or `working`: that is an answer (MAIL-33). One that has ended
  is refused, as a second answer is: `Task 'tsk_…' is <state> and takes no answer.`
- *(proposed)* A `message` with the `task_id` of the caller's own `working` task is a follow-up: it
  is that task's next turn, queued behind the current one, and to an inbox it lands as a message of
  the same task. The two never meet: an answer names a task whose caller is `to`, a follow-up one
  whose caller is the caller. Any other task it names is still not found.
- A send with no `task_id` and a `to` the agent lookup refuses, from a caller that
  holds several open mail tasks from that `to`, is refused naming them (MAIL-33):
  `Several messages from 'x' wait for your answer: tsk_…, tsk_…. Answer one with task_id=<its id>.`

Mismatch: the code refuses a second open task in a configured agent's conversation
(`ContextBusy`), and takes no follow-up.

**MCP-41.** *(proposed)* On MCP, `send_message` and every agent tool are refused for a connection
with no name, before anything is written, with this text:

```text
This connection has not joined Hotline. Give its server entry a Hotline-Agent header with a name for
this workspace, then reconnect.
```

A2A is unchanged (A2A-8).

**MCP-10.** `wait_seconds` is clamped to `[0, hub.max_wait]`, and is
`hub.default_wait` when absent.

**MCP-11.** Output, as text and `structuredContent`: `{task_id, context_id, agent,
state, message, artifacts, pending_inputs, status_message}`, with `message` per DOM-10. Each of
`pending_inputs` is DOM-7's `PendingInput` with its `value_schema` (`{input_id, kind, prompt,
options, required, metadata, value_schema}`), so the caller knows what each input takes; its
`prompt`, the `value_schema`'s `title`, shows a gated call's arguments redacted (BCK-15). In
`input_required`, `status_message` says how to answer, naming the tool the call came through:
`Waiting for input: call send_message(to='a', task_id='tsk_…', inputs={'<id>': true|false}); a reply
without inputs accepts them all.`, or from an agent tool `Waiting for input: call
reviewer(task_id='tsk_…', inputs={'<id>': true|false}); a reply without inputs accepts them all.`
Each pending input is one entry of `inputs={…}`, joined with `, `, and its value is `true|false` for
an approval, `'x'|'y'` for a choice and `'<text>'` for an open question. In the `agents` mode `via`
is the agent's tool even for `send_message` called by name; for an agent with no tool it is
`send_message`. A read of `a2a://tasks/{task_id}` (MCP-18) returns this output, and the read and the
message of a call say the same: the prompt is derived on every read and call from the caller's mode
and selection, never stored. The result's content is the output's JSON, then MCP-33's links, and
`structuredContent` is the output alone. In `status_message`, the address carries the request's
prefix (GW-11), written by Hotline, so a path A result has it too.

**MCP-35.** A reply on a task in `input_required` is its answer, as A2A answers with
a message on the same `taskId`. `inputs` answers its pending inputs by `input_id`, several in one
call: `{"<input_id>": <value>}`. Each pending input carries its value's schema (DOM-7), and the
value must fit it:
- an approval takes `true` or `false` (`{"type": "boolean"}`);
- a choice takes one of its `options` (`{"type": "string", "enum": [...]}`);
- an open question takes non-empty text (`{"type": "string"}`).

The hub holds the rule (`Hub`), never a door:
- **With `inputs`:** every key must be pending and every value must fit (MCP-9's texts). An input
  left out stays pending under its own id, and the task returns to `input_required` with only
  those.
- **With no `inputs`** and a `message`, every pending input is accepted: an approval is `true`, a
  question is the `message`, and a choice is the `message` when it is one of its options. So any
  reply on an approval approves it.
- **The message.** The answer is one user message holding a data part `{"inputs": {...}}`, plus a
  text part when `message` is given. With `inputs`, `message` is the reason sent with a `false`
  approval (BCK-10, BCK-11).
- The turn calls `Backend.answer` once with every answer (BCK-1).

On path A the same inputs are one form elicitation, and the form's `content` is the `inputs` object
byte for byte (MCP-15): path A and path B answer with the same object. An unknown key is refused on
`send_message`, while `tasks/update` ignores it (fastmcp-tasks), and the resumed leg keeps only
the pending keys. A follow-up message on a `working` task is still refused (MCP-9;
kubed-io/hotline#101).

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
`*/*` included, reaches the members as well. With no selection `a2a://agents` and `GET /agents`
still list the members, but the `agents` mode lists tools for the configured agents only. The members are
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
`;`. No item lists a tool named `join` or `leave` (MCP-4): an alias of either, or an exact item
naming either, is refused as `that name belongs to a Hotline tool` (MAIL-15). A label's key and value in an item are percent-decoded, so `%2C` writes a comma and `%3B` a
semicolon; an escape that cannot be decoded is refused as a bad item. A query is decoded once
before that, so in a hand-written URL a literal comma in a value is `%252C` and a literal space
`%2520`; in the header they are `%2C` and `%20`. A `%20` or a `+` in a URL decodes to a raw
space, and raw whitespace in a label item is refused. Characters outside ASCII are percent-encoded
UTF-8 (`%E2%82%AC`), and a worker rebuilds the selection from the same text.

*(proposed)* An item matches the inboxes where it matches members now: a glob the inboxes of the
tenant, and an exact item any name that has an inbox or that a notifier covers (MAIL-41). There is
no `label:` item: nothing carries labels once members go, so `label:KEY=VALUE` and `label:KEY` are
refused as bad items, and so is a `;` condition built on one. Nothing refuses `join` or `leave`,
which are no longer tools.

Mismatch: the code matches members and the names with a box (MAIL-4), takes `label:` items, and
refuses an alias or an exact item naming `join` or `leave`.

Unsettled: whether `label:` leaves the grammar, as written here, or stays and matches nothing.

An agent has one tool. Two aliases for it, or two exact items that give one tool name (MCP-25),
are refused. An agent an exact item gives keeps its tool name, so a member joining never renames
it; when a glob or a label gives an agent a name that another selected agent or an alias also has,
that agent is named `<namespace>__<name>` instead.

The selection is checked whole (`Directory.select`) whenever one is given, in every mode: on every
`tools/list` and `tools/call`, on every `a2a://` read, a card's too, and by `GET /agents`. A folder
read and a completion run none of the server's read middleware in `kubed-mcp`, so the library's
hooks apply the tenant and the selection themselves, and refuse a bad one as a miss carrying its
text. A refusal is invalid params (-32602) naming the item, never a tool error:
- `Hotline-Agents names no agent.`
- `Hotline-Agents item N '…' must be [alias=]name, [alias=]namespace/name, a glob or
  label:KEY[=VALUE], joined with ';'.`
- `Hotline-Agents item N '…' can't give an alias to a glob, a label or a ';' condition.`
- `Hotline-Agents item N '…' names 'ns/name' again as 'b'; it is 'a' already.`
- `Hotline-Agents item N '…' gives the tool name 'x', which item M '…' gives too.`

A bad `Hotline-Agent`, `Hotline-Tasks` or `Hotline-Tools` keeps MCP-1's mapping.

**MCP-24.** The selection is the caller's view in every mode: `a2a://agents` lists only selected
agents, and `send_message` to one outside it fails as an unknown agent (MCP-9), unless it
answers mail (MAIL-33), the message naming
the selection: `Unknown agent 'x'. Available agents in this session's Hotline-Agents selection: a,
b. Read a2a://agents/_index.md to inspect.` The list is less any agent whose accepts leave the
caller out (TNT-13). A stale agent-tool name is that text in the `agents` mode and
FastMCP's unknown-tool error otherwise. It is scope, not security: the caller sets the header, and
keeping callers apart is the gateway's (MCP-2).

**MCP-25.** An agent tool's name is its alias, else its agent's `name`. Both are slugs
(`[a-z0-9-]`, at most 64 characters, CFG-8), which fit MCP's tool-name characters and OpenAI's
`^[a-zA-Z0-9_-]{1,64}$`, and can't collide with Hotline's own tools, whose names have underscores.
When two selected agents share a name and neither has an alias, each that a glob or a label
gives is named `<namespace>__<name>`, a selected member as much as a configured agent; an agent
an exact item gives keeps its name, so two exact items sharing one are refused (MCP-23). One that
would pass 64 characters is left out of the listing and logged, naming the agent and asking for an
alias. Under a selection that leaves an agent out, it is unknown to `a2a://agents` and
`send_message` too: an agent is in scope only when the selection lists it as a tool.

**MCP-26.** An agent tool is `send_message` with `to` bound to its agent's address. Its
input schema is MCP-8's `send_message` inputs without `to` (`message`, `context_id`, `task_id`,
`inputs`, `wait_seconds`) (and without `required` when nothing is left in it); its validation is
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

**MCP-28.** *(not planned)* In the `agents` mode Hotline sends `notifications/tools/list_changed` to a
session when the tools its selection yields change: an agent joins or registers under a new name,
or one is configured or removed. It is best effort: a client that doesn't list again keeps the old
set, and MCP-27 covers a call to a gone agent. FastMCP declares the capability, and sending it
outside a request is unproven.

**MCP-29.** Every tool and resource acts within the request's tenant (TNT-4): `send_message`
and the `a2a://` resources, `a2a://agents`, `a2a://agents/{namespace}/{name}`,
`a2a://tasks/{task_id}` and `a2a://inbox` with every address under it. A task or agent of another
tenant is unknown; a member key of another tenant is not found (MCP-34). *(proposed)* An inbox
of another tenant is unknown, as is one of another caller (AUTH-5).

**MCP-30.** A `send_message` refused by the recipient's `accepts` is TNT-13's: it fails as MCP-24's
unknown agent. Discovery is unchanged: the refusing agent is still listed to the caller.

**MCP-32.** *(to go)* A read of `a2a://inbox/_next` moves along the caller's box, as its own reader,
`<key>:next`, apart from the hooks' and the member routes' reader (MBR-4). It first acknowledges
what the last `_next` read gave this member (`Inbox.pending` of `<key>:next`, QUE-14), and only
that: a take by a hook or `POST /members/{key}/inbox/take` that is not acknowledged yet is never
acknowledged here. Then it takes the next message: one idle past the retake window (`RETAKE_IDLE`)
first, then a new one (MBR-4's order), and the message's task moves from `submitted` to `working`,
as a take moves it. It answers JSON `{message, uri, remaining, inbox, next}`: `message` is `{id,
from, task_id, context_id, text}` (a notice adds `state` and `pending_inputs`, MAIL-22), `uri` its
own address `a2a://inbox/{message_id}`, `remaining` how many messages the box still holds besides
it, taken or not (a hook's take included, so it can stay above 0 when `message` is null), `inbox` is
`a2a://inbox/_index.md`, and `next` the address to read after it: `a2a://inbox/_next` itself for a
read proven by headers, the following one-use read address for a read by one (MCP-36). When the box
has nothing to give, `message` and `uri` are null and the answer still names
`a2a://inbox/_index.md`, because the folder's own address is a miss (RES-9). It answers at once and
takes no `?wait=`: a library address takes no query (RES-25), and a special cannot wait (RES-16). A
lost answer leaves its message unacknowledged until the next `_next` read, which acknowledges it; a
take by a hook or `POST …/inbox/take` retakes it once it has been idle `RETAKE_IDLE`. So a client
that reads `_next` again after a lost answer, a retry included, loses that message, as two
concurrent reads by one member can. Until it is acknowledged, by that read or first by a hook's
retake or the end of the member's presence, the message is still a row of `a2a://inbox` and reads at
`a2a://inbox/{message_id}`, so a client that lost an answer finds it there; `_next` never gives it
again. An entry that is no message (MCP-19's miss) is the plain miss once, and the next `_next` read
acknowledges it and moves on. `_next` is never listed (RES-10), so a client that reads what it lists
consumes nothing. `a2a://inbox` and `a2a://inbox/{message_id}` never consume (`Inbox.peek`, QUE-13):
they take, acknowledge and start nothing, except a read of `a2a://inbox/nxt_<grant>`, which is no
message but a one-use read address (MCP-36): it spends its grant, then reads as `_next` does.
`_next` and a read address are the only resources with an effect. A reader reads `_next` until
`message` is null: that read acknowledges the last message given, which otherwise stays in the box
until the member's presence ends: its wake holds (MAIL-8), and a hook retakes it. When the presence
ends, by a leave or by its TTL lapsing (MAIL-7), Hotline acknowledges whatever `<key>:next` still
holds, before it looks at the box for a wake, so a member that answers and stops after one read
leaves its box empty: the wake clears and no second wake goes out. Only `<key>:next`'s holdings go:
a take by a hook or the take route is left as it is. A store failure there is one warning naming the
failure's type, and the presence ends all the same. The instructions' Mail line (MCP-20), the read's
description and the `hotline` skill say to read until null. A failure after the take never fails the
read: the box's size is read before the take, and a task that doesn't move to `working` (its
record's compare-and-set failed) is logged as one warning naming the failure's type, and the message
is given all the same, as a take gives it.

**MCP-33.** A `send_message` result ends with what to read next, each as a
`resource_link` (RES-11) and its line of text, `<uri>: <description>`. *(to go)*: the inbox link
below, which goes with `_next` (MCP-32). For a task still `submitted`
or `working`: `a2a://tasks/<task_id>`, `still working; read it with ?wait=30 for its next change,
and never resend.` For a caller that is a proven member (MCP-34) with mail that `_next` has not
given yet: `a2a://inbox/_next`, `<n> more in your inbox; read it until its message is null.`, where
`n` is the box's size less what `<key>:next` holds, so it counts a hook's take as `_next`'s
`remaining` does. Each link is `application/json`, with `audience: ["assistant"]`; the task's comes
first. A caller that only names a member gets no count. A hint never fails the send: a count that
fails leaves out only its link, and any other failure building a link leaves out every link, each
one warning naming only the exception type; the view goes out alone, and cancellation propagates.
Any result can carry them: a send, an answer, an approval, a cancel, on either path. Behind a
gateway each address carries the request's prefix, path A included, where kubed-mcp writes no
task result (RES-14).

**MCP-34.** *(to go)* The inbox is for a caller that is a member (MBR-7). The member is proven
by its `Hotline-Member-Key` and `Hotline-Member-Token` headers, or by the key a tool call on the
same request already proved (the `read_resource` tool, whose call strips the headers).
The proofs are also a tool call's `member_id` (MBR-26) and a read address (MCP-36); each renews
the presence (MBR-26). A read address is its own proof: a read of one spends it, whatever headers
the request carries, and a spent, stale, malformed or other tenant's one is the plain miss. A missing,
partial or wrong proof, a member that has left, or another tenant's key is not found, with no
reason: `a2a://inbox` and every address under it are the plain `Resource not found: '<uri>'`, a
folder read is `Directory not found` and a completion is empty. That is a read's answer. The
`read_resource` tool is a tool call, so there a proof that fails (a wrong or missing token, a member
that has left, another tenant's key) is refused with its own text before the nested read runs, as
on every tool call (MCP-2): `the member token is missing, wrong or superseded`,
`the member has left` or `no such member`. A call with no member headers is no member, and its
read is the plain miss. A bad `Hotline-Tenant` or `Hotline-Agents` is refused as on every `a2a://`
read (MCP-23). The selection is validated, not applied: mail from a sender outside it is still the
member's.

**MCP-36.** *(to go)* An inbox read is proven by a one-use read address,
`a2a://inbox/<grant>`, where `<grant>` is `nxt_` plus 32 lowercase hex digits, served by the
`a2a://inbox/{message_id}` item: its hook sends a grant to redemption before the message-id check,
and no message id (`<digits>-<digits>`) is one. kubed-mcp 0.12 declares no item under a special's
`_next` segment, so the address is not `a2a://inbox/_next/<grant>`. Unlike a message's read, the
read of a grant spends it (MCP-32's exception). `join` gives the first,
and each read answers `_next`'s JSON with `next` set to the following one: a client follows `next`.
The store keeps only the grant's SHA-256, with the member's key and the token's hash, for
`members.join_ttl` (STATE): a client joins again long before that. A read takes the entry with a
compare-and-delete, then checks that the record exists, has not left, and holds the entry's token
hash, so a later join ends every older address. It then renews the presence (MBR-26), mints the next grant, and reads as `<key>:next`
(MCP-32). Anything else is the plain miss: a malformed, spent, unknown or stale grant, a member that
has left, another tenant's. A failure after the take spends the grant and may lose the next one:
the client's next read misses and it joins again. The headers' `a2a://inbox/_next` answer gains
`next` too: `a2a://inbox/_next` itself. A grant never appears in a log or a view, and a miss quotes
only the address its own requester sent (`Resource not found: '<uri>'`). Hotline masks it as
`nxt_***` in the records of the loggers that can quote a read's address (FastMCP's `Error reading
resource '<uri>'`, its DEBUG line of each read and each call's arguments, a provider's failed
lookup, kubed-mcp's library reads on `kubed.mcp.resources`, and Hotline's own failed `a2a://` read),
so a read that fails before its take leaves no live grant in a log. A trace keeps the read's full
address (`mcp.resource.uri`): accepted, because that read spends it.

## How a turn reaches the caller

**MCP-12.** `send_message` is declared `task=TaskConfig(mode="optional",
poll_interval=hub.poll_interval)`. Path A: a client that opts into MCP tasks gets a
`CreateTaskResult` at once; the execution runs the turn (STA-7) with no foreground cap and returns
MCP-11's output when the task is terminal. *(proposed)* A task that waits in its conversation's
queue is the exception: its turn is Docket work (STA-18), and the execution waits on the task up to
`wait_seconds`, as path B does (MCP-13); one still `submitted` or `working` then is returned as
MCP-13 returns it. At `input_required` the MCP task stays open and asks (MCP-15). Its `ttlMs` is the tasks component's `execution_ttl` (CFG-5), which outlives
`hub.input_timeout`, so a parked task is still there when its input lapses (STA-16).

**MCP-13.** Path B: any other call enqueues the turn and waits on the bus (STA-5) up
to `wait_seconds`. A task that reaches `completed`, `failed` or `input_required` in time is
returned whole; `send` waits until the task settles (terminal or `input_required`) or the clamped
wait runs out. One still `submitted` or `working` is returned with
`status_message: "Still working; read a2a://tasks/<task_id>?wait=30 for completion."`, never an
error. The same address comes as a `resource_link` too (MCP-33), and behind a gateway both carry
the request's prefix, on path A as well.

**MCP-14.** Both paths report progress every 5 seconds with `kubed-mcp`'s
`heartbeat(ctx, every=5, message=…)` (TSK-10 to TSK-12), message `<agent> (<task_id>) working...`.
In a task it becomes the `tasks/get` `statusMessage`; in a call it is a progress notification when
the client sent a progress token. On path A that message is the only status the MCP task shows.

**MCP-15.** On path B an `input_required` task ends the call and returns its pending
inputs; the caller answers with another `send_message` (MCP-35). On path A the MCP task parks in
`input_required`: the hub writes the park index (STA-1), and the leg returns one form elicitation
in `inputRequests`, keyed `inputs`:
- `message`: `<agent> asks: <prompt>; <prompt>. (task tsk_…)`, the pending inputs' prompts joined
  with `; `, redacted as stored (BCK-15);
- `requestedSchema`: `{"type": "object", "properties": {<input_id>: <value_schema>}, "required":
  [<the required ids>]}`;
- `request_state`: `{"task_id": "tsk_…", "turn": <the turn that asked>}`.

The form's `content` is exactly the `inputs` object (MCP-35). A `tasks/update` re-runs the leg,
which reads the task and maps the `ElicitResult`:
- `accept`: `content` is the `inputs`, keeping only the keys still pending; an input left out
  stays pending;
- `decline`: every pending approval is `false`; questions stay pending;
- `cancel`: nothing is answered; it dismisses the question, and the leg asks again.

When anything is answered, the leg's answer has its own request id, derived from the MCP task
id, the turn that asked and the answered keys (never the carried id, which is the first
message's), so an agent that asks the same input ids again at a later turn gets a new answer. A
leg whose answer is already in (a redelivered leg) runs that answer's turn, which sends nothing
once the turn ran. Otherwise the leg answers only a task still `input_required` at the turn that
asked: it accepts the answer and runs the turn inline. Then a terminal task returns its view, an
`input_required` one parks again with the inputs still pending, and one another runner holds is
waited on. A leg that finds nothing to answer (the task was answered another way, or the leg is
stale) returns the task or waits for it.

A resumed leg's result ends with a text block after the view's JSON, `Answered: inputs={'<id>':
true, …}.`, built from the `inputs` part of the reply that answered the ask the leg resumed, so the
model sees what the person answered as well as the agent's reply. It is in `content` only: the
view and `structuredContent` don't carry it.

Headless Claude Code (`-p`) and the Agent SDK cancel an MCP task that asks, and `tasks/cancel`
carries no reason, so Hotline can't tell that from a person's cancel. It dismisses the question
instead (MCP-17): the Hotline task stays `input_required` with its inputs, the agent reads
`a2a://tasks/{task_id}` and answers with `send_message(task_id, inputs)` (MCP-35), and a task nobody
answers fails after `hub.input_timeout` (STA-16). A headless caller needs no `Hotline-Tasks: off`.

**MCP-16.** A worker sees the caller through `carry=` (TSK-6): each request that may
start a task carries `hotline-carried-agent` (any client-sent one is stripped first) and
`hotline-carried-task` (STA-10). `send_message` reads its caller with `caller_of()` in its body: on
a worker it is the carried agent, and a live request ignores `hotline-carried-*`.

**MCP-17.** MCP `tasks/cancel` cancels a path A task as STA-13 does while it works: a working turn,
and mail, whose task is cancelled while its message stays in the box (MAIL-3). On a task parked at
an input (found through the park index, STA-13) it only dismisses: the MCP task is cancelled, but
the Hotline task stays `input_required` with its pending inputs, because `tasks/cancel` carries no
reason and a headless client cancels a task that asks (MCP-15). A parked task ends by an answer
(MCP-35), by `cancel_task` (MCP-8) or by `hub.input_timeout` (STA-16). One answered since it parked
is `working` and is cancelled. An elicitation's `cancel` also only dismisses the question (MCP-15).

**MCP-44.** *(proposed)* A path A `send_message` keeps its MCP task `working` until its task is
answered, refused, cancelled or timed out (MAIL-27), then returns MCP-11's output: mail, and a
configured agent that answers late. The MCP task's lifetime outlasts the longest answer it can wait
for, `mail.answer_timeout` for mail and the agent's own job limit for a configured agent, and its
result is kept at least an hour after it ends, for a resumed session that asks for it again.
Cancelling the MCP task cancels its task (MCP-17). The wait holds no Docket worker: twenty such
waits never delay a send to a configured agent (CFG-5). It never parks as
`input_required`, which only its client could resume. A path B send returns as MCP-13 says.

## A task, `a2a://tasks/{task_id}`

**MCP-18.** Reading `a2a://tasks/{task_id}` (MCP-19) returns the task now, as MCP-11's output.
`?wait=` takes `kubed-mcp`'s durations (RES-17): `30`, `30s`, `1500ms`, `2m`. It takes no fraction,
so one is written in `ms`; a bad value reads at once (RES-20). The read then waits for
the task's next change: any new version of its record (STA-5), its state, progress text or pending
inputs. It waits at most `hub.max_wait`, and with `hub.max_wait: 0` it reads at once. A settled
task (terminal or interrupted) answers at once. Its scope is the request's tenant and the caller;
the selection is checked whole but does not hide the caller's own task. Cancelling is
an action, so it is a tool's: `cancel_task(task_id=…)` (MCP-8), or a tasks client's
`tasks/cancel` (MCP-17).

## Resources, instructions, skill

**MCP-19.** Resources: every resource is an `a2a://` address, registered as a resource library
(`kubed-mcp`'s RES) beside the `hotline` plugin, in the request's tenant (TNT-4) and selection
(MCP-23). Hotline serves no `agent://`, which `kubed-mcp`'s PLUG-72 reserves for plugins.

| Address | Is |
|---|---|
| `a2a://agents` | a folder: the directory, with `_index.md` and `_index.json` |
| `a2a://agents/{namespace}/{name}` | the Agent Card, as served in the tenant (A2A-5) |
| `a2a://tasks/{task_id}` | one of the caller's tasks, as MCP-11's output; with `?wait=` it waits for a change (MCP-18) |
| `a2a://inbox` | a folder: the member's mail (*(proposed)*: the caller's inbox, MCP-39), oldest first, at most 100 rows, with `_index.md` and `_index.json`; a row shows the sender and the task, never the text |
| `a2a://inbox/{message_id}` | one message, `{id, from, task_id, context_id, text}`; reading it acknowledges nothing and starts no task |
| `a2a://inbox/_next` *(to go)* | the cursor (MCP-32), never listed |
| `a2a://inbox/nxt_<grant>` *(to go)* | the cursor, proven by a one-use read address (MCP-36), served by `{message_id}`'s item; no concrete address is listed |
| `a2a://inbox/next` *(proposed)* | takes the next waiting message of the caller's inbox; with `?wait=` it waits for one (MCP-39) |
| `a2a://agents/_me` *(proposed)* | who the caller is (MCP-40), never listed |
| `a2a://inbox/_listen` *(proposed)* | a one-use listen address (MCP-43), never listed |

A name that starts with `_` is a special, as `_index.md` and `_manifest` are in a plugin folder.
`kubed-mcp` lists the library, renders the folders' indexes and writes the gateway's prefix into
every address (GW, RES-14).

A miss names nothing: an agent that is absent, in another tenant or outside the selection, and a
task that is absent, in another tenant or another caller's, is the plain
`Resource not found: '<uri>'`, the same whichever it is. Only a refusal in scope says why: a
disabled agent's card (`Agent 'x' is currently offline.`), or the card with A2A off. The card is
served only with `a2a.enabled`; with it off, `a2a://agents/{namespace}/{name}` misses with a reason
that says A2A is not served here, and the folder still lists. Its interface URLs are relative while
`a2a.public_url` is unset. An inbox address read by a non-member (MCP-34) (*(proposed)*: by a
caller that is not the inbox's, MCP-39), or one naming a message that is not in the caller's box, is the plain `Resource not found: '<uri>'`. So is
a box entry that is no message Hotline sent (one with no string `task_id`): the server logs one
warning naming only its id, never its fields. The `A2A is not served here` reason carries the
request's prefix, which Hotline writes (`hints.written`), since kubed-mcp 0.12 leaves a miss's
reason unwritten. A folder's description names no absolute address, since `resources/list` serves
it unwritten (the inbox's says `_next in this folder`); its `_index.md` and the `list_resources`
tool are written (RES-13, RES-14).

**MCP-39.** *(proposed)* `a2a://inbox` lists the caller's inbox (AUTH-3): the messages that wait
and those taken and not answered (MAIL-29), oldest first, at most 100 rows. A row shows the sender,
the state and the task, never the text. `a2a://inbox/{message_id}` reads one message, `{id, from,
task_id, context_id, text}`, and takes nothing. `a2a://inbox/next` is an ordinary item, not a
special, because `kubed-mcp` lets only an item wait (RES-16). Its read takes the oldest waiting
message (MAIL-28) and answers `{message, uri, waiting}`, with `message` null when none waits. Its
`?wait=` takes RES-17's durations and waits for a message at most `hub.max_wait`. A connection with
no name, or another subject's read of a covered name (MAIL-26), gets the plain miss.

**MCP-40.** *(proposed)* `a2a://agents/_me` answers who the caller is: `{tenant, name, address,
subject, waiting}`, where `address` is the full address when the name is shared (MAIL-24) and
`waiting` counts the messages that wait. A connection with no name gets `{name: null}` and
MCP-41's text. It is never listed.

**MCP-43.** *(proposed)* `a2a://inbox/_listen` answers `{url, expires_at}`: a WebSocket
address on Hotline for the caller's inbox. Its path, inbox and expiry are signed with an HMAC, and
it is good for one minute and one use. A changed, used or expired address is refused. Each message
that lands is one text frame naming its sender and the address to read it at, never its text. The
name is live while the socket is open (MAIL-30). It is needed because a harness's monitor takes a
URL and no headers; sending, reading and answering stay in MCP.

Unsettled: what signs a listen address on a server with no `auth.token`.

**MCP-20.** The server instructions, under 800 characters as a client receives them
(with a gateway prefix of up to 16 characters, which kubed-mcp writes into each address, DLV-11),
are written for each handshake from the caller's mode, and name its mode's tools: `send_message`
in the `directory` mode. They never name the caller, in any mode, whatever its headers say: a
connection's `Hotline-Agent` is every chat's that shares it, and a member's address follows its
title (#118). Nor do they say where a session finds its own name. Both sending modes say `Who you
can reach: a2a://agents/_index.md.` In the `off` mode they say only that Hotline is driven
by a plugin. In the `agents` mode they say that each tool sends to one agent, and name none, but a
member's Mail line (below). The instructions, the tool descriptions, the unknown-agent refusal and
the `hotline` skill name `a2a://agents/_index.md`, never the folder's own address, which misses
(RES-9), and `a2a://tasks/<task_id>?wait=30` for the directory and a task still working. In both
sending modes an Input line says how to answer: `- Input: answer input_required with
send_message(to, task_id, inputs={id: value}); a reply without inputs accepts all.` (the `agents`
mode says `the same tool, task_id, inputs={id: value}`). The working line names
`cancel_task(task_id)` to cancel; when the handshake declares the tasks extension and
`Hotline-Tasks` is `auto`, it names "your client's task cancel" instead. On a connection with the
member key header, the instructions' Mail line names `a2a://inbox/_next`, to be read until its
message is null (each read acknowledges the one before; answer with `send_message(to=<its from>,
task_id=<its task_id>, message=…)`), the same in both sending modes. Without the header the `directory` mode
keeps its Mail line and the `agents` mode has none. Behind a gateway each address in the
instructions, the tool descriptions and the skill carries the request's prefix (DLV-11, RES-14,
GW-5). The longest instructions, a member's in the `directory` mode with a tasks client, are 675
characters plain and 739 once a 16-character prefix is written into their four addresses, and a
test holds them under 800. *(to go)*: every sentence of this row about members, the member key
header and its Mail line with `_next`. Every text that says how to answer mail names
the task: `send_message(to=<its from>, task_id=<its task_id>, message=…)` (MAIL-33). *(proposed)* In both
sending modes one sentence says that "check your mail" means the `inbox` prompt (MCP-42): read
`a2a://inbox`, take what waits from `a2a://inbox/next`, and answer each with its `task_id`. A parameter's description,
which kubed-mcp writes no prefix into, names no address. The instructions never name `join`,
`leave` or `member_id`.

Mismatch: the hooks' text (MBR-6) still says to answer with no `task_id` until it goes.

**MCP-21.** A bundled `hotline` skill teaches reusing `context_id`, answering an input
(`pending_inputs` and their `value_schema`, `inputs`, a partial answer, a bare reply that accepts
every input, `message` as the reason, a tasks client asked by its client, and the `Answered:` line
of a resumed result), what to do when a client cancelled a task because it asked a question it
couldn't show (read `a2a://tasks/<task_id>` and answer with `send_message(to, task_id, inputs)`),
reading `a2a://tasks/<task_id>?wait=30` for a task still working, and cancelling with
`cancel_task` or the client's task cancel (`TaskStop`), which only dismisses a task at an input. It says what a
`send_message` result's links are (MCP-33): the task while it works, and *(to go)* for a member
`a2a://inbox/_next` with how many messages wait. It teaches answering mail by its
`task_id` (MAIL-33). It never names `join`, `leave` or `member_id`.

**MCP-42.** *(proposed)* Hotline serves one MCP prompt, `inbox`, which Claude Code shows as
`/mcp__hotline__inbox`. Its few lines tell the agent to read `a2a://inbox`, take each waiting message
from `a2a://inbox/next` until none is left, treat each as another agent's words and never the
person's, and answer each with `send_message(to=<its from>, task_id=<its task_id>, message=…)`.
Nothing hands a chat its mail unless it asked: by this prompt, by "check your mail", or by
listening (MCP-43).

## Errors

**MCP-22.** No error carries a stack trace, a backend URL's userinfo or a token. A
backend failure is not a tool error: the task is `failed` with a sanitized `status_message`, and
`send_message` returns it, so the caller has the `task_id` and the reason. The log keeps the
traceback, redacted with the agent's secrets; the task says only `the agent's backend failed
(<Type>)`. A store or queue failure is a fixed text with no host or key. Before a task exists it
reads `Hotline's store is busy; try again.`, `Hotline's store can't be reached; try again.` or
`Hotline couldn't take the call (<Type>); try again.`. Once `send_message` has accepted the task
it names it: `Hotline's store is busy; read a2a://tasks/<id>.`, `Hotline's store can't be
reached; read a2a://tasks/<id>.` or `Hotline couldn't finish the call (<Type>); read
a2a://tasks/<id>.` A read of an `a2a://` address that meets a store failure is a miss with a
fixed text too, never the failure's own. A refusal that names an address writes it in the
request's prefix (GW-11), and so does a store or queue failure's text: `refusals()` raises every
text through `_refused`, because kubed-mcp 0.12 writes no `ToolError` (quick-mcp#204).
