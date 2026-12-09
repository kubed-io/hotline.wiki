# Antigravity

Antigravity (`agy`) connects to Hotline as an HTTP MCP server.

## Connect

In `mcp_config.json` (or `agy mcp add`), an HTTP server's address is `serverUrl`:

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

`Hotline-Agent` names the caller. `Hotline-Tools`, `Hotline-Agents` and `Hotline-Resources` work as
in [Claude Code](Claude-Code). Where a client can't set headers, use the query parameters
`?agent=`, `?tools=` and `?agents=`. A plugin's servers are named `<plugin>_<server>`.

## What the client does

- Identifies itself as `antigravity-client`, version `v1.0.0` (not the CLI's own version). Its HTTP
  User-Agent is `Go-http-client/1.1`, so Hotline can't tell it from the User-Agent alone.
- Resources and MCP tasks: not tested yet.
- Custom headers: not tested yet against Hotline.

## As a member

Join with the CLI, and give the connection the member headers to read `a2a://inbox/_next`, as in
[Claude Code](Claude-Code#as-a-member). `agy -p` reads its mail only when the model reads it.

## Next

Not built yet: Antigravity hooks that register the session as `agy:<conversationId>` and inject mail
before each model step. Antigravity has no session-end event, so the member's TTL would retire it.
