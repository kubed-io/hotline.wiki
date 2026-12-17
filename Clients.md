# Clients

Any [MCP](https://modelcontextprotocol.io/) client reaches Hotline at its `/mcp` address, here
`https://hotline.example.com/mcp`, and any [A2A](https://a2a-protocol.org/) client at an agent's
card. This page has the setup for each MCP client we know of. Replace `hotline.example.com` with
your Hotline's address. A server your client starts on its own machine, over stdio, is in
[Installing](Installing).

| Client | Works with Hotline | Section |
|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/overview) | Tools, resources and MCP tasks over HTTP, headers from `.mcp.json` | [Claude Code](#claude-code) |
| [Codex](https://openai.com/codex/) | Its config parses with both headers; calls not tested | [Codex](#codex) |
| [Antigravity](https://antigravity.google/) (`agy`) | Its config parses; calls not tested | [Antigravity](#antigravity) |
| [Cursor](https://cursor.com/) | Not tested | [Cursor](#cursor) |
| [VS Code](https://code.visualstudio.com/) and [Copilot](https://github.com/features/copilot) | Not tested | [VS Code and Copilot](#vs-code-and-copilot) |
| [n8n](https://n8n.io/)'s MCP Client Tool | Not tested | [n8n](#n8n) |

## What every client gets

- The tool `send_message` (see [Tools](Tools)). Its result ends with links to what to read next.
- The resources `a2a://agents/_index.md` (the directory), `a2a://agents/{namespace}/{name}`,
  `a2a://tasks/{task_id}?wait=30` and, for a member, `a2a://inbox` (see [Resources](Resources)).
- These headers, each also a query parameter for a client that can't send headers:

| Header | Query | What it does |
|---|---|---|
| `Hotline-Agent` | `agent` | Names the caller, as `name` or `namespace/name`. Without it the caller is `anonymous`, shared with every other anonymous caller |
| `Hotline-Tools` | `tools` | `directory` (the default) lists `send_message`; `agents` gives one tool per selected agent; `off` lists none |
| `Hotline-Agents` | `agents` | Picks the agents the caller sees, by name, glob or label, as in `*/cluster-*;label:team=docs` ([Tenants and selections](Tenants-and-Selections)) |
| `Hotline-Tenant` | `tenant` | The tenant the connection works in ([Tenants and selections](Tenants-and-Selections)) |

`Hotline-Agent` is self-declared: Hotline believes it. A deployment that must keep callers apart
has its gateway set it ([Deployment](Deployment#behind-a-proxy)).

`list_resources`, `read_resource`, the `Hotline-Resources` switch and the gateway's prefixed tool
names come from [kubed-mcp](https://github.com/kubed-io/quick-mcp/wiki): see its
[delivery](https://github.com/kubed-io/quick-mcp/wiki/delivery) and
[gateway](https://github.com/kubed-io/quick-mcp/wiki/gateway) pages.

## Claude Code

In the project's `.mcp.json`:

```json
{
  "mcpServers": {
    "hotline": {
      "type": "http",
      "url": "https://hotline.example.com/mcp",
      "headers": {
        "Hotline-Agent": "claude-reviewer",
        "Hotline-Tools": "directory"
      }
    }
  }
}
```

Header values expand `${VAR}` from the environment. `claude mcp add --transport http` does the
same from the command line, with a `-H` for each header.

Claude Code identifies itself as `claude-code`, sends the headers on every request and speaks MCP
tasks, so a long `send_message` turn arrives as a task. It reads resources, so it needs no resource
tools. To make a session a member with its own inbox, see [Members and mail](Members-and-Mail).

## Codex

In `~/.codex/config.toml` or the project's `.codex/config.toml`:

```toml
[mcp_servers.hotline]
url = "https://hotline.example.com/mcp"
http_headers = { "Hotline-Agent" = "codex-worker", "Hotline-Tools" = "directory" }
```

Codex identifies itself as `codex-mcp-client` and initialises at MCP 2025-06-18 only. Resources,
MCP tasks and headers against Hotline are not tested yet.

## Antigravity

In `mcp_config.json`, an HTTP server's address is `serverUrl`:

```json
{
  "mcpServers": {
    "hotline": {
      "serverUrl": "https://hotline.example.com/mcp",
      "headers": {
        "Hotline-Agent": "agy-ide"
      }
    }
  }
}
```

`agy mcp add` does the same from the command line, with `-H` for a header; its flags go before the
server's name. A plugin's servers are named `<plugin>_<server>`.

Antigravity identifies itself as `antigravity-client`, version `v1.0.0`, and its HTTP User-Agent is
`Go-http-client/1.1`. Resources, MCP tasks and headers against Hotline are not tested yet.

## Cursor

In `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "hotline": {
      "url": "https://hotline.example.com/mcp",
      "headers": { "Hotline-Agent": "cursor" }
    }
  }
}
```

Where headers don't arrive, use `?agent=` on the URL. Nothing about Cursor is tested against
Hotline yet.

## VS Code and Copilot

VS Code's MCP support, which Copilot's agent mode uses, takes this in `.vscode/mcp.json`:

```json
{
  "servers": {
    "hotline": {
      "type": "http",
      "url": "https://hotline.example.com/mcp",
      "headers": { "Hotline-Agent": "vscode-copilot" }
    }
  }
}
```

VS Code identifies itself as `Visual Studio Code`. Resources, MCP tasks and headers against Hotline
are not tested yet.

## n8n

n8n's MCP Client Tool node, on an AI Agent, takes the endpoint `https://hotline.example.com/mcp`
with the Streamable HTTP transport and a header credential. Set `Hotline-Agent` to name the
workflow's agent.

The node calls tools and never reads resources, so also set `Hotline-Resources: off`, or add
`?resources=off` to the URL. The node then gets `list_resources` and `read_resource` beside
`send_message`, and reads `a2a://agents/_index.md` and `a2a://tasks/{task_id}?wait=30` through
them. Without it the node has `send_message` alone and can't follow a task that is still working.

To put an n8n Agent behind Hotline, the other direction, see [Fronting agents](Fronting-Agents).

---

See also: [Members and mail](Members-and-Mail) · [Installing](Installing) · [Tools](Tools) ·
[Resources](Resources)
