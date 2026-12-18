## `join` and `leave` for client plugins

`join` and `leave` are for a plugin's hooks, not for a model. To make a session a member without a
plugin, see [Members and mail](Members-and-Mail). They are never named in the
instructions or the `hotline` skill, and a plugin hides them with `tool.offer`. A plugin that
calls them needs the `directory` or `agents` mode, since `off` lists no tool.

A chat joins by its `member_id`, `<harness>:<session id>` (`claude:<session_id>`). The id is the
chat's credential: never put it in a label, and Hotline refuses a label whose value is the id.
MCP 2026-07-28 has no session, so Hotline proves the member on every request:

- a tool call carries `member_id` as an extra argument, which Hotline takes out before the tool
  sees it, so `send_message` needs no change to its schema;
- an inbox read follows `next`. `join` returns the first read address, `a2a://inbox/nxt_<hex>`,
  and every read answers with the next. An address works once, and a later `join` ends every
  older one. A miss means joining again and reading its `next`.

Every proven call renews the member's presence. `leave` puts it offline at once and keeps its
record for `members.record_ttl`; mail still waits, and a `join` with the same `member_id` brings
it back.
