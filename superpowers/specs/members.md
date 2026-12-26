# Members

*(to go)* Every requirement in this file is *(to go)* or *(not planned)*: a connection's name is its
inbox (MAIL-23), so nothing joins, registers, heartbeats or leaves, and no hook takes mail. The rows
stay true of the code until the work that removes them ships, and then the file goes.

Every agent is in Hotline's pool. A member is one that joins the pool itself, rather than being
configured on a backend: a live Claude Code, Antigravity or Codex CLI session, in any pod or on any
machine, listed with `kind: "member"` in the same directory and task model, so one session can
message another. Inbound messages reach it through its harness's hooks. Hotline has no peers or
subagents: those are a harness's own words, for sessions on its machine and agents in its process.
A harness's subagents share their parent's MCP connection and its headers, so Hotline can't tell
them apart and doesn't try. A subagent that knows its own name from its harness (Claude Code's own
`ListAgents` tool, not Hotline's) can send it as `Hotline-Agent`; otherwise it is its parent.
Hook facts are as of Claude Code 2.1.332, `agy` 1.5.22 and `codex-cli` 0.172.0.

## Use cases

- A Claude Code session sends a message to an Antigravity session by its readable name, and the
  Antigravity session sees it before its next model step.
- A session renamed mid-way is addressed by its new name, and mail sent to its old name before the
  rename is still its own.
- *(proposed)* A Claude Code session reaches remote agents as if they were its own subagents.
- A runner job joins as `selenium-flow/code-245` before Claude Code starts, so mail already waiting
  for that name is its first prompt, and leaves when the job ends.

## Identity and registration

**MBR-1.** *(to go)* A member is identified by its `member_key` (MBR-21) and addressed by
`<namespace>/<name>` (MAIL-1). A session's `member_id` is `<harness>:<session id>` (`claude:…`,
`agy:…`, `codex:…`), from the id each harness gives its hooks: it tells sessions apart, and a joined
member has none until its session binds (MBR-16). A session joins over MCP too
(MBR-24): its `member_id` must be `<harness>:<session id>`, and it is the session's credential,
never shown and never a label. A member that joined (MBR-15) is addressed by the
name it joined with, and keeps it: a title never renames it. Any other member's name, its alias, is
the one it gives; else a slug from the session's title; else the one it already has in that
namespace; else `<harness>-<namespace>-<4 hex digits of the key>`. A derived name that is taken gets
the next four hex digits of the key appended, and a session already named by its title's slug or by
one of those suffixed names keeps it. A title whose slug is empty names nothing. So a session's
address follows its title: a registration with no alias, or a heartbeat, whose title gives another
name renames the member and releases the old name, with no redirect from it, as if the session had
had the new name the whole time: its mail, tasks and token are keyed by `member_key` and stay its
own. A rename never adopts an open name's box (MAIL-6) waiting at the new name: it takes the next
suffixed name instead. A heartbeat's title never renames a member an alias named, nor one that
finds no free name. An explicit alias that is held is `409`. The name is unique in its namespace
(MAIL-1) and changeable. Two registrations of one session at once, with
different aliases, leave the name its record ends with held: a rename releases its old name only
while no later registration has claimed it.

**MBR-2.** *(to go)* A member has two stored values: its presence and its record. The presence is kept with
a TTL (`members.ttl`, 5 minutes by default) that registration and heartbeats refresh; a join's first
TTL is `members.join_ttl` (an hour by default), so a runner's setup before its harness starts
doesn't lapse it. The record (name, labels, title, token hash) is kept `members.record_ttl` (7 days
by default) from its last write, and every proven MCP call renews the presence (MBR-26). A member
without a presence is `offline`, and a heartbeat on a lapsed presence revives it while the record
lives.

## The HTTP control plane

