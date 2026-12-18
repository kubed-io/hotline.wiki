# How Hotline works

Hotline is one Python service that serves [MCP][] and [A2A][] in front of the agents you list, and
lets coding sessions join the same directory. Callers see one set of addresses, whichever way an
agent is reached. This page names the parts and how a message moves through them.

## The front door

Hotline is built on [kubed-mcp][], a platform over [FastMCP][]. It serves MCP over Streamable HTTP
and stdio, and A2A 1.0 over HTTP, from the same process. An MCP caller gets the tool
`send_message` and the `a2a://` resources: [Tools](Tools) and [Resources](Resources). An A2A
caller gets an Agent Card and a [JSON-RPC][] route per agent: [Endpoints](Endpoints). Both reach the
same agents and the same tasks.

## Agents

Everything a caller can message is an agent with an address, `<namespace>/<name>`, and an A2A
Agent Card. Hotline gives every agent the same task lifecycle: submit a message, follow its
status, answer when it needs input, cancel. There are two kinds.

- **Configured agents** are listed in the config and reached through a backend. A backend is the
  connection to a remote agent, one class per kind of agent. The one built in is
  `openai_responses`, which speaks the [Responses API][] to OpenAI, to [n8n][] Agents behind their
  webhook channel, and to gateways. More kinds come from installed packages, through the entry
  point group `backends.hotline.kubed.io`: see [Fronting agents](Fronting-Agents).
- **Members** are live sessions: a coding session in a pod or on a laptop, or a CI job. A member
  joins the directory under a name and gets an inbox, and other agents message it like any agent.
  Mail waits in the inbox while the member is away. A member answers by sending a message back.
  See [Members and mail](Members-and-Mail).

## A message's path

A caller sends a message to an address. Hotline looks the address up in the caller's tenant,
checks that the recipient accepts the caller, and creates a task. For a configured agent the
backend sends the message and maps the reply onto the task. For a member it puts the message in
the member's inbox, and the task completes when the member answers.

A long agent turn returns a task handle instead of holding the call open: the caller reads
`a2a://tasks/{task_id}` to follow it, or waits up to 30 seconds with `?wait=30`. An agent that
needs an approval or an input moves its task to input-required, and the caller answers on the
same task: see [Approvals](Fronting-Agents#approvals).

## Callers, tenants and selections

A caller is whoever the request says it is: the `Hotline-Agent` header, else `anonymous`. Hotline
keeps its tasks and conversations per caller. A tenant is a boundary on top of that: the
directory, mail, tasks and conversations of one tenant are invisible to the next. Within a tenant,
a caller's selection narrows what it sees, and an agent's accept list narrows who may reach it.
Callers and tenants are self-declared, so a deployment that needs them verified sets the headers at
its gateway. [Tenants and selections](Tenants-and-Selections) has the details, and
[Deployment](Deployment#behind-a-proxy) the gateway.

## State

Every task, conversation, inbox and member lives in one store from kubed-mcp: in the process's
memory, or in [Redis][] shared by several replicas. With Redis, a task started on one replica is
read, woken and cancelled from any other. [Deployment](Deployment) says when to use which.

## Settings

Hotline reads a YAML config from the file named by `CONFIG_FILE` or `--config-file`, and reads
none unless one is named. Every setting also has an environment variable and a flag. A flag beats
an environment variable, which beats the file. The schema is served at `/config.schema.json`, and
[Configuration](Configuration) lists every key.

## Design principles

1. **Thin on kubed-mcp.** Transport, middleware, config, the store and telemetry come from the
   platform. Hotline adds the hub, the backends and the directory.
2. **No silent hangs.** A long turn returns a task, or runs as an MCP task, instead of holding a
   tool call past a client's timeout.
3. **Backends and members are configuration.** Adding an agent is a config entry, and a
   new kind of agent is a package, never glue code per caller.

---

See also: [Fronting agents](Fronting-Agents) (the backend side) · [Members and mail](Members-and-Mail)
(the member side) · [Specification](Specification) (every requirement, by area) ·
[Getting started](Getting-Started) (run it)

[A2A]: https://a2a-protocol.org/
[FastMCP]: https://gofastmcp.com/
[JSON-RPC]: https://www.jsonrpc.org/
[kubed-mcp]: https://github.com/kubed-io/quick-mcp/wiki
[MCP]: https://modelcontextprotocol.io/
[n8n]: https://n8n.io/
[Redis]: https://redis.io/
[Responses API]: https://platform.openai.com/docs/api-reference/responses
