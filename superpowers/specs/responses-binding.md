# Responses binding

Hotline's custom A2A 1.0 protocol binding over the OpenAI Responses API, identified by the URI
`https://github.com/kubed-io/hotline/wiki/Responses-binding` (this page). A2A lets an implementer
define a binding of its own if it implements every core operation with the same data model and
semantics, and documents itself completely (A2A 1.0, sections 5.8 and 12). This page is that
documentation. It lets anything that speaks Responses, such as the OpenAI SDKs, an LLM gateway's
Responses provider, or n8n's OpenAI nodes, reach any Hotline agent as if it were a model.

Where OpenAI's API and A2A differ, A2A's semantics win and the difference is stated here. OpenAI's
API reference is the source for every Responses name (`openai/openai-openapi`).

## Use cases

- A client built on the OpenAI SDK sets its base URL to `<base>/agents/selenium-flow/code-245`,
  creates a response, and gets the runner turn's answer, with approvals arriving as approval
  request items.
- A gateway fronts Hotline as a Responses provider, so a model route and an agent route look the
  same to its clients.
- A client streams a long turn, loses the connection, and resumes from the last event it saw.

## Routes

**RSB-1.** *(proposed)* Under each agent's base `<base>/agents/{namespace}/{name}` (and
`<base>/agents/{name}` for `default`, MAIL-2), with the A2A operation each one is:

| Route | A2A operation |
|---|---|
| `POST /responses` | `SendMessage`; with `stream: true`, `SendStreamingMessage` |
| `GET /responses/{id}` | `GetTask`; with `stream=true`, `SubscribeToTask` |
| `POST /responses/{id}/cancel` | `CancelTask` |
| `GET /responses/{id}/input_items` | the task's user messages (part of `GetTask`'s history) |
| `GET /responses` | `ListTasks`; Hotline's addition, since OpenAI has no list endpoint (RSB-9) |

The tenant is `Hotline-Tenant` or `?tenant=`, as on the other HTTP doors (TNT-1).

`DELETE /responses/{id}` answers `405`: tasks expire by TTL (STA-1). A response id is a task id,
and a conversation id is a context id.

**RSB-2.** *(proposed)* A request needs no `A2A-Version` header on this binding: the binding's URI
names A2A 1.0. A request that sends one other than `1.0` or `1.0.x` gets A2A-3's error, in RSB-11's
shape. Caller identity, auth and routing are those of the JSON-RPC routes (A2A-8, MCP-2).

## Requests

**RSB-3.** *(proposed)* `POST /responses` reads:

| Field | Reads as |
|---|---|
| `input` | A string, one text part; or a list of items, where each `message` item with `role: "user"` contributes its `input_text` parts as text parts, and each `mcp_approval_response` item is an approval answer (RSB-7) |
| `conversation` | A string or `{id}`: the context id; one Hotline didn't make fails `400` (A2A contexts are server-made) |
| `previous_response_id` | The task to continue: its context is used, and a follow-up to it is A2A's `taskId` on the message |
| `background` | `true` is `returnImmediately` (A2A-9) |
| `stream` | `true` streams (RSB-8) |
| `metadata` | Carried as the message's `metadata` |

`conversation` together with `previous_response_id` fails `400`, as OpenAI's does. `model`, `tools`,
`instructions` and every other field are ignored: the agent is fixed by the route, and unknown
fields are ignored as A2A asks. An input with no text and no approval answer fails `400`.

## Responses

**RSB-4.** *(proposed)* A task is returned as a response object:
`{id, object: "response", created_at, status, model, output, conversation: {id}, error,
incomplete_details, metadata}`. `model` is the agent's address, `created_at` the task's creation in
Unix seconds, and `metadata` the task's, with `a2a_state` set to the A2A state's wire name (DOM-4).

**RSB-5.** *(proposed)* A2A states map onto `status` as follows:

| A2A state | `status` | Also |
|---|---|---|
| `SUBMITTED` | `queued` | |
| `WORKING` | `in_progress` | |
| `COMPLETED` | `completed` | |
| `INPUT_REQUIRED` | `completed` | approval request items in `output` (RSB-7), or for a question the agent's message as the last item |
| `AUTH_REQUIRED` | `incomplete` | `incomplete_details: {reason: "auth_required"}` |
| `FAILED` | `failed` | `error: {code: "failed", message}` |
| `REJECTED` | `failed` | `error: {code: "rejected", message}` |
| `CANCELED` | `cancelled` | |

A client tells `INPUT_REQUIRED` from `COMPLETED` by the approval items, or by `metadata.a2a_state`,
because Responses has no state for a pause.

**RSB-6.** *(proposed)* `output` holds, in order:
- the agent's message: one `message` item, `role: "assistant"`, an `output_text` per text part and
  a data part's JSON as `output_text`;
- each artifact: one `message` item whose `id` is the artifact's id, built the same way;
- each pending input: an approval request item (RSB-7).

## Approvals

**RSB-7.** *(proposed)* A pending approval (DOM-7) is the item
`{"type": "mcp_approval_request", "id": <input_id>, "server_label": <the agent's address>,
"name": <the tool's name>, "arguments": <its arguments as a JSON string>}`. The client answers in a
follow-up `POST /responses` with the same `conversation` or with `previous_response_id`, carrying
`{"type": "mcp_approval_response", "approval_request_id": <input_id>, "approve": true | false,
"reason"?: str}` per answer. That is MCP-35's `inputs` entry for that input (`approve` is its boolean), and several answers in one
request are applied in order.

## Streaming

**RSB-8.** *(proposed)* A stream is SSE. Each event has `event: <type>` and a JSON body carrying the
same `type` and a `sequence_number` counting from `0`:

| Event | When |
|---|---|
| `response.created` | first, with the response as it stands |
| `response.queued`, `response.in_progress` | on those state changes |
| `response.output_item.added` | an output item starts |
| `response.output_text.delta` | the agent's text so far grows (from the backend's progress, or the whole text at once) |
| `response.output_item.done` | an output item is complete, approval request items included |
| `response.completed`, `response.incomplete`, `response.failed` | last, with the final response; the stream closes |

A cancelled task ends with `response.completed` carrying `status: "cancelled"`, since Responses has
no cancelled event. `GET /responses/{id}?stream=true&starting_after=<n>` replays from the task's
record and then follows it live, skipping events up to `n`. Unlike OpenAI, any response can be
streamed this way, not only one created with `background` and `stream`. A terminal task's stream is
its final event and nothing more.

## Listing, cancelling, errors

**RSB-9.** *(proposed)* `GET /responses` returns the caller's tasks for the agent:
`{object: "list", data: [response…], first_id, last_id, has_more}`, newest first, filtered by the
query's `conversation` and `status`, paged by `limit` (1 to 100, default 20) and `after` (a response
id). It is A2A-13's `ListTasks`.

**RSB-10.** *(proposed)* `POST /responses/{id}/cancel` cancels as A2A-14 does and returns the
response. Cancelling a cancelled task returns it unchanged; cancelling a `completed` or `failed`
task is `409`.

**RSB-11.** *(proposed)* Errors use OpenAI's envelope `{error: {message, type, param, code}}`:

| A2A error | HTTP | `code` |
|---|---|---|
| `TaskNotFoundError` | `404` | `not_found` |
| `TaskNotCancelableError` | `409` | `not_cancelable` |
| invalid params, an unknown context | `400` | `invalid_request` |
| `UnsupportedOperationError` | `405` | `unsupported` |
| `VersionNotSupportedError` | `400` | `version_not_supported` |
| any other | `500` | `internal_error` |