**MBR-3.** *(to go)* Routes, in the OpenAPI document (HTTP-3). Built: `register`, `heartbeat`, `DELETE`,
`inbox/take`, `inbox/ack` and `send`; the `/hooks/claude` row is *(proposed)* (MBR-9). A join is a
register without `member_id` (`name` required); `member join` calls it and `member leave` calls
`DELETE`; a session registering itself sends `member_id` (`alias`
optional). Register answers `200` with `Cache-Control: no-store` (the answer holds a token);
heartbeat and `DELETE` answer `204`. The token is the `Hotline-Member-Token` header, never
`Authorization`. A heartbeat takes `title`, which may rename the member (MBR-1), `status` and an
optional `member_id`, which binds a joined member (MBR-16): a `member_id` bound to another member
is `409`, and one sent by a member that registered itself, other than its own, is `400`. An empty
body is a bare presence refresh.
`DELETE` is idempotent. The mail routes answer with `Cache-Control: no-store`, refusals included,
and take the token as the other routes do. A bad body is `400` (checked before the token, except
on a heartbeat, which checks the token first), a wrong or superseded token or a member that left is
`403`, an unknown member is `404`, and a store
failure is `503`. A send is refused as the `REFUSALS` table says, plus an unknown agent as `404`
`unknown_agent`. A
`member_key` that is not `mbr_` plus 32 hex digits is `404`, as an unknown one is, and a store
failure is `503` with a fixed text.

| Route | Does |
|---|---|
| `POST /members/register` | Upserts `{member_id?, harness, namespace, name?, alias?, title, status, labels}` (MBR-3), refreshes the TTL, returns `{member_key, member_token, address}` (MBR-21) |
| `POST /members/{member_key}/heartbeat` | Refreshes the TTL; updates `title` and `status`; `member_id` binds (MBR-16) |
| `POST /members/{member_key}/inbox/take` | Body `{count?, wait?}` (may be empty): `{messages: [{id, from, task_id, context_id, text}]}`, or `204` when there is no mail; a notice adds `state` (MAIL-22) |
| `POST /members/{member_key}/inbox/ack` | Body `{ids}` (at most 1000): `{acked: n}`, the ids removed |
| `POST /members/{member_key}/send` | Token in `Hotline-Member-Token`; body `{to, text, context_id?}`: the member sends a message, as itself (MBR-5); `200 {task_id, state}` |
| `DELETE /members/{member_key}` | Leaves: ends the presence, marks the member `offline` (MBR-17) |
| `POST /members/{member_key}/wake/claim` | Body `{by, ref?, note?, failed?, attempt?}`: a waker answers the box's wake (MAIL-17); no member token |
| `POST /members/{member_key}/wake` | Sends the box's wake again (MAIL-18); no member token |
| `POST /hooks/claude` | *(proposed)* Claude Code `type: "http"` hooks (MBR-9) |

**MBR-4.** *(to go)* A message a hook printed is acknowledged only afterwards, so a hook that dies first gets
it again (`retake`, QUE-5). A take first retakes the member's own mail idle for `RETAKE_IDLE` (30
seconds), then takes new mail; `hotline member take` prints the messages as JSON lines and then
acks them.

**MBR-5.** *(to go)* There is no reply. A member answers by sending (MAIL-33): a send to `T` that
names the task by its `task_id`, or that names none while `T` holds exactly one open mail task to
the member, completes that task `COMPLETED` with the message as the answer, and opens no task; a
proven member `T` gets the answer as mail (MAIL-22). Any other send is a new message (MAIL-3). A member's send carries `Hotline-Member-Key` and
`Hotline-Member-Token`, so its caller is the member's address; a wrong token or a member that left is refused. Without them the
caller is self-asserted (MCP-2), and its send answers the same way. `POST
/members/{member_key}/send` and `hotline member send TO TEXT` (`-` reads the text from stdin) do it;
they take no `task_id`, so they answer only a single open task.

Mismatch: the code takes no `task_id` for an answer, and without one answers the single task
`pair:` names.

