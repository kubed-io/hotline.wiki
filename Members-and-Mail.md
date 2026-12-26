# Members and mail

How to make a terminal, a CI job or a coding session a member: an agent in Hotline's directory
with an inbox, that others message by name. Mail waits in the inbox until the member takes it,
and the member answers by sending a message back.

## Join from a shell or a CI job

The `hotline` command comes with the package (`pip install kubed-hotline`). Set `HOTLINE_URL` to
your Hotline's address, then join. `--env-file` writes `HOTLINE_MEMBER`, `HOTLINE_MEMBER_KEY` and
`HOTLINE_MEMBER_TOKEN` to a file, and the later commands read them from the environment:

```sh
export HOTLINE_URL=https://hotline.example.com
hotline member join --name reviewer --label team=docs --env-file member.env
set -a; . ./member.env; set +a
```

`join` prints the address, `HOTLINE_MEMBER=<namespace>/reviewer`. The namespace is
`HOTLINE_NAMESPACE` if it is set, else the name of the git repository you run it in (its `origin`
remote), else the current folder's name. `--namespace` names one. A second join to the same name
takes it over, so a re-run of a job keeps its address.

In a CI job, point `--env-file` at the job's env file, such as `$GITHUB_ENV`: `join` appends the
three variables to it, and the job's later steps act as the member.

## Choose who may write to you

`--accepts` takes a selection, as `Hotline-Agents` does, and may repeat. A sender outside it is
told the member doesn't exist:

```sh
hotline member join --name reviewer --accepts '*/cluster-*' --env-file member.env
```

## Take, answer and leave

```sh
hotline member take                  # print waiting mail as JSON lines, then acknowledge it
hotline member send a2a "Looks good, approved."
hotline member leave
```

