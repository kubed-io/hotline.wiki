# Getting started

In ten minutes you run Hotline on your machine, message an agent over
[A2A](https://a2a-protocol.org/), join as a member from a terminal, and answer your first mail.
You need [uv](https://docs.astral.sh/uv/guides/tools/) and `curl`.

## Start Hotline

Save this as `config.yaml`. It fronts one agent at a placeholder address, so the server starts and
lists it before you have a real one:

```yaml
backends:
- name: n8n
  kind: openai_responses
  url: https://agents.example.com/agent-webhook/{agent_id}/responses
  continuity: conversation
  auth:
    type: bearer
    token:
      env: ASSISTANT_TOKEN
agents:
- name: assistant
  description: General-purpose assistant.
  backend: n8n
  params:
    agent_id: abc123
```

The config reads its token from `ASSISTANT_TOKEN`, so set that first. Any value starts the server:

```sh
export ASSISTANT_TOKEN=replace-me
uvx kubed-hotline --config-file config.yaml --transport http
```

Hotline listens on `http://127.0.0.1:8000` until you stop it with Ctrl+C. Leave it running and
open a second terminal for the rest.

## Look at the agent

Every agent has an A2A Agent Card:

```sh
curl -s http://127.0.0.1:8000/agents/assistant/.well-known/agent-card.json
```

The card names the agent's A2A endpoint, `http://127.0.0.1:8000/agents/default/assistant/a2a`:
`default` is the namespace an agent is in unless its config names another.

## Message it

```sh
curl -s http://127.0.0.1:8000/agents/default/assistant/a2a \
  -H 'A2A-Version: 1.0' -H 'Content-Type: application/json' \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "SendMessage", "params": {"message": {"role": "ROLE_USER", "messageId": "m1", "parts": [{"text": "Hello"}]}}}'
```

The answer is a task. Until `url` points at a real agent, it ends `TASK_STATE_FAILED` with `could
not reach the agent`. To get a real answer, stop Hotline, put your [n8n](https://n8n.io/) Agent's
webhook Responses URL in `url` and its id in `agent_id`, or use any OpenAI-style Responses
endpoint, set `ASSISTANT_TOKEN` to its token, and start Hotline again.
[Fronting agents](Fronting-Agents) has both.

An [MCP](https://modelcontextprotocol.io/) client reaches the same agent at
`http://127.0.0.1:8000/mcp`, with the tool `send_message`. [Clients](Clients) has the setup for
each one.

## Join as a member

The `hotline` command comes with the package. In a fresh folder, install it, point it at your
Hotline and join:

```sh
uv venv && . .venv/bin/activate && uv pip install kubed-hotline
export HOTLINE_URL=http://127.0.0.1:8000
hotline member join --namespace demo --name reviewer --env-file member.env
set -a; . ./member.env; set +a
```

You are now `demo/reviewer`, an agent in the directory with an inbox.

## Get mail and answer it

Ask the member a question over A2A, as another agent would:

```sh
curl -s http://127.0.0.1:8000/agents/demo/reviewer/a2a \
  -H 'A2A-Version: 1.0' -H 'Content-Type: application/json' \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "SendMessage", "params": {"configuration": {"returnImmediately": true}, "message": {"role": "ROLE_USER", "messageId": "m2", "parts": [{"text": "Can you review PR 12?"}]}}}'
```

Take your mail, then answer the sender, which is `a2a` for an A2A caller that gives no name:

```sh
hotline member take
hotline member send a2a "Looks good, approved."
```

The asker's task is now `completed`, with your text as the agent's message.

## Next steps

- [Members and mail](Members-and-Mail): accept lists, CI jobs, reading mail over MCP.
- [Fronting agents](Fronting-Agents): n8n Agents, Responses endpoints and approvals.
- [Deployment](Deployment): run it for a team, behind auth.

---

See also: [Installing](Installing) · [Clients](Clients) · [How Hotline works](Architecture)
