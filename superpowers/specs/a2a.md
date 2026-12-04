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

**A2A-1.** *(proposed)* With `a2a.enabled: false` every route in this file answers `404`.

**A2A-2.** *(proposed)* The base URL is `a2a.public_url` without a trailing slash, or the request's
base URL. Behind a gateway (in the cluster, agentgateway with Hotline as an `a2a` backend) it is
the gateway's address of Hotline's prefix, so the cards a caller reads point at the gateway even
where the gateway doesn't rewrite them.

## Version

**A2A-3.** *(proposed)* A request with `A2A-Version` (header or query parameter) `1.0` or `1.0.x`
is served. Any other value, or none (which A2A defines as 0.3), is JSON-RPC error `-32009`
`VersionNotSupportedError`, naming `1.0`.

**A2A-4.** *(proposed)* Methods are A2A 1.0's PascalCase names only; there are no 0.3 aliases.

## Agent Cards

**A2A-5.** *(proposed)* `GET /agents/{namespace}/{name}/.well-known/agent-card.json` is the agent's
card, and `GET /agents/{name}/.well-known/agent-card.json` the `default` namespace's (MAIL-2);
`404` for an unknown or disabled agent. The card has every field A2A requires: `name`,
`description`, `version` (Hotline's package version),
`supportedInterfaces: [{url: "<base>/agents/<namespace>/<name>/a2a", protocolBinding: "JSONRPC",
protocolVersion: "1.0"}]`, `capabilities` (`streaming: true`, `pushNotifications: true`),
`defaultInputModes` and `defaultOutputModes` (`["text/plain", "application/json"]`) and `skills`
(DOM-2).

**A2A-6.** *(proposed)* `GET /.well-known/agent-card.json` is the default agent's card
(`a2a.default_agent`, or the sole agent), and `404` when there is none. Hotline serves no card that
aggregates agents.

## Endpoints

**A2A-7.** *(proposed)* `POST /agents/{namespace}/{name}/a2a` serves JSON-RPC 2.0 for that agent,
and `POST /agents/{name}/a2a` for `default/{name}`. `POST /a2a`
serves the default agent under A2A-6's rule. Nothing is routed by `params.metadata` or `tenant`.

**A2A-8.** *(proposed)* The caller is `Hotline-Agent`, then `?agent=`, then `a2a`, under MCP-2's
caveat.

## Methods

**A2A-9.** *(proposed)* `SendMessage` reads `message.contextId`, `message.taskId`, the text parts,
and an optional data part `{decision, inputId?, message?}`, under MCP-9's rules (an unknown context
is `-32602`). It is blocking unless `configuration.returnImmediately` is `true`: it waits, with no
Hotline cap except for a member (A2A-18), until the task is terminal or
`TASK_STATE_INPUT_REQUIRED`. `returnImmediately` returns at once with `TASK_STATE_SUBMITTED` or
`TASK_STATE_WORKING`. `configuration.historyLength` is honoured. The result is `{task}`.

**A2A-10.** *(proposed)* `SendStreamingMessage` answers with SSE `StreamResponse` frames: `task`
first, then `statusUpdate` and `artifactUpdate`, closing after a terminal or interrupted state.
Frames come from the store and bus, whether or not the backend streams.

**A2A-11.** *(proposed)* `SubscribeToTask` answers with the same frames for an existing task, the
first being its current `task`. On a terminal task it is `-32004`.

**A2A-12.** *(proposed)* `GetTask` returns the caller's task, honouring `historyLength`. A missing
task, or another caller's, is `-32001` `TaskNotFoundError`.

**A2A-13.** *(proposed)* `ListTasks` returns the caller's tasks for this agent from its index
(STA-1), filtered by `contextId` and `status`, paged by `pageSize` and `pageToken`.

**A2A-14.** *(proposed)* `CancelTask` cancels (STA-13) and returns the task in
`TASK_STATE_CANCELED`. Missing is `-32001`; already terminal is `-32002`
`TaskNotCancelableError`.

**A2A-15.** *(proposed)* `GetExtendedAgentCard` is `-32004` `UnsupportedOperationError`. The
push-notification config methods are served (A2A-17).

**A2A-16.** *(proposed)* Conformance is tested with the A2A project's own SDK client as a test
dependency.

## Push notifications and members

**A2A-17.** *(proposed)* A push config, given as `configuration.taskPushNotificationConfig` in a
send or through `CreateTaskPushNotificationConfig`, and read back with the Get, List and Delete
methods, is kept on the task record. Its `url`'s host must be one of `a2a.push_hosts`, else
`-32602`; with the list empty every config is refused. On each state change and artifact Hotline
POSTs the `StreamResponse` to it, authenticated as the config's `authentication` says and carrying
its `token` as A2A requires; a failure is logged and not retried.

**A2A-18.** *(proposed)* A blocking `SendMessage` to a member with no live presence returns as soon
as the mail is stored (MAIL-3), with the task in `TASK_STATE_SUBMITTED`, instead of waiting for a
member that may not start for hours. To a present member it waits at most `hub.max_wait`, then
returns the task as it stands; the client goes on with `SubscribeToTask` or `GetTask`.

**A2A-19.** *(proposed)* A member's card declares the extension
`{uri: "https://github.com/kubed-io/hotline/wiki/Mail", required: false, params: {…}}` under
`capabilities.extensions`, its `params` being
`{"labels": {…}, "presence": "online" | "offline", "waiting": <mail in the box>,
"wake": {"state", "since", "attempt", "by"?, "ref"?, "note"?}}` (`wake` only while the box has a
wake state, MAIL-8). A2A 1.0's `AgentCard` has no `metadata` field (`a2a.proto`, fields 1 to 14),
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
