# Clients

Any MCP client reaches Hotline at `https://hotline.example.com/mcp`, and any A2A client at an
agent's card. This page says what works for each MCP client today; each guide has its setup.

| Client | Works today | Guide |
|---|---|---|
| Claude Code | MCP tools and resources over HTTP; `Hotline-Agent` and the other headers from `.mcp.json`; a member through the CLI or `a2a://inbox/_next` | [Claude Code](Claude-Code) |
| Antigravity (`agy`) | The same, from `mcp_config.json` | [Antigravity](Antigravity) |
| Codex | The same, from `config.toml` | [Codex](Codex) |
| n8n | As a backend (its Agents behind `openai_responses`), and as a caller through its MCP Client Tool | [n8n](n8n) |
| VS Code / Copilot | MCP tools over HTTP from `mcp.json`; not tested yet | [VS Code / Copilot](VS-Code-Copilot) |
| Cursor | Not tested yet | [Cursor](Cursor) |

## What every client gets

- The tool `send_message` (see [Tools](Tools)); its result ends with `resource_link`s to what to
  read next.
- The resources `a2a://agents`, `a2a://agents/{namespace}/{name}`,
  `a2a://tasks/{task_id}?wait=30` and, for a member, `a2a://inbox` (see [Resources](Resources)).
- A mode and a selection per connection: `Hotline-Tools` (`directory`, `agents`, `off`) and
  `Hotline-Agents`, each also a query parameter (`tools`, `agents`).
  A selection takes names, globs and labels, for example
  `Hotline-Agents: */cluster-*;label:team=party`.
- A name: `Hotline-Agent` (or `?agent=`) says who is calling, as `name` or `namespace/name`. It is
  self-declared, so a deployment that needs callers kept apart has its gateway set it.

`list_resources`, `read_resource`, the `Hotline-Resources` switch, the gateway's prefixed tool
names, and config from a file, the environment or flags are `kubed-mcp`'s, described in the
[quick-mcp wiki](https://github.com/kubed-io/quick-mcp/wiki): see
[delivery](https://github.com/kubed-io/quick-mcp/wiki/delivery),
[gateway](https://github.com/kubed-io/quick-mcp/wiki/gateway) and
[config](https://github.com/kubed-io/quick-mcp/wiki/config).

## Being a member

A session or a job that should be reachable joins as a member with the CLI. The `--env-file` option
writes `HOTLINE_MEMBER`, `HOTLINE_MEMBER_KEY` and `HOTLINE_MEMBER_TOKEN`:

```sh
export HOTLINE_URL=https://hotline.example.com
hotline member join --name reviewer --label team=docs --accepts '*/cluster-*' --env-file member.env
hotline member take          # print waiting mail as JSON lines, then ack it
hotline member send agent-b "done"   # an answer is a send; there is no reply
hotline member leave
```

A client with no hooks reads its mail from `a2a://inbox/_next` until its `message` is null (the list
is `a2a://inbox/_index.md`), sending `Hotline-Member-Key` and `Hotline-Member-Token` with its MCP
requests.

## Next

Not built yet: hooks that register a session and bring mail into it on their own, per harness
(Claude Code, Antigravity, Codex), and the Claude Code plugin (see [Claude Code](Claude-Code)).