**MBR-6.** *(to go)* `hotline hook <harness> <event>`, shipped in the package, is every command
hook: it reads the harness's stdin JSON, calls the routes, and prints that harness's output format.
Built for `claude` (MBR-8); `agy` and `codex` are *(proposed)* (MBR-12, MBR-14). `hotline hook claude
SessionStart|UserPromptSubmit|PostToolBatch|Stop|SessionEnd` is exit `1` for an unknown harness,
event or argument count, and exit `0` for everything else, whatever happens: never `2`, which would
block a `Stop` or a prompt. When it fails, stdout is empty and stderr has one line,
`hotline hook: <fixed text>`, that names an unexpected error by its type only and never holds a
token, a URL, a header or a server's body; input that is not a JSON object with a `session_id`
(letters, digits, `.`, `_` and `-`, at most 128) is exit `0` with that line. With no `HOTLINE_URL` and
no Redis store it is silent. A subagent's hook (the input carries `agent_id`) does nothing: its
session's mail reaches the main agent only. Over HTTP each call to Hotline is bounded to 2 seconds
(1 for the leave), so an event takes at most its calls (a heartbeat, a registration, a take and an
ack, and `git` lookups of 5 seconds in all on a registration); straight to a store
(`STORE_ENGINE`) no call has its own bound and the whole pass is bounded to 8 seconds. A pass that
finds Hotline away (unreachable over HTTP, a store that is down, or the 8 seconds spent) makes the
session's hooks call nothing for the next 60 seconds. Over HTTP a hook imports neither FastMCP nor
the hub's HTTP app, as it runs on every tool batch.

**MBR-7.** *(to go)* A client with no hooks reads `a2a://inbox` (its `_index.md`), `a2a://inbox/{message_id}`
and `a2a://inbox/_next`, until its `message` is null, with the member headers `Hotline-Member-Key`
and `Hotline-Member-Token` (MCP-32, MCP-34). A message reads as `{id, from, task_id, context_id,
text}`, and a notice of the member's own task adds `state` and, for an input, `pending_inputs`
(MAIL-22), where `from` is the sender's address as `display` shows it: the bare name in `default`,
`namespace/name` elsewhere. To answer it, call `send_message(to=<its from>, task_id=<its task_id>,
message=…)` (MBR-5, MAIL-33): the server instructions and the bundled skill say so. `from` need not be in
`a2a://agents`; it can be an A2A or anonymous asker.

Mismatch: the instructions and the skill say to answer with no `task_id`.

## Joining before the harness

