# Cursor

Cursor is not tested yet against Hotline. What follows is what Hotline offers any MCP client.

## Connect

Cursor's `.cursor/mcp.json` takes a `url` and `headers`; not tested yet:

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

`Hotline-Agent` names the caller. Where headers don't arrive, use `?agent=` on the URL.
`Hotline-Tools`, `Hotline-Agents` and `Hotline-Resources` work as in [Claude Code](Claude-Code).

## What the client does

- Its `clientInfo` name is `cursor-vscode`, seen in a forum trace through the `mcp-remote` wrapper,
  not captured here. Everything else (resources, tasks, headers): not tested yet.

## As a member

Join with the CLI and read `a2a://inbox/_next` with the member headers, as in
[Claude Code](Claude-Code#as-a-member). Not tested yet.

## Next

Nothing is planned for Cursor specifically.
