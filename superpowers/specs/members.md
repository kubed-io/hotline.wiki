# Members

Every agent is in Hotline's pool. A member is one that joins the pool itself, rather than being
configured on a backend: a live Claude Code, Antigravity or Codex CLI session, in any pod or on any
machine, listed with `kind: "member"` in the same directory and task model, so one session can
message another. Inbound messages reach it through its harness's hooks. Hotline has no peers or
subagents: those are a harness's own words, for sessions on its machine and agents in its process.
Hook facts are as of Claude Code 2.1.332, `agy` 1.5.22 and `codex-cli` 0.172.0.

## Use cases

- A Claude Code session sends a message to an Antigravity session by its readable name, and the
  Antigravity session sees it before its next model step.
- A session renamed mid-way keeps receiving its mail.
- A Claude Code session reaches remote agents as if they were its own subagents.
- A runner job joins as `selenium-flow/code-245` before Claude Code starts, so mail already waiting
  for that name is its first prompt, and leaves when the job ends.

## Identity and registration

**MBR-1.** *(proposed)* A member is identified by its `member_key` (MBR-21) and addressed by
`<namespace>/<name>` (MAIL-1). A session's `member_id` is `<harness>:<session id>` (`claude:…`,
`agy:…`, `codex:…`), from the id each harness gives its hooks: it tells sessions apart, and a joined
member has none until its session binds (MBR-16). A member that joined (MBR-15) is addressed by the
name it joined with. Any other member's name, its alias, is a slug from the session's title when
there is one, else `<harness>-<repo>-<4 chars>`, unique in its namespace (MAIL-1) and changeable.

**MBR-2.** *(proposed)* A member's card is kept with a TTL (`members.ttl`, 5 minutes by default)
that registration and heartbeats refresh; a join's first TTL is `members.join_ttl` (an hour by
default), so a runner's setup before its harness starts doesn't lapse it. An expired member is
`offline`.

## The HTTP control plane

**MBR-3.** *(proposed)* Routes, in the OpenAPI document (HTTP-3):

| Route | Does |
|---|---|
| `POST /members/register` | Upserts `{member_id?, harness, namespace, name?, alias?, title, status, labels}` (MBR-20), refreshes the TTL, returns `{member_key, member_token, address}` (MBR-21) |
| `POST /members/{member_key}/heartbeat` | Refreshes the TTL; updates `title` and `status` |
| `POST /members/{member_key}/inbox/take` | `Inbox.take` (QUE-4) on the member's box: `{messages: [{id, from, task_id, text}]}`, or `204` |
| `POST /members/{member_key}/inbox/ack` | `Inbox.ack` of `{ids}` |
| `POST /members/{member_key}/reply` | Completes the sender's task with the reply, through `Store.update(notify=True)` |
| `DELETE /members/{member_key}` | Leaves: ends the presence, marks the member `offline` (MBR-17) |
| `POST /hooks/claude` | Claude Code `type: "http"` hooks (MBR-9) |

**MBR-4.** *(proposed)* A message a hook printed is acknowledged only afterwards, so a hook that
dies first gets it again (`retake`, QUE-5).

**MBR-5.** *(proposed)* A member may write the reply to a task addressed to it (`task.agent` is its
address) although it is not that task's caller.

**MBR-6.** *(proposed)* `hotline hook <harness> <event>`, shipped in the package, is every command
hook: it reads the harness's stdin JSON, calls the routes, and prints that harness's output format.

**MBR-7.** *(proposed)* A `check_inbox` MCP tool serves clients with no hooks.

## Joining before the harness