**MBR-15.** *(to go)* `hotline member join --namespace NS --name NAME [--label KEY=VALUE]…
[--harness H] [--tenant TENANT] [--accepts SELECTION] [--env-file PATH]` makes `NS/NAME` a present
member before any session exists, holding the name, and refreshes its TTL. It prints
`HOTLINE_MEMBER=NS/NAME`, and appends that line to `--env-file` when given (a CI job's env file). A
join to a name already held replaces its presence and labels, so a re-run of a job takes over its
name. `--namespace` defaults to the repository's name (MAIL-1). `--tenant` defaults
to `HOTLINE_TENANT`, else `default`: a valid `--tenant` is used as is and `HOTLINE_TENANT` is not
consulted, while a bad `--tenant`, or a bad `HOTLINE_TENANT` when no `--tenant` is given, is a usage
error (exit 2). The member joins that one tenant (TNT-7), and a join that names
a tenant also prints `HOTLINE_TENANT=<tenant>`, and appends it to `--env-file`, so its later
commands act in that tenant. `--accepts` is MBR-23's; it may repeat, and the values are joined
with `,`.

**MBR-16.** *(to go)* Binding is a heartbeat's `member_id`: it binds `<harness>:<session id>` to the joined
member, whose name and token stay as they were, and its title never renames it. A register whose
`member_id` is bound to a joined member is `409`, so the job's token keeps working and its `leave`
still ends the presence. A joined member that has left binds its `member_id` no longer: the
session's register makes a member of its own. The id is bound once the joined member's record
carries it, so a register that lands between a bind's claim and its write is not refused: the
session becomes a member of its own beside the joined one, which keeps its name and token. A
session's hooks bind or register, never both (MBR-8). The `SessionStart` hook finds `HOTLINE_MEMBER` in its environment and
sends that `member_id` (MBR-8); the session's hooks then heartbeat and take mail as the member.
The session's MCP connection answers as the member when its config carries the member's headers
(`examples/claude-code/mcp.json`).

**MBR-17.** *(to go)* `hotline member heartbeat` refreshes a joined member's TTL, and
`hotline member leave` ends its presence. Mail in its box stays until it is taken or expires
(MAIL-5), but what its `a2a://inbox/_next` reads gave is acknowledged (MCP-32). A
member that has left keeps its record for `members.record_ttl`, mail is still accepted, and a join
by its `member_id` revives it.

**MBR-18.** *(to go)* Labels are a string map given at join or registration: at most 32 keys, a key of 1 to 63
characters of letters, digits, `.`, `_`, `/` and `-` that starts with a letter or digit, and a
value of at most 256 characters. They are shown in `GET /agents`, in `a2a://agents`' rows
(`_meta`) and as `labels` in the card's Mail extension `params` (A2A-19), and they are never
credentials. They are not A2A `tags`, which belong to skills. `GET /agents` filters on them
(HTTP-2), and a selection's `label:` items match them (MCP-23).

**MBR-19.** *(to go)* `hotline member` and `hotline hook` reach Hotline at
`HOTLINE_URL`, and in the tenant `HOTLINE_TENANT` names (`default` when unset).
`HOTLINE_TOKEN`, when set, is sent as `Authorization: Bearer …`: a credential for the gateway,
which decides who may reach Hotline (MCP-2). A `401` says to set `HOTLINE_TOKEN`. A `403` or `404`
whose body is not a Hotline route's `{error, detail}` is the gateway's, or a wrong `HOTLINE_URL`'s,
and says so: never that the member's token is not current or that there is no such member. In
direct mode a store that can't be reached says so, apart from a busy one. With no `HOTLINE_URL` and a Redis
store (`STORE_ENGINE=redis`, `REDIS_HOST`), they act on the store directly (MAIL-14), so a stdio
deployment needs no HTTP server; a memory store is refused, as its members would die with the
process. Direct mode refuses any send that needs Docket: new mail, or a message to a configured
backend agent. An answer works in direct mode. It loads the server's own config (`CONFIG_FILE`, or
the same environment the server runs with): without it the CLI doesn't know the configured agents or
the server's member TTLs. The directory never lists a member under a configured agent's address, so
such a record can't shadow or duplicate the agent (MAIL-15).

**MBR-20.** *(to go)* `member join` is `POST /members/register` without `member_id`, and `member leave` is
`DELETE /members/{member_key}` (MBR-3). A register whose `member_id` is bound to a joined member is
`409` (MBR-16). A register is in the request's tenant (`Hotline-Tenant` or `?tenant=`,
MCP-1), which `member join` takes from `--tenant` or `HOTLINE_TENANT`; the member's key, token and
box belong to that tenant (TNT-7), and a name is unique within its namespace in its tenant.

**MBR-21.** *(to go)* Join and registration return `{member_key, member_token, address}`. The
`member_key` is opaque, minted once and kept for the member's whole record; every
`/members/{member_key}` route and every `hotline` hook uses it, so a rename never breaks a hook.
`member join` writes `HOTLINE_MEMBER_KEY` and `HOTLINE_MEMBER_TOKEN` beside `HOTLINE_MEMBER`; a hook
of a member that registered itself keeps them in a file of its own for the session: a hook's state
file, `$XDG_STATE_HOME/hotline/hooks/claude/<session_id>.json` (else
`~/.local/state/hotline/hooks/claude/<session_id>.json`), in a `0700` directory, mode `0600`, opened
never through a symlink and written whole. It holds the tenant, the address, the key and token, the
title, and the hook's own bookkeeping (the last heartbeat, the quiet minute, the mail owed an ack);
a joined member's token is never in it, since the environment has it. The file is deleted when the
session ends. With
`--env-file`, the key and token go to the file and never to stdout, which prints `HOTLINE_MEMBER`
only; without it they print to stdout. The file is opened before the join and never through a
symlink; one with group or other permission bits is tightened to `0600`, even when the join is then
refused, and an unreachable server can leave an empty `0600` file. `heartbeat` and `leave` read the
key and token from the environment only, never from an argument.

