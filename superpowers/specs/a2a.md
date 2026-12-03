# A2A

Hotline as an A2A 1.0 server (spec v1.0.1, `a2a.proto`): each configured agent has its own Agent
Card and JSON-RPC endpoint, mounted on the same app as `/mcp`.

## Use cases

- An A2A client, or a gateway's A2A backend, reads an agent's card and sends it a message with the
  stock A2A SDK.
- A blocking `SendMessage` returns when the agent is done or asks for approval; a non-blocking one
  returns at once and the client polls or subscribes.

## Enabling

**A2A-1.** *(proposed)* With `a2a.enabled: false` every route in this file answers `404`.

**A2A-2.** *(proposed)* The base URL is `a2a.public_url` without a trailing slash, or the request's
base URL.

## Version

**A2A-3.** *(proposed)* A request with `A2A-Version` (header or query parameter) `1.0` or `1.0.x`
is served. Any other value, or none (which A2A defines as 0.3), is JSON-RPC error `-32009`
`VersionNotSupportedError`, naming `1.0`.

**A2A-4.** *(proposed)* Methods are A2A 1.0's PascalCase names only; there are no 0.3 aliases.

## Agent Cards

**A2A-5.** *(proposed)* `GET /agents/{name}/.well-known/agent-card.json` is the agent's card;
`404` for an unknown or disabled agent. The card has every field A2A requires: `name`,
`description`, `version` (Hotline's package version),
`supportedInterfaces: [{url: "<base>/agents/<name>/a2a", protocolBinding: "JSONRPC",
protocolVersion: "1.0"}]`, `capabilities` (`streaming: true`, `pushNotifications: false`),
`defaultInputModes` and `defaultOutputModes` (`["text/plain", "application/json"]`) and `skills`
(DOM-2).

**A2A-6.** *(proposed)* `GET /.well-known/agent-card.json` is the default agent's card
(`a2a.default_agent`, or the sole agent), and `404` when there is none. Hotline serves no card that
aggregates agents.

## Endpoints

**A2A-7.** *(proposed)* `POST /agents/{name}/a2a` serves JSON-RPC 2.0 for that agent. `POST /a2a`
serves the default agent under A2A-6's rule. Nothing is routed by `params.metadata` or `tenant`.

**A2A-8.** *(proposed)* The caller is `Hotline-Agent`, then `?agent=`, then `a2a`, under MCP-2's
caveat.

## Methods

**A2A-9.** *(proposed)* `SendMessage` reads `message.contextId`, `message.taskId`, the text parts,
and an optional data part `{decision, inputId?, message?}`, under MCP-9's rules (an unknown context
is `-32602`). It is blocking unless `configuration.returnImmediately` is `true`: it waits, with no
Hotline cap, until the task is terminal or `TASK_STATE_INPUT_REQUIRED`. `returnImmediately` returns
at once with `TASK_STATE_SUBMITTED` or `TASK_STATE_WORKING`. `configuration.historyLength` is
honoured. The result is `{task}`.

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

**A2A-15.** *(proposed)* The push-notification config methods and `GetExtendedAgentCard` are
`-32004` `UnsupportedOperationError`.

**A2A-16.** *(proposed)* Conformance is tested with the A2A project's own SDK client as a test
dependency.
