# Peers

Live interactive sessions (Claude Code, Antigravity, Codex CLI) as agents of `kind: "peer"` in the
same directory and task model, so one session can message another. Inbound messages reach a
session through its harness's hooks. Hook facts are as of Claude Code 2.1.332, `agy` 1.5.22 and
`codex-cli` 0.172.0.

## Use cases

- A Claude Code session sends a message to an Antigravity session by its readable name, and the
  Antigravity session sees it before its next model step.
- A session renamed mid-way keeps receiving its mail.
- A Claude Code session reaches remote agents as if they were its own subagents.

## Identity and registration

**PEER-1.** *(proposed)* A peer's id is `<harness>:<session id>` (`claude:…`, `agy:…`, `codex:…`),
from the id each harness gives its hooks. Its alias is a slug, from the session's title when there
is one, else `<harness>-<repo>-<4 chars>`, unique in the directory and changeable.

**PEER-2.** *(proposed)* A peer's card is kept with a TTL (`peer_ttl`, 5 minutes by default) that
registration and heartbeats refresh; an expired peer is `offline`.

## The HTTP control plane

**PEER-3.** *(proposed)* Routes, in the OpenAPI document (HTTP-3):

| Route | Does |
|---|---|
| `POST /peers/register` | Upserts `{peer_id, harness, alias, workspace, title, status}`, refreshes the TTL, returns `{peer_id, alias}` |
| `POST /peers/{peer_id}/heartbeat` | Refreshes the TTL; updates `title` and `status` |
| `POST /peers/{peer_id}/inbox/take` | `Inbox.take` (QUE-4) on the peer's box: `{messages: [{id, from, task_id, text}]}`, or `204` |
| `POST /peers/{peer_id}/inbox/ack` | `Inbox.ack` of `{ids}` |
| `POST /peers/{peer_id}/reply` | Completes the sender's task with the reply, through `Store.update(notify=True)` |
| `DELETE /peers/{peer_id}` | Marks the peer `offline` |
| `POST /hooks/claude` | Claude Code `type: "http"` hooks (PEER-9) |

**PEER-4.** *(proposed)* A message a hook printed is acknowledged only afterwards, so a hook that
dies first gets it again (`retake`, QUE-5).

**PEER-5.** *(proposed)* A peer may write the reply to a task addressed to it (`task.agent` is its
alias or id) although it is not that task's caller.

**PEER-6.** *(proposed)* `hotline hook <harness> <event>`, shipped in the package, is every command
hook: it reads the harness's stdin JSON, calls the routes, and prints that harness's output format.

**PEER-7.** *(proposed)* A `check_inbox` MCP tool serves clients with no hooks.

## Claude Code

**PEER-8.** *(proposed)* Hooks: `SessionStart` registers, reading `session_id` and
`session_title` from the input, and may return `sessionTitle` (honoured on startup, resume and
fork); `UserPromptSubmit` and `PostToolBatch` take unread mail and return
`hookSpecificOutput.additionalContext`; `Stop` returns at once when `stop_hook_active`, else takes
mail and may answer `{decision: "block", reason}` once; `SessionEnd` makes a best-effort
`DELETE` (SessionEnd hooks share 1.5 seconds).

**PEER-9.** *(proposed)* `POST /hooks/claude` takes Claude Code's own hook input as the body (it
can't be customised) and answers hook-output JSON or an empty `204`.

**PEER-10.** *(proposed)* A `hotline` plugin mod (`hooks/hooks.json` `"modules"`) registers each
agent from `GET /agents` with `$.agent.register`, which appears as `hotline:<name>`; hides
offline ones with `agent.offer` returning `{isOffered: false}` (a registered agent can't be
unregistered); and intercepts the `Agent` tool (and `SendMessage`, or the `session.send` hook) for
`hotline:` targets, calling `send_message` with `Hotline-Agent: claude:<session_id>`. The MCP
server is added with `?tools=off`. The `{result}` a `tool.call` handler returns is validated
against the tool's output schema, so its shape is proven in a spike first.

## Antigravity

**PEER-11.** *(proposed)* Plugin hooks are synchronous `type: "command"` hooks with camelCase JSON;
`hooks.json`'s top-level keys are hook names wrapping their events; the hook process runs in the
folder holding `hooks.json`, and the stdin `cwd` is the agent's directory.

**PEER-12.** *(proposed)* `SessionStart` registers `agy:<conversationId>`, taking the title from
`product.v1.ConversationService/GetConversation` (header `x-antigravity-csrf-token`;
`annotations.title`, else `state.summary`) when the language-server address and token are in the
hook's environment, else the workspace name. `PreInvocation` (before every model step) takes mail,
failing open after 1 second, and injects it as
`{"injectSteps": [{"systemMessage": {"systemMessage": …, "metadata": {"user_markdown": …}}}]}`.
`Stop` returns at once when `continuationActive`, else may answer `{"decision": "continue",
"reason": …}`. Antigravity has no session-end event; the TTL retires the peer.

## Codex CLI

**PEER-13.** *(proposed)* `~/.codex/hooks.json` holds events under a top-level `"hooks"` object;
stdin is snake_case (`session_id`, `transcript_path`, `cwd`, and `turn_id` on turn events). Plain
stdout is context only for `SessionStart` and `UserPromptSubmit`; other events print JSON.

**PEER-14.** *(proposed)* `SessionStart` registers `codex:<session_id>`; `UserPromptSubmit` prints
unread mail; `PostToolUse` takes mail at most every 3 seconds and prints
`{"hookSpecificOutput": {"additionalContext": …}}`; `Stop` may print
`{"decision": "block", "reason": …}`, which continues the turn with the reason as the prompt;
`SessionEnd` makes a best-effort `DELETE`. Headless `codex exec` needs pre-trusted hooks or
`--dangerously-bypass-hook-trust`.