**MBR-22.** *(to go)* Taking, acknowledging, sending, heartbeating and leaving need the member's current
`member_token`, sent as the `Hotline-Member-Token` header, else `403`. A member that has left can no
longer take, acknowledge, send or heartbeat: each is `403`, and its mail waits for a later join,
except what `a2a://inbox/_next` gave, which the leave acknowledged (MCP-32). A second `DELETE` of
one that has left, with its token, is `204` (MBR-3). A `member_key` that is unknown, expired or
malformed is `404`. A name held by a configured agent can't be joined or
registered (`409`, MAIL-15). A join that replaces a presence (MBR-15) mints a new token, so the
session it replaced can no longer read the box: its next hook call gets `403`, and the hook tells
that session once, in its context (`LOST`: it no longer holds the name, or the member left), then
makes no call again in that session. A self-registered session that gets `403` registers again instead,
and is told only when its address changed. Who may join a namespace at all is the gateway's decision, as
caller identity is (MCP-2).

**MBR-23.** *(to go)* A member may declare `accepts`, a selection in MCP-23's grammar, at join (`--accepts`)
or registration (`accepts` in the register body). It is kept in the member's record with its
labels; a re-join replaces it, a registration's replaces it too, and a heartbeat never changes it.
Its labels count for an accept list only when it is bound by key and token (TNT-12).
A send to the member from a caller outside it is refused as TNT-13 says; without `accepts` the
member accepts every caller in its tenant.

