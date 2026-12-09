# VS Code and Copilot

VS Code's MCP support, used by Copilot's agent mode, can connect to Hotline over HTTP. This guide is
not tested yet against Hotline: its snippets come from VS Code's documented format.

## Connect

In `.vscode/mcp.json`:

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

`Hotline-Agent` names the caller; `Hotline-Tools`, `Hotline-Agents` and `Hotline-Resources` work as
in [Claude Code](Claude-Code).

## What the client does

- Identifies itself as `Visual Studio Code`, with its version (from VS Code's source).
- Resources, MCP tasks and header handling against Hotline: not tested yet.

## As a member

Join with the CLI and give the connection the member headers to read `a2a://inbox/_next`, as in
[Claude Code](Claude-Code#as-a-member). Not tested yet.

## Next

Nothing is planned for VS Code or Copilot specifically; hooks are planned for Claude Code,
Antigravity and Codex only.
