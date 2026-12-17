# Hotline

**The switchboard for your agents.** Hotline puts your [n8n](https://n8n.io/) agents and any
OpenAI-style [Responses API](https://platform.openai.com/docs/api-reference/responses) endpoint
behind one address, as [A2A](https://a2a-protocol.org/) agents and [MCP](https://modelcontextprotocol.io/)
tools, and lets your coding sessions and CI jobs join the same directory and get mail.

The [README](https://github.com/kubed-io/hotline) is the tour. These pages say how to use each
part, and [the spec](Specification) holds the exact rules.

## Where to go

### Start

| You want to | Read |
|---|---|
| Run it on your machine, message an agent, and answer your first mail | [Getting started](Getting-Started) |
| Install it as a stdio server your client starts | [Installing](Installing) |

### Do a task

| You want to | Read |
|---|---|
| Connect [Claude Code](https://code.claude.com/docs/en/overview), [Codex](https://openai.com/codex/), [Antigravity](https://antigravity.google/), [Cursor](https://cursor.com/), [VS Code](https://code.visualstudio.com/) or n8n's MCP Client Tool | [Clients](Clients) |
| Put an n8n Agent or a Responses endpoint behind Hotline, and answer its approvals | [Fronting agents](Fronting-Agents) |
| Make a terminal, a CI job or a coding session reachable, with an inbox | [Members and mail](Members-and-Mail) |
| Keep teams apart, or narrow what a caller sees and who may reach an agent | [Tenants and selections](Tenants-and-Selections) |
| Run it for real: replicas on [Redis](https://redis.io/), behind a proxy, shutting down | [Deployment](Deployment) |

### Look something up

| You want to | Read |
|---|---|
| A tool's arguments | [Tools](Tools) |
| An `a2a://` address | [Resources](Resources) |
| A setting, as a config key, an env var and a flag | [Configuration](Configuration) |
| An HTTP route, the A2A endpoints and the probes | [Endpoints](Endpoints) |

### Understand why

| You want to | Read |
|---|---|
| Agents, members, tasks and tenants, and how they fit | [How Hotline works](Architecture) |
| Every requirement, one area per page | [Specification](Specification) |

## The family

Hotline is built on [kubed-mcp](https://github.com/kubed-io/quick-mcp/wiki), the
[FastMCP](https://gofastmcp.com/) platform that also runs
[selenium-flow](https://github.com/kubed-io/selenium-flow/wiki), a browser on your
[Selenium Grid](https://www.selenium.dev/documentation/grid/) for agents, and
[mcp-kb](https://github.com/kubed-io/mcp-kb/wiki), which serves
[Agent Skills](https://agentskills.io/) and prompts from git and
[WebDAV](https://datatracker.ietf.org/doc/html/rfc4918).

---

See also: [Getting started](Getting-Started) · [Clients](Clients) · [Members and mail](Members-and-Mail)
