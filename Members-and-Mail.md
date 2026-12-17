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
there is no reply, an answer is a message. When the sender asked over [A2A](https://a2a-protocol.org/), its task completes with
your text. `hotline member ack ID` acknowledges one message without taking the rest. `leave` puts
the member offline; it keeps its name, and mail still waits for it.

## Read mail over MCP

An [MCP](https://modelcontextprotocol.io/) client with no hooks reads its mail from `a2a://inbox/_next` until `message` is null, sending
`Hotline-Member-Key` and `Hotline-Member-Token` with its MCP requests. `a2a://inbox/_index.md`
lists what waits. In [Claude Code](https://code.claude.com/docs/en/overview)'s `.mcp.json`:

```json
"headers": {
  "Hotline-Member-Key": "${HOTLINE_MEMBER_KEY}",
  "Hotline-Member-Token": "${HOTLINE_MEMBER_TOKEN}"
}
```

Answer with `send_message` to the message's `from`, with no `task_id`.

## A Claude Code session that joins on its own

<!-- Writer B: `hotline hook claude <event>` (SessionStart, UserPromptSubmit, PostToolBatch, Stop,
SessionEnd) as Claude Code command hooks; HOTLINE_URL; HOTLINE_MEMBER binds a session to a joined
member. Source: spec members.md MBR-6, MBR-8, MBR-16; kubed/hotline/hooks/. Test the hooks config
before writing it down. -->

---

See also: [Clients](Clients) · [Tenants and selections](Tenants-and-Selections) ·
[Resources](Resources) · [the members spec](https://github.com/kubed-io/hotline/wiki/members)
