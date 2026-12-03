# Backends

The `AgentBackend` protocol and the first adapter, `openai_responses`, in
`kubed/hotline/backends/`. It speaks the OpenAI Responses API to OpenAI itself, n8n standalone
Agents (their webhook channel), gateways and LiteLLM. Providers differ, and every difference is a
per-agent setting (CFG-8), never a check on the URL or the brand.

## Use cases

- An n8n Agent asks for approval of two tool calls in one reply; the caller approves one and
  rejects the other, and the agent goes on.
- An OpenAI agent with an MCP tool that requires approval is approved through the same tool call
  as the n8n one.
- A follow-up message continues the same backend conversation, by whichever cursor that provider
  uses.

## The protocol

**BCK-1.** *(proposed)* `AgentBackend` has three async methods: `send(task, text) -> TurnResult`
(a new turn with a user message), `answer(task, input_id, approve, reason) -> TurnResult` (one
approval answer) and `cancel(task) -> None` (best effort, BCK-16). A `TurnResult` carries the
state, the agent message, artifacts, pending inputs, status message and the updated
`backend_state` and context cursor. `BackendRegistry` maps each configured agent to its backend.

**BCK-19.** *(proposed)* The adapter touches no store. The hub starts a new task in an existing
context with `backend_state = {"cursor": <the context's backend_cursor>}`; the adapter sends that
cursor (BCK-4), and returns the next one as `TurnResult.cursor`, which the hub stores back on the
context record. A `TurnResult` with `forget_context` set tells the hub to delete the context
record.

## Requests

**BCK-2.** *(proposed)* A request is `POST <url>` with `Content-Type: application/json` and the
agent's auth: `bearer` sends `<header>: Bearer <token>`, `header` sends `<header>: <token>`.

**BCK-3.** *(proposed)* The body is the agent's `body`, then Hotline's keys over it: `input` (the
message text), the cursor (BCK-4), `model` when set, and `stream`.

**BCK-4.** *(proposed)* `continuity: previous_response_id` sends the last response's `id` as
`previous_response_id`. `continuity: conversation` sends the last `conversation.id` as
`conversation`. Neither is sent on a context's first turn. (n8n drops `previous_response_id`
without an error, so an n8n agent needs `conversation`.)

**BCK-5.** *(proposed)* With `stream: true` the request sends `"stream": true` and
`Accept: text/event-stream`, and reads `response.created`, `response.output_text.delta` (progress),
`response.output_item.done`, `response.completed`, `response.incomplete` and `response.failed`.
(n8n refuses `stream: true` with `400 unsupported_parameter`.)

## Responses

**BCK-6.** *(proposed)* A response maps to the task as follows:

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

## Approvals

**BCK-7.** *(proposed)* Each approval item in `output[]` becomes one pending input, and the task
becomes `input_required`. Two shapes are recognized:
- OpenAI `{"type": "mcp_approval_request", "id", "name", "arguments", "server_label"}`;
- n8n `{"type": "approval_request", "id", "name", "display_name", "arguments",
  "supports_session_approval", "url"}`, one per gated tool call.

A message item in the same response is kept as the agent message.

**BCK-8.** *(proposed)* A pending input's `input_id` is the item's `id`, its `prompt` names the
tool by `display_name` or `name` with its arguments, its `options` are `["approve", "reject"]`, and
its `metadata` has `tool` and, for n8n, `session_scope`. `backend_state.approvals[input_id]` keeps
`{kind: "openai" | "n8n", path}`.

**BCK-9.** *(proposed)* An n8n item's `url` is never called as given. Hotline takes the part after
`/approvals/` and joins it to the agent's `approvals_url`, so the agent's credential only goes to
the configured origin. An `approval_request` item on an agent without `approvals_url` fails the
turn with a message naming the setting.

**BCK-10.** *(proposed)* Answering an `openai` approval is `POST <url>` with
`previous_response_id`, the agent's `body` (its `tools` included), and
`input: [{"type": "mcp_approval_response", "approval_request_id": input_id, "approve": …}]`, plus
a text item for a reason.

**BCK-11.** *(proposed)* Answering an `n8n` approval is `POST <approvals_url>/<path>` with the
agent's auth and `{"approved": …}`, with `"reason"` when rejecting with a message. The reply is a
full response, mapped by BCK-6, and may carry further approvals.

**BCK-12.** *(proposed)* While other inputs stay pending, the task stays `input_required` with the
answered one removed, plus any new approvals the answer's response brings. A later OpenAI answer
goes against the latest `response_id`.

**BCK-13.** *(proposed)* Approve-for-the-session (n8n's `scope: "session"`) is not offered.

## Errors and cancellation

**BCK-14.** *(proposed)* A connection error, a timeout (`timeout` per exchange) or an unparseable
body fails the turn with a sanitized `status_message`.

**BCK-15.** *(proposed)* Every `status_message` and error text has URL userinfo and the agent's
token removed before it is stored.

**BCK-16.** *(proposed)* A cancelled turn closes its outbound request inside a shielded cancel
scope. When the agent's `body` sets `background: true` and a response id is known, it also makes a
best-effort `POST <url>/<response_id>/cancel` (2 s; `404` and `405` are ignored).

**BCK-17.** *(proposed)* An n8n `404 conversation_not_found` fails the turn with a message telling
the caller to start a new conversation, and sets `forget_context` (BCK-19).

**BCK-18.** *(proposed)* A non-streaming response that comes back `queued` or `in_progress` (a
`background: true` agent) is polled with `GET <url>/<response_id>` every 2 seconds until it
leaves those states, within the agent's `timeout`. Its `response_id` is in `backend_state` from the
first answer, so BCK-16's cancel can reach it.
