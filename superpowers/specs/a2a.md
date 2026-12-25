# A2A

Hotline as an A2A 1.0 server (spec v1.0.1, `a2a.proto`): every agent, configured or member, has its
own Agent Card and JSON-RPC endpoint, mounted on the same app as `/mcp`.

## Use cases

- An A2A client, or a gateway's A2A backend, reads an agent's card and sends it a message with the
  stock A2A SDK.
- A blocking `SendMessage` returns when the agent is done or asks for approval; a non-blocking one
  returns at once and the client polls or subscribes.
- A client that doesn't wait registers a push webhook with its message and is told when the
  agent answers.

## Enabling

**A2A-1.** With `a2a.enabled: false` every route in this file answers `404`.

**A2A-2.** The base URL is `a2a.public_url` without a trailing slash, or the request's
base URL. Behind a gateway (in the cluster, agentgateway with Hotline as an `a2a` backend) it is
the gateway's address of Hotline's prefix, so the cards a caller reads point at the gateway even
where the gateway doesn't rewrite them.

## Version

**A2A-3.** A request whose `A2A-Version` (header, else query parameter) fully matches `1.0` or
`1.0.x` is served. Any other value, or none (which A2A defines as 0.3), is JSON-RPC error `-32009`
`VersionNotSupportedError`, naming `1.0`. A body that isn't JSON, or holds a lone surrogate, is
`-32700`; a request without an `id`, or a batch, is `-32600`. Both answer HTTP `400`.

**A2A-4.** Methods are A2A 1.0's PascalCase names only; there are no 0.3 aliases.

## Agent Cards

**A2A-5.** `GET /agents/{namespace}/{name}/.well-known/agent-card.json` is the agent's card, and
`GET /agents/{name}/.well-known/agent-card.json` the `default` namespace's (MAIL-2); `404` for an
unknown or disabled agent. The card is the agent's in one tenant, named by
`Hotline-Tenant` or `?tenant=` (the default tenant when neither is given), and an agent not in that
tenant is `404`; a tenant that is not a slug is `400`. A card of any other tenant than `default`
carries it as
`supportedInterfaces[].tenant`, and a `default` card has no `tenant` (TNT-3, TNT-10). The card has
every field A2A requires: `name`, `description`, `version` (Hotline's package version),
`supportedInterfaces: [{url: "<base>/agents/<namespace>/<name>/a2a", protocolBinding: "JSONRPC",
protocolVersion: "1.0"}]`, `capabilities` (`streaming: true`, and `pushNotifications: false` until
A2A-17), `defaultInputModes` and `defaultOutputModes` (`["text/plain", "application/json"]`) and
`skills` (DOM-2). The interface URL is always the namespaced one, a `default` agent's too. The card
is also served as `a2a://agents/{namespace}/{name}` (MCP-19).

**A2A-6.** `GET /.well-known/agent-card.json` is the default agent's card
(`a2a.default_agent`, or the sole agent), and `404` when there is none. Hotline serves no card that
aggregates agents.

## Endpoints

**A2A-7.** `POST /agents/{namespace}/{name}/a2a` serves JSON-RPC 2.0 for that agent, and
`POST /agents/{name}/a2a` for `default/{name}`. `POST /a2a` serves the default agent under A2A-6's
rule. The request's `params.tenant` routes it to that tenant (A2A-8); `params.metadata`
routes nothing. An unknown agent is `404`, and so is a send its agent's accepts refuse
(TNT-13); a disabled agent's endpoint still reads its tasks.

**A2A-8.** The caller is `Hotline-Agent`, then `?agent=`, then `a2a` (`default/a2a`), read as MCP-1
reads it, under MCP-2's caveat. All unnamed A2A clients are the one caller `a2a`; a client that
wants its own tasks and mail pair sets `Hotline-Agent`. The tenant is `params.tenant`, which an A2A
client copies from its card (TNT-10); an absent one is the `default` tenant. If the same request
also gives `Hotline-Tenant` or `?tenant=` and the two differ, it is invalid params (`-32602`,
TNT-11). No other Hotline header is read on A2A: a request is routed by its URL and its tenant. The
agent is looked up in the tenant the request names (`params.tenant`, else `Hotline-Tenant`, else
`?tenant=`, else `default`), so the `404` of an unknown agent is that tenant's; a bad or conflicting
tenant is `-32602`, answered after the checks of the version and of the method.

## Methods

**A2A-9.** `SendMessage` reads `message.contextId`, `message.taskId`, the text
parts, and an optional data part `{"inputs": {"<inputId>": <value>}}`, under MCP-9's and MCP-35's
rules (an unknown context is `-32602`). On a task in `TASK_STATE_INPUT_REQUIRED` the message is the
answer: the `inputs` data part answers those inputs, and a reply with text parts and no `inputs`
accepts every pending input, as on MCP; the text parts are the reason or the free-text answer. An
empty `contextId` or `taskId` is unset. The hub mints the stored message's id, so
`message.messageId` is ignored. It is blocking unless `configuration.returnImmediately` is `true`:
it waits until the task is terminal or `TASK_STATE_INPUT_REQUIRED`, but at most `hub.max_wait`,
then returns the task as it stands; the client goes on with `GetTask` or `SubscribeToTask`.
`returnImmediately` returns the task as queued, which may already be settled.
`configuration.historyLength` is honoured. The result is `{task}`. An `input_required` task's
`status.message` carries one data part per pending input (`inputId`, `kind`, `prompt`,
`options`, `required`, `valueSchema`), its `prompt` redacted as stored (BCK-15). Refusals name A2A's fields and methods (`message.taskId`,
`message.contextId`, `an inputs data part`, `SendMessage`, `GET /agents`, `pageToken`), never
MCP's; a message to a terminal task is `-32004` `UnsupportedOperationError`, to a submitted or
working one `-32602`.