**MBR-24.** *(to go)* `join(namespace, member_id, name?, title?, labels?, accepts?)` registers
the session as a member, in the request's tenant: `Members.register` with `harness` taken from
`member_id`'s part before the first `:`. A `member_id` with no `:`, an empty id part, or a harness
that isn't a lowercase slug is refused: `member_id is <harness>:<session id>, the harness a
lowercase slug`. It is idempotent per `member_id`: the same key, and the name MBR-1 gives, so a
join with a new title and no `name` renames the member. Each join mints a new
token, which ends every read address an earlier join gave (MCP-36). Refused, as tool errors: an
explicit `name` held by another member (`that name is taken`), a configured agent's name, a
`member_id` bound to a joined member, the name `join` or `leave` (`that name belongs to a Hotline
tool`, MAIL-15), and a bad label, title or `accepts`. It answers
`{namespace, name, address, member_key, presence, next}`: `address` is `<namespace>/<name>`, `next`
the first read address (MCP-36), and there is no token. Annotations as MCP-6. A label whose value
holds the caller's session id, in any case, is refused, the whole `member_id` included: `a label
value is never the session id`.

**MBR-25.** *(to go)* `leave(member_id)` ends the member's presence now and keeps its record
(MBR-2): it is `Members.leave` found by `member_id`, with no token. An unknown `member_id` is the
tool error `no such member`. A second leave answers the same view and changes nothing. It answers
the join's shape with `presence: "offline"` and `next: null`. The acknowledgement of what `_next`
gave (MCP-32), the wake rules and mail still accepted stay as MBR-17 has them. A call or read from
a member that has left is refused, or misses, until it joins again. A member a runner joined (MBR-15)
is refused with the bound-session text, as a join of its `member_id` is: its job leaves it. A
leave that lands while a join of the same `member_id` is under way may win: the member is then
offline with no presence, and the join's read address misses, so the client joins again.

**MBR-26.** *(to go)* A member is proven on every MCP request, by what the request carries:
there is no MCP session to bind (2026-07-28 has none, and agentgateway forwards it statelessly).
A tool call carries a `member_id` argument, taken out by `HotlineVisibility` before the tool's own
validation and proved by `Members.prove`: when the request carries member headers they decide, and
the argument is ignored. No tool's schema declares the argument, and no text a model reads names it.
An inbox read is proven by its read address (MCP-36). A `member_id` that names no member, or one that
has left, is refused as MCP-34 refuses a bad header proof: `no such member`, `the member has left`.
A `member_id` sent as null is `no such member` too, never a call with no proof.
Every proof that succeeds renews the presence, writing at most once every 60 seconds and never
writing the record, so an idle chat's record lives `members.record_ttl` from its last join. The
presence lives `members.join_ttl` for a member a runner joined (MBR-15) and `members.ttl` otherwise.
A renewal is a compare-and-set that writes only a lapsed presence or this token's old one, and
clears the box's wake as a heartbeat does (MBR-8): so a read proven by headers renews too, and a
woken member's first read clears its wake. A renewal that fails never fails the call. A member a
runner joined is never proven by `member_id`, as a join of its `member_id` is refused (MBR-1): the
call is refused with the bound-session text. The HTTP routes are unchanged (MBR-8).
A member with no hooks is made present by a read or a tool listing that its headers prove, for
`members.ttl` (`members.join_ttl` if a runner joined it): mail that lands in that window wakes
nobody until the presence lapses, `ttl` plus a second later (MAIL-7), where before a member that
only read stayed absent and new mail woke it at once. `member_id` guards against misdelivery, not
against a hostile chat run by the same local user: Claude Code keeps every session id in
`~/.claude/projects/`, so one chat's model can pass another chat's `member_id` and read or
acknowledge its mail, as a registration by `member_id` over HTTP already allowed (MBR-1).

## Claude Code

**MBR-8.** *(to go)* Hooks, built for Claude Code (2.1.332), each reading `session_id` and, on
`SessionStart` and `UserPromptSubmit`, `session_title` (set only for a custom title: `--name`,
`/rename`) from the input:

- `SessionStart` binds or registers. A session with `HOTLINE_MEMBER` is bound to that member (MBR-16),
  and one without registers itself as `claude:<session_id>` with its title, in its repository's
  namespace (MAIL-1) and the tenant `HOTLINE_TENANT` names. The address is the title's slug,
  unprefixed (`--name cluster-15` in the `cluster` repository is `cluster/cluster-15`); no usable
  title gives MBR-1's `claude-<namespace>-<4 hex digits>`, and a title that is too long or holds a
  control character falls back to that too. A second session with the same title takes the slug with
  4 hex digits more. A resumed session keeps its key and name. It prints `You are <address> on
  Hotline` and any waiting mail as `hookSpecificOutput.additionalContext`, and returns `sessionTitle`
  (the member's name) only for a joined member whose input has no title.
- `UserPromptSubmit` and `PostToolBatch` register or bind if the session is not yet a member,
  heartbeat when 60 seconds have passed, register again at once when the title changed (the address
  follows it, MBR-1, and a new address prints `MOVED`), take at most
  10 unread messages and print them as `additionalContext`. A take does not refresh the presence.
- `Stop` returns at once when `stop_hook_active`. Else, for a session that already holds a member
  and has not lost it, it takes mail and, when there is some, answers `{decision: "block", reason}`
  once. It never registers, binds or heartbeats, and so never blocks for a notice: `LOST`, `MOVED`
  and `You are ...` come with the next prompt or tool batch.
- `SessionEnd` makes a best-effort `DELETE` for a self-registered member only (SessionEnd hooks share
  1.5 seconds unless a hook sets its own `timeout`: the example settings give it `5`, the leave itself
  waits 1 second), then deletes the state file. In the 60 seconds after Hotline was found away it only
  deletes the state file: the member stays on the roster until its presence lapses, and a later session
  with the same title may come back with a suffixed name. A leave killed by the hook's timeout leaves
  its state file behind. It never leaves a joined member: its job's `hotline member leave` does
  (MBR-17). It prints nothing.
- A saved state of another tenant, or one whose joined or self-registered kind no longer matches the
  environment (`HOTLINE_MEMBER` set or unset), is dropped: the session starts afresh.

A message is printed and flushed first and acknowledged afterwards (MBR-4); an acknowledgement that
fails is remembered (the newest 1000 ids), so the retake 30 seconds later is acknowledged without being
shown again. Hotline does not cut long mail: past Claude Code's 10,000 characters it saves the
overflow to a file. Hooks never claim a wake (MAIL-17): a join, and the binding's heartbeat, clear
it (MAIL-7).

A self-registered session answers as its MCP connection's caller, not as itself, until the choice of
how it identifies itself is made: its connection carries no member headers, so a `send_message` goes
out self-asserted (MCP-2). A joined member's session answers as the member through
`examples/claude-code/mcp.json`. After `/clear` a self-registered session may come back with a
suffixed name, as a second session with the same title would.

**Later.** A long tool call lapses a joined member's presence, as a hook runs only between tool
batches: the job heartbeating, or a longer `members.ttl` for joined members, would cover it. State
files of sessions that never ended (a killed pod) are never swept.

**MBR-9.** *(not planned)* `POST /hooks/claude` takes Claude Code's own hook input as the body (it
can't be customised) and answers hook-output JSON or an empty `204`.

**MBR-10.** *(not planned)* The `hotline` plugin adds one tool to Claude Code, a wrapped
`send_message` that passes the chat's `member_id`. It registers through `join` at each prompt,
reads its mail by following `next` (MCP-36), and calls `leave` from SessionEnd. It hides `join` and
`leave` from the model with `tool.offer`, so its connection uses the `directory` or `agents` mode
(MCP-4). It never runs beside `hotline hook claude` for the same session: both would register the
session and split its mail.

## Antigravity

**MBR-11.** *(not planned)* Plugin hooks are synchronous `type: "command"` hooks with camelCase JSON;
`hooks.json`'s top-level keys are hook names wrapping their events; the hook process runs in the
folder holding `hooks.json`, and the stdin `cwd` is the agent's directory.

**MBR-12.** *(not planned)* `SessionStart` registers `agy:<conversationId>`, taking the title from
`product.v1.ConversationService/GetConversation` (header `x-antigravity-csrf-token`;
`annotations.title`, else `state.summary`) when the language-server address and token are in the
hook's environment, else the workspace name. `PreInvocation` (before every model step) takes mail,
failing open after 1 second, and injects it as
`{"injectSteps": [{"systemMessage": {"systemMessage": …, "metadata": {"user_markdown": …}}}]}`.
`Stop` returns at once when `continuationActive`, else may answer `{"decision": "continue",
"reason": …}`. Antigravity has no session-end event; the TTL retires the member.

## Codex CLI

**MBR-13.** *(not planned)* `~/.codex/hooks.json` holds events under a top-level `"hooks"` object;
stdin is snake_case (`session_id`, `transcript_path`, `cwd`, and `turn_id` on turn events). Plain
stdout is context only for `SessionStart` and `UserPromptSubmit`; other events print JSON.

**MBR-14.** *(not planned)* `SessionStart` registers `codex:<session_id>`; `UserPromptSubmit` prints
unread mail; `PostToolUse` takes mail at most every 3 seconds and prints
`{"hookSpecificOutput": {"additionalContext": …}}`; `Stop` may print
`{"decision": "block", "reason": …}`, which continues the turn with the reason as the prompt;
`SessionEnd` makes a best-effort `DELETE`. Headless `codex exec` needs pre-trusted hooks or
`--dangerously-bypass-hook-trust`.
