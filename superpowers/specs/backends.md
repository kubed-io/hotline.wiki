# Backends

How Hotline reaches a remote agent. A backend is one class per kind of agent, in
`kubed/hotline/backends/` or in another distribution: it implements the `Backend` interface and is
registered as a Python entry point. One ships with Hotline: `openai_responses` speaks the OpenAI
Responses API to OpenAI itself, n8n standalone Agents (their webhook channel), gateways and LiteLLM.
A second, `a2a`, is *(proposed)* (BCK-24, [#24](https://github.com/kubed-io/hotline/issues/24)): a
client of any A2A 1.0 server, such as kagent's. Providers
differ, and every difference is a field of the backend entry (CFG-15), or of an agent where its
kind allows (BCK-22), never a check on the URL or the brand.

## Use cases

- Someone outside Hotline writes a backend for their own agent protocol, publishes it as its own
  package, and an operator who installs it beside Hotline configures a backend of that kind and
  the agents that use it.
- An n8n Agent asks for approval of two tool calls in one message; the caller approves one and
  rejects the other, and the agent goes on.
- An OpenAI agent with an MCP tool that requires approval is approved through the same tool call
  as the n8n one.
- A follow-up message continues the same backend conversation, by whichever cursor that provider
  uses.

## The extension point

**BCK-20.** A backend is a subclass of `kubed.hotline.backends.Backend` that sets
`kind`, and its distribution names the class in the entry-point group `backends.hotline.kubed.io`,
the entry's name being the kind:

```toml
[project.entry-points."backends.hotline.kubed.io"]
openai_responses = "kubed.hotline.backends.openai_responses:OpenAIResponsesBackend"
```

Hotline's own backends are registered this way, in its own `pyproject.toml`, and found the same
way as anyone's. Nothing else lists them.

**BCK-21.** Discovery is `kubed-mcp`'s entry-point `Group` over `backends.hotline.kubed.io` (base
`Backend`, name attribute `kind`, required), plus Hotline's own checks. Each entry is imported
once per process. Discovery fails, naming the entry and never a value, when: an entry isn't a
`Backend` subclass; its name isn't the class's `kind`; two distributions register one name; the
group is empty, which says the package isn't installed; its `config` doesn't subclass
`BackendConfig` or doesn't declare `kind: Literal["<name>"]`; or its `agent_fields` names a field
its `config` doesn't have.

**BCK-22.** A backend names the model its `backends` entries are validated as,
`config`, a subclass of `BackendConfig` (CFG-15); `HttpBackendConfig` adds `url`, `auth` and
`timeout` for a backend reached over HTTP. The model lists `url_fields`, the fields that may hold
placeholders: `url`, `approvals_url` and `conversations_url` for `openai_responses`, and *(proposed)*
`card_url` for `a2a`. It names `agent_fields`, the settings an agent entry may set for itself and that
override the backend entry's (CFG-8). It also names `capabilities`, what a caller is told an agent
of its kind can do (DOM-3).

**BCK-27.** At load, `BackendRegistry` resolves each agent into one value of its
backend's `config` model: the backend entry, with the agent's `agent_fields` applied over it and
every placeholder filled (CFG-16), carrying the agent's `name`, `namespace` and `title`, which only
resolution sets. That flat value is what each `Backend` method receives as `agent`; the registry
keeps the agent's card fields beside it for the directory, looked up by address. A backend never
sees the unresolved entries, and a resolution that fails validation fails the load naming the
agent.

**BCK-23.** One instance serves every agent of its kind, and the container builds it
on the first use of such an agent: its `__init__` takes what it needs as annotated parameters.
Hotline registers one shared `httpx2.AsyncClient`, closed with the server, and every config section
class.
A backend holds no agent: each call is handed the loaded entry. A test replaces one with
`mcp.override(TheBackend, fake)`. The container builds it through `Implementations[Backend]`,
which `kubed-mcp` injects for the group.

## The interface

**BCK-1.** `Backend` has three async methods, each given the agent's resolved
config (BCK-27):
`send(agent, task, text, *, progress=None) -> TurnResult` (a new turn with a user message),
`answer(agent, task, answers, reason, *, progress=None) -> TurnResult` (`answers` is a
`Mapping[str, bool | str]`, the answers to one or more pending inputs by `input_id`, in the
caller's order, and `reason` the caller's text or `None`; a backend that never asks for input
leaves the default) and `cancel(agent, task) -> None`
(best effort, BCK-16; the default does nothing). `progress` is called with the agent's text so far
by a backend that streams. A `TurnResult` carries the state, the agent message, artifacts, pending
inputs, status message and the updated `backend_state` and context cursor. `BackendRegistry` maps
each configured agent's address to its resolved entry (BCK-27) and its backend.

**BCK-19.** A backend touches no store. A task's first turn takes the context's
`backend_cursor` when the turn is claimed (STA-9), not when the task is created, as
`backend_state = {"cursor": <the context's backend_cursor>}`, so a task that waited in its queue
(STA-17) continues from the tasks before it. The backend sends that cursor (BCK-4), and returns the
next one as `TurnResult.cursor`, which the hub stores back on the context record, unchecked, so the
last turn to end writes it. A `TurnResult` with `forget_context` set tells the hub to delete the
context record.

Mismatch: the code copies the cursor when the task is created.

**BCK-31.** *(proposed)* Every backend entry has `queue`, `true` by default (CFG-15). It is the
entry's alone: no agent sets its own. With `true` the conversations of its agents keep a queue
(STA-17), so a second message waits for the tasks before it. With `false` each task's turn is sent
at once, beside any open one. An `openai_responses` entry with `queue: false` and `continuity:
previous_response_id`, set or by default, fails the load, naming the backend: two open responses
would split the conversation (BCK-4).

## `openai_responses`: requests

The rest of this page is the `openai_responses` backend. Its entry adds `continuity`,
`approvals_url`, `conversations_url`, `model`, `body`, `stream` and *(proposed)* `metadata` to
`HttpBackendConfig` (CFG-15).

**BCK-2.** A request is `POST <url>` with `Content-Type: application/json` and the
agent's auth: `bearer` sends `<header>: Bearer <token>`, `header` sends `<header>: <token>`.

**BCK-3.** The body is the agent's `body`, then Hotline's keys over it: `input` (the
message text), the cursor (BCK-4), `model` when set, and `stream`. *(proposed)* It also carries
`metadata` on every request, a first message and an answer alike: the agent's own
`body.metadata`, then `hotline_context_id` (the task's `context_id`), `hotline_task_id` and
`hotline_sender` (the task's caller, `<namespace>/<name>`) over it, so the agent can tell two
messages of one conversation apart before it has returned a cursor. With `metadata: false` on the
entry (CFG-15) Hotline adds none of its keys, and the agent's own are still sent. An agent whose
`body.metadata` is not an object, or whose distinct keys, with Hotline's three unless
`metadata: false`, come to more than 16 (the field's limit), fails the load, naming the agent.
Hotline's keys win a clash with the agent's own. `metadata` is the entry's alone, as `queue` is
(BCK-31).

**BCK-4.** `continuity: previous_response_id` sends the last response's `id` as
`previous_response_id`. `continuity: conversation` sends the context's conversation id as
`conversation`, never together with `previous_response_id`. n8n creates a conversation on a first
turn and returns its id; OpenAI never does, so with `conversations_url` set the backend first makes
one with `POST <conversations_url>` and sends its id from the first turn on. Without it, nothing is
sent on a context's first turn. (n8n drops `previous_response_id` without an error, so an n8n agent
needs `conversation`.)

**BCK-5.** With `stream: true` the request sends `"stream": true` and `Accept:
text/event-stream`, and reads `response.created`, `response.queued`, `response.in_progress`,
`response.output_text.delta` (progress), `response.output_item.done`, `response.completed`,
`response.incomplete`, `response.failed` and a bare `error` event; other event types and keepalive
lines are skipped. Every event carries `sequence_number`; the backend records the last one in
`backend_state`, and resumes nothing from it. A stream that fails, times out or is cut keeps the
last `sequence_number` and the `response_id` its start events (`response.created`,
`response.queued`, `response.in_progress`) gave in `backend_state`. (n8n refuses `stream: true`
with `400 unsupported_parameter`.)

## `openai_responses`: responses

**BCK-6.** A response maps to the task as follows:

| Response | Task |
|---|---|
| `id` | `backend_state.response_id`; the cursor under `previous_response_id` |
| `conversation.id` | `backend_state.conversation_id`; the cursor under `conversation` |
| `status: queued` / `in_progress` | `submitted` / `working` |
| `status: completed` | approvals first (BCK-7); otherwise `completed`, with the text of `output[]` `message` items joined into the agent message, and other items as artifacts except `reasoning` and `mcp_list_tools` |
| `status: incomplete` | approvals first; otherwise `failed` with `incomplete_details.reason` |
| `status: failed` | `failed` with `error.message` |
| `status: cancelled` | `cancelled` |
| HTTP 4xx/5xx with `{"error": {type, code, param, message}}` | `failed` with `error.code` and `error.message` |

## `openai_responses`: approvals

**BCK-7.** Each approval item in `output[]` becomes one pending input of kind
`approval`, whose value is a boolean (DOM-7), and the task
becomes `input_required`. Two shapes are recognized:
- OpenAI `{"type": "mcp_approval_request", "id", "name", "arguments", "server_label"}`;
- n8n `{"type": "approval_request", "id", "name", "display_name", "arguments",
  "supports_session_approval", "url"}`, one per gated tool call.

A message item in the same response is kept as the agent message.

**BCK-8.** A pending input's `input_id` is the item's `id`, its `prompt` names the
tool by `display_name` or `name` with its arguments, redacted (BCK-15), its `options` are empty (an approval's value
is `true` or `false`, DOM-7), it is `required`, and its `metadata` has `tool` and, for n8n,
`session_scope`. `backend_state.approvals[input_id]` keeps
`{kind: "openai" | "n8n", path}`.

**BCK-9.** An n8n item's `url` is never called as given. Hotline takes the part after
`/approvals/` and joins it to the agent's `approvals_url`, so the agent's credential only goes to
the configured origin. The path goes before `approvals_url`'s query, which is kept, and a query of
the item's own follows it. An `approval_request` item on an agent without `approvals_url` fails the
turn with a message naming the setting.

**BCK-10.** Answering `openai` approvals is one `POST <url>` continued as the
agent's `continuity` says (BCK-4: `previous_response_id`, or `conversation` alone), with the
agent's `body` (its `tools` included), and an `input` holding one item per answer, in `answers`
order: `{"type": "mcp_approval_response", "approval_request_id": input_id, "approve": …,
"reason": …}`, `reason` only when one was given (the item's own field).

**BCK-11.** Answering `n8n` approvals is one `POST <approvals_url>/<path>` per
answer, in `answers` order, with the agent's auth and `{"approved": …}`, with `"reason"` when
rejecting with a message. Each response is a full response, mapped by BCK-6, and may carry further
approvals; each POST threads the previous result's state, and the answers stop at the first
result that is neither `completed` nor `input_required`, which is the turn's result. An `input_id` in `answers` that the task doesn't have pending raises
`UnknownInputError` before any request is made, on either kind.

**BCK-12.** While inputs that `answers` left out stay pending, the task stays
`input_required` with the answered ones removed, plus any new approvals the answers' responses
bring. A later OpenAI answer
goes against the latest `response_id`.

**BCK-13.** Approve-for-the-session (n8n's `scope: "session"`) is not offered.

## `openai_responses`: errors and cancellation

**BCK-14.** A connection error, a timeout (`timeout` per exchange) or an unparseable
body fails the turn with a sanitized `status_message`. A connect that fails reads "could not reach
the agent"; a read or write that times out reads "the agent took too long to answer", naming
only the error's type; a connection lost after the request was sent reads "lost the connection
to the agent".
A 3xx answer to a request, a poll, a conversation create or a cancel is never followed, so a
custom `auth.header` never goes to another origin; it fails a request, a poll or a conversation
create.

**BCK-15.** Every `status_message` and error text has URL userinfo and the agent's
secrets removed before it is stored: its token, and every `params` value given as `{env: …}`
(CFG-16). So does the agent's message, as its streamed progress already is, every pending
input's `prompt` and `metadata`, where a gated tool call's arguments are shown (BCK-8), and every
artifact's name, parts and metadata, where a tool item's arguments and output are. A data part's
strings are redacted one by one, its keys kept. The hub does this for every backend's result, so a
third-party backend that forgets can't leak one; `openai_responses` also does it itself for its
`status_message`. An input's `input_id` and `options` are kept: an answer names them.

**BCK-16.** A cancelled turn closes its outbound request inside a shielded cancel
scope. When the agent's `body` sets `background: true` and a response id is known, it also makes a
best-effort `POST <url>/<response_id>/cancel` (2 s; whatever it answers is ignored). OpenAI cancels
only background responses, and a second cancel is harmless. A turn that fails while a background
response it knows of is unfinished (an HTTP error, a body that is not JSON, an `error` event in a
stream, a stream that ends early, a transport error, a timeout) makes the same shielded cancel,
once. `/<response_id>/cancel` goes before `url`'s query, which is kept.

**BCK-17.** An n8n `404 conversation_not_found` fails the turn with a message telling
the caller to start a new conversation, and sets `forget_context` (BCK-19).

**BCK-18.** A non-streaming response that comes back `queued` or `in_progress` (a
`background: true` agent) is polled with `GET <url>/<response_id>` every 2 seconds until it
leaves those states, within the agent's `timeout`. `/<response_id>` goes before `url`'s query,
which is kept. A poll answered `429` is not a failure: it waits for `Retry-After` (seconds or an
HTTP date; else the poll interval), never past the turn's deadline, then polls again. A turn
cancelled while it polls posts BCK-16's cancel itself: the hub hasn't stored the `response_id` yet,
since `send` hasn't returned.

**BCK-29.** n8n's Agent webhook channel serves only `POST …/responses` and
`POST …/approvals/<conversation>/<run>/<call>`: no retrieve, cancel, list or stream. It ignores
`previous_response_id` and `background`, always answers `status: completed`, and mints a response
id nothing can fetch later. So an n8n backend entry sets `continuity: conversation`, no
`background` and no `stream`, and BCK-16's cancel and BCK-18's polling never run for it.

## `a2a`: a remote A2A agent

**BCK-24.** *(proposed)* An `a2a` backend names `card_url`, usually with placeholders, so one entry
serves every agent of one remote server (for example
`https://gateway.example.com/kagent/agents/{namespace}/{name}/.well-known/agent-card.json`), with
`auth` and `timeout` as `HttpBackendConfig` has them, and `headers`, a static map sent on every
request. Hotline reads the card when the agent is first used and again after `card_ttl` (default
`3600` seconds). `card_url` is fetched as given; one whose path is empty or `/` gets
`/.well-known/agent-card.json` appended, the rule of the A2A project's own Go client
(`a2a-go` v2.8.0, `a2aclient/agentcard`), which kagent uses. Hotline uses the first entry of
`supportedInterfaces` whose `protocolBinding` it implements, in the card's order. It implements
`JSONRPC`, and the Responses binding (A2A-20) through the `openai_responses` backend's client
(BCK-28); `GRPC` and `HTTP+JSON` are not implemented. A
card with no such entry fails the agent's first turn, naming the bindings it offered. A refetch
that fails keeps the last card and logs the failure; only an agent whose card was never read
fails its turn.

**BCK-25.** *(proposed)* Every request is A2A 1.0 as the specification writes it: the `A2A-Version`
header set to the interface's `protocolVersion`, PascalCase method names, ProtoJSON enum strings,
and a server-made `contextId` and `taskId` carried back on follow-ups. Hotline never sends
fields the spec doesn't define, except under `metadata`. It echoes the remote card's
`supportedInterfaces[].tenant` in the `tenant` of every request it sends to that interface (TNT-10),
and omits it when the card has none.

On `JSONRPC` a turn starts as `POST <the interface's url>` with `Content-Type: application/json`,
`A2A-Version`, `A2A-Extensions` listing what Hotline activates (BCK-30), the entry's `auth` and
`headers`, and the body:

```json
{"jsonrpc": "2.0", "id": "<request id>", "method": "SendMessage",
 "params": {"message": {"messageId": "<uuid>", "role": "ROLE_USER",
                        "parts": [{"text": "<the text>"}],
                        "contextId": "<the remote context, from the second turn>",
                        "taskId": "<only when answering that task>"},
            "configuration": {"returnImmediately": true}}}
```

The context's cursor (BCK-19) is the remote `contextId`: the first turn sends none and keeps the
one the answer carries. `returnImmediately` keeps a long turn from holding one request past
`timeout`; a server that ignores it answers when the turn is done, which is the same turn.

**BCK-26.** *(proposed)* The answer is a `Message` or a `Task`. A `Message` is a completed turn
whose answer is that message. A `Task`'s states map one-to-one onto Hotline's (DOM-4). One still
`SUBMITTED` or `WORKING` is followed with `SubscribeToTask` when the card's
`capabilities.streaming` is true, else with `GetTask` every `hub.poll_interval`, until it is
terminal or interrupted; its status message and artifacts become the turn's (DOM-10). An
`input-required` turn becomes a pending input (DOM-7) answered by a follow-up `SendMessage` with
the task's `taskId` and `contextId`, and BCK-30 when the remote is kagent. `cancel` calls
`CancelTask`.

**BCK-30.** *(proposed)* When the card declares the extension
`https://kagent.dev/extensions/hitl/v1` (kagent's approvals), Hotline activates it on every request
(`A2A-Extensions`) and reads an `input-required` task's status message's
`metadata["https://kagent.dev/extensions/hitl/v1"]`:
- `{"type": "tool_approval_request", "hint"?, "tools": [{"id", "call_id", "name", "args"}]}`: each
  tool is a pending input whose `input_id` is the tool's `id` and whose prompt names its `name` and
  `args`. Answers are held until every tool of the request has one (BCK-12), then sent as one
  `SendMessage` on the task: a text part `Human input supplied` (kagent's own),
  `"extensions": ["https://kagent.dev/extensions/hitl/v1"]` and
  `metadata["https://kagent.dev/extensions/hitl/v1"] = {"type": "tool_approval_response",
  "approvals": [{"id", "approved", "rejection_reason"?}]}`, `rejection_reason` being the
  caller's reason.
- `{"type": "ask_user_request", "id", "questions": [{"question", "choices", "multiple"}]}`: fails
  the turn with `<agent> asked a question; Hotline can't answer questions yet`: a pending input is
  answered only with `inputs` of the kinds it takes (MCP-35).

A `nested` request (one kagent passed up from its own subagent) is answered the same way, by the
tool ids it lists. An `input-required` task without that payload is BCK-26's generic case. kagent's
own agent tools also send `x-user-id`, `x-kagent-source`, and the call-chain ids
`x-kagent-parent-context-id` and `x-kagent-root-context-id`; an entry's `headers` can set the first
two, and sending the chain ids is left for later.

**BCK-28.** *(proposed)* An `a2a` agent whose chosen interface is the Responses binding is sent to
through the `openai_responses` backend's client, with the interface's URL as its `url` and the `a2a`
entry's `auth` and `timeout`; everything else about the turn is that backend's.