**A2A-10.** `SendStreamingMessage` answers with SSE `StreamResponse` frames: `task`
first, then `statusUpdate` and `artifactUpdate`, closing after a terminal or interrupted state.
Frames come from the store and bus, whether or not the backend streams. When the agent wrote a
completed task's last message, the task's `status.message` is that message, as A2A
SDK servers send it, so the final `statusUpdate` carries it. An error after the first frame is
the stream's last event. `configuration.historyLength` applies to the first `task` frame; the
updates carry no history. A stream whose wake-ups stop (the bus closed as the server stops) ends
with an error event naming the task to poll with `GetTask`. Open streams end when
`server.graceful_timeout` runs out, so set it short.

**A2A-11.** `SubscribeToTask` answers with the same frames for an existing task, the
first being its current `task`. On a terminal task it is `-32004`; a task `GetTask` can't find is
`-32001` (A2A-12).

**A2A-12.** `GetTask` returns the caller's task, honouring `historyLength`. A missing
task, another caller's, or another agent's on this agent's endpoint, is `-32001`
`TaskNotFoundError`, as is a task id no store key can hold (empty, whitespace, a control
character). A completed task's `status.message` is its last message when the agent wrote it
(A2A-10).

**A2A-13.** `ListTasks` returns the caller's tasks for this agent from its index
(STA-1), newest first, filtered by `contextId` and `status`, paged by `pageSize` (1 to 100, 50 by
default) and `pageToken`, and by `statusTimestampAfter` (tasks whose `status.timestamp` (the task's last write) is at or
after it; a time with no zone is `-32602`), before paging, so `totalSize` agrees. Artifacts come
only with `includeArtifacts`.

**A2A-14.** `CancelTask` cancels (STA-13) and returns the task in
`TASK_STATE_CANCELED`. A task `GetTask` can't find, another agent's on this agent's endpoint
included, is `-32001`; already terminal is `-32002` `TaskNotCancelableError`.

**A2A-15.** `GetExtendedAgentCard` is `-32004` `UnsupportedOperationError`. The
push-notification config methods are `-32003` `PushNotificationNotSupportedError`; A2A-17 would
serve them.

**A2A-16.** Conformance is tested with the A2A project's own SDK client as a test
dependency.

## Push notifications and members

**A2A-17.** *(proposed)* A push config, given as `configuration.taskPushNotificationConfig` in a
send or through `CreateTaskPushNotificationConfig`, and read back with the Get, List and Delete
methods, is kept on the task record. Its `url`'s host must be one of `a2a.push_hosts`, else
`-32602`; with the list empty every config is refused. On each state change and artifact Hotline
POSTs the `StreamResponse` to it, authenticated as the config's `authentication` says and carrying
its `token` as A2A requires; a failure is logged and not retried.

**A2A-18.** A blocking `SendMessage` waits at most `hub.max_wait`, then returns the task as it
stands; the client goes on with `SubscribeToTask` or `GetTask`. *(proposed)* To an inbox that is
not live it returns as soon as the mail is stored (MAIL-23), with the task in
`TASK_STATE_SUBMITTED`, instead of waiting for an agent that may not start for hours.

*(proposed)* An inbox's card (MAIL-25) serves the A2A routes as any agent's does, and a send to it
from A2A is mail (MAIL-23).

**A2A-19.** *(to go)* A member's card declares the extension
`{uri: "https://github.com/kubed-io/hotline/wiki/Mail", required: false, params: {…}}` under
`capabilities.extensions`, its `params` being
`{"labels": {…}, "presence": "online" | "offline", "waiting": <mail in the box>,
"wake": {"state", "since", "attempt", "by"?, "ref"?, "note"?}}` (`wake` only while the box has a
wake state, MAIL-8). Built: `labels`, `presence` and `waiting`, which is the mail in the box now (the wake state's own `waiting`, MAIL-8, counts the mail since the wake went out, and an ack does not lower it). `wake` is *(proposed)*: an offline member's card is `404` (A2A-5) and a present member has no wake, so a card has nowhere to carry it, and `GET /agents` and the member's `a2a://agents` row show it (HTTP-2, MCP-7). `presence` is never `busy`: a busy member's card is served, with `presence: "online"`. The
extension is on the card only. The
card's description is `A live <harness> session.`; it has one skill, `mail`, `multi_turn` is true
and `streaming` is false. An offline member's card is `404` (A2A-5). A2A 1.0's `AgentCard` has no
`metadata` field (`a2a.proto`, fields 1 to 14),
so an extension's `params` is the card's one place for data of Hotline's own; agentgateway
rewrites cards as raw JSON, so it passes `params` through. A client that ignores the extension
loses nothing it needs.

## The Responses binding

**A2A-20.** *(proposed)* Hotline defines a custom protocol binding that carries A2A over the OpenAI
Responses API, identified by the URI `https://github.com/kubed-io/hotline/wiki/Responses-binding`.
That wiki page documents it completely, as A2A's custom binding rules require.

**A2A-21.** *(proposed)* Every agent also serves the binding under
`/agents/{namespace}/{name}/responses` (and `/agents/{name}/responses` for `default`), and its card
lists that interface in `supportedInterfaces` after the JSON-RPC one.

**A2A-22.** *(proposed)* The binding implements every core A2A operation with the semantics of the
JSON-RPC method it mirrors, as [Responses binding](responses-binding.md) specifies (RSB-1 to
RSB-11): routes, request fields, the response object, states, output items, streaming events,
listing, cancel and errors.

**A2A-23.** *(proposed)* On this binding an `input_required` turn is `status: completed` with
`mcp_approval_request` items, and is answered by `mcp_approval_response` items in a follow-up
(RSB-7).

## Sources

A2A 1.0 (v1.0.1). The proto is normative; the JSON Schema is generated from it.

- Specification: https://a2a-protocol.org/v1.0.0/specification/
- AgentCard (4.4.1, then 4.4.2 to 4.4.7):
  https://a2a-protocol.org/latest/specification/#441-agentcard
- Sample card: https://a2a-protocol.org/latest/specification/#85-sample-agent-card
- Proto: https://github.com/a2aproject/A2A/blob/main/specification/a2a.proto
- JSON Schema (`$defs.AgentCard`): https://a2a-protocol.org/latest/spec/a2a.json
- JSON field naming (camelCase):
  https://a2a-protocol.org/latest/specification/#55-json-field-naming-convention
- Tenant echo rule: https://a2a-protocol.org/latest/specification/#832-client-protocol-selection
- Multi-tenancy: https://a2a-protocol.org/latest/topics/multi-tenancy/
- Update delivery (polling, streaming, push):
  https://a2a-protocol.org/latest/specification/#35-task-update-delivery-mechanisms
- SubscribeToTask: https://a2a-protocol.org/latest/specification/#316-subscribe-to-task
- Streaming and async: https://a2a-protocol.org/latest/topics/streaming-and-async/
- Extensions: https://a2a-protocol.org/latest/specification/#46-extensions