**MBR-15.** *(proposed)* `hotline member join --namespace NS --name NAME [--label KEY=VALUE]…
[--harness H] [--env-file PATH]` makes `NS/NAME` a present member before any session exists, holding
the name, and refreshes its TTL. It prints `HOTLINE_MEMBER=NS/NAME`, and appends that line to
`--env-file` when given (a CI job's env file). A join to a name already held replaces its
presence and labels, so a re-run of a job takes over its name.

**MBR-16.** *(proposed)* A `SessionStart` hook that finds `HOTLINE_MEMBER` in its environment binds
`<harness>:<session id>` to that member instead of registering one: the session's hooks heartbeat,
take mail and reply as it, and its title never renames it.

**MBR-17.** *(proposed)* `hotline member heartbeat` refreshes a joined member's TTL, and
`hotline member leave` ends its presence. Mail in its box stays until it is taken or expires
(MAIL-5).

**MBR-18.** *(proposed)* Labels are a string map given at join or registration. They are shown in
`GET /agents` and as `labels` in the card's Mail extension `params` (A2A-19), and they are never
credentials. They are not A2A `tags`, which belong to skills. `GET /agents` filters on them
(HTTP-2).

**MBR-19.** *(proposed)* `hotline member` and `hotline hook` reach Hotline at `HOTLINE_URL`. With no
`HOTLINE_URL` and a Redis store (`STORE_ENGINE=redis`, `REDIS_HOST`), they act on the store
directly (MAIL-14), so a stdio deployment needs no HTTP server.

**MBR-20.** *(proposed)* `POST /members/register` (MBR-3) without `member_id` is a join: it is what
`member join` calls. `DELETE /members/{member_key}` is `member leave`.

**MBR-21.** *(proposed)* Join and registration return `{member_key, member_token, address}`. The
`member_key` is opaque, minted once and kept for the member's whole record; every
`/members/{member_key}` route and every `hotline` hook uses it, so a rename never breaks a hook.
`member join` writes `HOTLINE_MEMBER_KEY` and `HOTLINE_MEMBER_TOKEN` beside `HOTLINE_MEMBER`; a hook
of a member that registered itself keeps them in a file of its own for the session.

**MBR-22.** *(proposed)* Taking, acknowledging, replying, heartbeating and leaving need the member's
current `member_token`, else `403`. A join that replaces a presence (MBR-15) mints a new token, so
the session it replaced can no longer read the box: its next hook call gets `403`, and the hook
tells that session its name was taken over. Who may join a namespace at all is the
gateway's decision, as caller identity is (MCP-2).

## Claude Code

**MBR-8.** *(proposed)* Hooks: `SessionStart` registers, reading `session_id` and
`session_title` from the input, and may return `sessionTitle` (honoured on startup, resume and
fork); `UserPromptSubmit` and `PostToolBatch` take unread mail and return
`hookSpecificOutput.additionalContext`; `Stop` returns at once when `stop_hook_active`, else takes
mail and may answer `{decision: "block", reason}` once; `SessionEnd` makes a best-effort
`DELETE` (SessionEnd hooks share 1.5 seconds).

**MBR-9.** *(proposed)* `POST /hooks/claude` takes Claude Code's own hook input as the body (it
can't be customised) and answers hook-output JSON or an empty `204`.

**MBR-10.** *(proposed)* A `hotline` plugin mod (`hooks/hooks.json` `"modules"`) registers each
agent from `GET /agents` with `$.agent.register`, which appears as `hotline:<name>`; hides
offline ones with `agent.offer` returning `{isOffered: false}` (a registered agent can't be
unregistered); and intercepts the `Agent` tool (and `SendMessage`, or the `session.send` hook) for
`hotline:` targets, calling `send_message` with `Hotline-Agent: claude:<session_id>`. The MCP
server is added with `?tools=off`. The `{result}` a `tool.call` handler returns is validated
against the tool's output schema, so its shape is proven in a spike first.

## Antigravity

**MBR-11.** *(proposed)* Plugin hooks are synchronous `type: "command"` hooks with camelCase JSON;
`hooks.json`'s top-level keys are hook names wrapping their events; the hook process runs in the
folder holding `hooks.json`, and the stdin `cwd` is the agent's directory.

**MBR-12.** *(proposed)* `SessionStart` registers `agy:<conversationId>`, taking the title from
`product.v1.ConversationService/GetConversation` (header `x-antigravity-csrf-token`;
`annotations.title`, else `state.summary`) when the language-server address and token are in the
hook's environment, else the workspace name. `PreInvocation` (before every model step) takes mail,
failing open after 1 second, and injects it as
`{"injectSteps": [{"systemMessage": {"systemMessage": …, "metadata": {"user_markdown": …}}}]}`.
`Stop` returns at once when `continuationActive`, else may answer `{"decision": "continue",
"reason": …}`. Antigravity has no session-end event; the TTL retires the member.

## Codex CLI

**MBR-13.** *(proposed)* `~/.codex/hooks.json` holds events under a top-level `"hooks"` object;
stdin is snake_case (`session_id`, `transcript_path`, `cwd`, and `turn_id` on turn events). Plain
stdout is context only for `SessionStart` and `UserPromptSubmit`; other events print JSON.

**MBR-14.** *(proposed)* `SessionStart` registers `codex:<session_id>`; `UserPromptSubmit` prints
unread mail; `PostToolUse` takes mail at most every 3 seconds and prints
`{"hookSpecificOutput": {"additionalContext": …}}`; `Stop` may print
`{"decision": "block", "reason": …}`, which continues the turn with the reason as the prompt;
`SessionEnd` makes a best-effort `DELETE`. Headless `codex exec` needs pre-trusted hooks or
`--dangerously-bypass-hook-trust`.