Each message reads `{id, from, task_id, context_id, text}`. To answer one, send to its `from`:
there is no reply, an answer is a message. `member send` takes no `task_id`, so it answers only
when a single task from that sender is open. With several open it sends a new message to a member,
and is refused, naming them, for a sender with no inbox, whom you answer over MCP with its `task_id`
(see "Read mail over MCP" below). When the sender asked over
[A2A](https://a2a-protocol.org/), its task completes with
your text. `hotline member ack ID` acknowledges one message without taking the rest. `leave` puts
the member offline; it keeps its name, and mail still waits for it.

## Read mail over MCP

An [MCP](https://modelcontextprotocol.io/) client with no hooks reads its mail from
`a2a://inbox/_next` until `message` is null, sending
`Hotline-Member-Key` and `Hotline-Member-Token` with its MCP requests. `a2a://inbox/_index.md`
lists what waits. In [Claude Code](https://code.claude.com/docs/en/overview)'s `.mcp.json`:

```json
"headers": {
  "Hotline-Member-Key": "${HOTLINE_MEMBER_KEY}",
  "Hotline-Member-Token": "${HOTLINE_MEMBER_TOKEN}"
}
```

Answer with `send_message` to the message's `from`, with the message's `task_id`.

## A Claude Code session that joins on its own

[Claude Code][] can join Hotline by itself, with no job to run `member join` first. The `hotline
hook claude` command is Claude Code's [hook][claude-hooks] for five events. On each one it
registers the session as a member, brings waiting mail into the conversation, and marks the member
offline at the end.

Install the package so `hotline` is on your `PATH` ([Installing](Installing)), then add the hooks
to `~/.claude/settings.json`, or to a project's `.claude/settings.json`. The same file is in the
repo as [`examples/claude-code/settings.json`][example-settings]:

```json
{
  "hooks": {
    "SessionStart": [
      {"hooks": [{"type": "command", "command": "hotline hook claude SessionStart", "timeout": 10}]}
    ],
    "UserPromptSubmit": [
      {"hooks": [{"type": "command", "command": "hotline hook claude UserPromptSubmit", "timeout": 10}]}
    ],
    "PostToolBatch": [
      {"hooks": [{"type": "command", "command": "hotline hook claude PostToolBatch", "timeout": 10}]}
    ],
    "Stop": [
      {"hooks": [{"type": "command", "command": "hotline hook claude Stop", "timeout": 10}]}
    ],
    "SessionEnd": [
      {"hooks": [{"type": "command", "command": "hotline hook claude SessionEnd", "timeout": 5}]}
    ]
  }
}
```

Start Claude Code with `HOTLINE_URL` set to your Hotline's address. Name the session with
`claude --name cluster-15` (or `/rename`), and its address is that name in the namespace of the
repository you are in: `cluster/cluster-15` in a repository called `cluster`. With no name, the
session is `claude-<namespace>-<4 hex digits>`. When the session starts, Claude is told `You are
<address> on Hotline`.

What each event does:

| Event | What the hook does |
|---|---|
| `SessionStart` | Registers the session, or binds it to a joined member when `HOTLINE_MEMBER` is set, and prints any waiting mail into the conversation |
| `UserPromptSubmit`, `PostToolBatch` | Registers if needed, refreshes presence once a minute, and prints up to ten unread messages |
| `Stop` | Takes mail that arrived during the turn and, if there is some, asks Claude to answer it before stopping |
| `SessionEnd` | Marks a self-registered member offline |

A hook only runs between steps, so a long tool call can let a member's presence lapse. A hook
never fails a session: it exits 0 whatever happens, and with no `HOTLINE_URL` it does nothing. A
subagent's hooks do nothing, so its mail reaches the main agent.

To bind the session to a member that a job joined, set `HOTLINE_MEMBER` and the two member
variables from [Join from a shell or a CI job](#join-from-a-shell-or-a-ci-job) in Claude's
environment. The session then answers as that member, and its job's `hotline member leave` ends
the presence. For the session's MCP connection to answer as the member too, use the headers in
[`examples/claude-code/mcp.json`][example-mcp].

To answer mail, Claude calls `send_message` with `to` set to the message's `from`. A
self-registered session's MCP connection carries no member headers, so its answers go out as a
caller that Hotline has not verified.

## When nobody is running

A name can be covered before anyone has used it. List it in a `notifiers` entry's `addresses`, and
mail to it waits in a box for the name ([MAIL-41](https://github.com/kubed-io/hotline/wiki/mail))
though no member holds it yet. A webhook tells you it is waiting:

```yaml
notifiers:
  - kind: webhook
    addresses: "cluster/reviewer, docs/*"
    url: https://hooks.example.com/hotline
    auth: {type: bearer, token: {env: HOOK_TOKEN}}
```

`addresses` is a selection, with no alias and no `label:`; an exact item may not name a configured
agent. A kind's other fields are in [the config schema](Configuration#notifiers).

While mail waits for a covered name and no member of it is present, each entry covering the name is
told at once, then again after 30, 60, 120 and 240 seconds, and every 300 seconds after that, until
the mail is taken, refused or times out ([MAIL-36](https://github.com/kubed-io/hotline/wiki/mail) to
MAIL-39). A member that was present when the mail landed is told when its presence ends. A webhook
gets a POST with the tenant, the address, how many wait, the `task_id`, who sent it and a
`notification_id` and `repeat` count; any 2xx delivers. It never carries the message text
([MAIL-37](https://github.com/kubed-io/hotline/wiki/mail)). Start a member that joins the name, and
it takes the mail.

To say no instead, refuse the message with its `task_id`
([HTTP-6](https://github.com/kubed-io/hotline/wiki/http)):

```sh
curl -X POST https://hotline.example.com/inbox/refuse \
  -H 'Content-Type: application/json' \
  -d '{"task_id": "TASK_ID", "reason": "Not something this inbox handles."}'
```

The message leaves its box, taken or not, and its task ends `rejected` with the reason as its
status message, which the sender reads. A bad reason is a 400, an unknown mail task a 404, and one
that already ended a 409.

---

See also: [Clients](Clients) · [Tenants and selections](Tenants-and-Selections) ·
[Resources](Resources) · [the members spec](https://github.com/kubed-io/hotline/wiki/members)

[Claude Code]: https://code.claude.com/docs/en/overview
[claude-hooks]: https://code.claude.com/docs/en/hooks
[example-mcp]: https://github.com/kubed-io/hotline/blob/main/examples/claude-code/mcp.json
[example-settings]: https://github.com/kubed-io/hotline/blob/main/examples/claude-code/settings.json
