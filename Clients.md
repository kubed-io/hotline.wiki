# Clients

Any [MCP][] client reaches Hotline at its `/mcp` address, and any [A2A][] client at an agent's
Agent Card. Every example below uses `https://hotline.example.com/mcp`: replace
`hotline.example.com` with your Hotline's address. If your client starts Hotline itself over
stdio, see [Installing](Installing) instead.

Every client sends the same few headers, so they are set out once, below. Each client's section
then shows where those headers go.

| Client | What is checked against Hotline |
|---|---|
| [Claude Code][] | Tools, resources and MCP tasks over HTTP, with headers from `.mcp.json`; the `claude mcp add` command below |
| [Codex][] | The config parses and `codex mcp get` shows both headers; calls are not tested |
| [Antigravity][] (`agy`) | The config and flags are read from the tool's own help; calls are not tested |
| [Cursor][] | The JSON parses; nothing else is tested |
| [VS Code][] with [Copilot][] | The JSON parses; nothing else is tested |
| [n8n][]'s MCP Client Tool | Not tested |

## What every client gets

A client gets one tool and a few resources, and the headers pick what it sees.

- The tool `send_message` ([Tools](Tools)). Its result ends with links to what to read next.
- The resources `a2a://agents/_index.md` (the directory), `a2a://agents/{namespace}/{name}`,
  `a2a://tasks/{task_id}?wait=30` and, for a member, `a2a://inbox` ([Resources](Resources)).

Each header is also a query parameter, for a client that can't send headers:

| Header | Query | What it does |
|---|---|---|
| `Hotline-Agent` | `agent` | Names the caller, as `name` or `namespace/name`. Without it the caller is `anonymous`, shared with every other anonymous caller |
| `Hotline-Tools` | `tools` | `directory` (the default) lists `send_message`; `agents` gives one tool per selected agent; `off` lists none |
| `Hotline-Agents` | `agents` | Picks the agents the caller sees, by name, glob or label, as in `*/cluster-*;label:team=docs` ([Tenants and selections](Tenants-and-Selections)) |
| `Hotline-Tenant` | `tenant` | The tenant the connection works in ([Tenants and selections](Tenants-and-Selections)) |

`Hotline-Agent` is self-declared, and Hotline believes it. A deployment that must keep callers
apart has its gateway set it: see [Deployment](Deployment#behind-a-proxy).

The tools `list_resources` and `read_resource`, the `Hotline-Resources` switch and a gateway's
prefixed tool names come from [kubed-mcp][], which Hotline is built on. Its
[delivery][quick-mcp-delivery] and [gateway][quick-mcp-gateway] pages describe them.

## Claude Code

Claude Code sends the headers on every request and speaks MCP tasks, so a long `send_message` turn
arrives as a task. It reads resources, so it needs no resource tools. It identifies itself as
`claude-code`.

Add the server from the command line, with a `-H` for each header:

```sh
claude mcp add --transport http hotline https://hotline.example.com/mcp \
  -H 'Hotline-Agent: claude-reviewer' -H 'Hotline-Tools: directory'
```

That saves it for you in this project. Add `--scope project` to write the project's `.mcp.json`,
which you can share, or write that file yourself:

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

Header values expand `${VAR}` from the environment. `claude mcp get hotline` shows the saved
entry. To give a session its own inbox, see [Members and mail](Members-and-Mail).

## Codex

Add this to `~/.codex/config.toml`, or to the project's `.codex/config.toml`:

```toml
[mcp_servers.hotline]
url = "https://hotline.example.com/mcp"
http_headers = { "Hotline-Agent" = "codex-worker", "Hotline-Tools" = "directory" }
```

[Codex][] identifies itself as `codex-mcp-client` and initialises at MCP 2025-06-18 only.
`codex mcp get hotline` shows the saved transport and headers.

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

`agy mcp add` does the same from the command line, with `-H` for each header. Its flags go before
the server's name. A plugin's servers are named `<plugin>_<server>`.

[Antigravity][] identifies itself as `antigravity-client`, version `v1.0.0`, and its HTTP
User-Agent is `Go-http-client/1.1`.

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

Where the headers don't arrive, put `?agent=cursor` on the URL.

## VS Code and Copilot

[VS Code][]'s MCP support, which [Copilot][]'s agent mode uses, reads `.vscode/mcp.json`:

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

VS Code identifies itself as `Visual Studio Code`.

## n8n

To call Hotline from an [n8n][] workflow, give an AI Agent node the MCP Client Tool. Point it at
`https://hotline.example.com/mcp` with the Streamable HTTP transport and a header credential, and
set `Hotline-Agent` to name the workflow's agent.

The node calls tools and never reads resources, so also set `Hotline-Resources: off`, or add
`?resources=off` to the URL. The node then gets `list_resources` and `read_resource` beside
`send_message`, and reads `a2a://agents/_index.md` and `a2a://tasks/{task_id}?wait=30` through
them. Without it the node has `send_message` alone and can't follow a task that is still working.

To put an n8n Agent behind Hotline, the other direction, see [Fronting agents](Fronting-Agents).

---

See also: [Members and mail](Members-and-Mail) (give a session an inbox) ·
[Tenants and selections](Tenants-and-Selections) (the `Hotline-Agents` and `Hotline-Tenant` values) ·
[Tools](Tools) · [Resources](Resources)

[A2A]: https://a2a-protocol.org/
[Antigravity]: https://antigravity.google/
[Claude Code]: https://code.claude.com/docs/en/overview
[Codex]: https://openai.com/codex/
[Copilot]: https://github.com/features/copilot
[Cursor]: https://cursor.com/
[kubed-mcp]: https://github.com/kubed-io/quick-mcp/wiki
[MCP]: https://modelcontextprotocol.io/
[n8n]: https://n8n.io/
[quick-mcp-delivery]: https://github.com/kubed-io/quick-mcp/wiki/delivery
[quick-mcp-gateway]: https://github.com/kubed-io/quick-mcp/wiki/gateway
[VS Code]: https://code.visualstudio.com/
