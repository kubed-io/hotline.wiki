# Fronting agents

How to put an agent behind Hotline: an [n8n](https://n8n.io/) Agent, an OpenAI-style
[Responses API](https://platform.openai.com/docs/api-reference/responses) endpoint, or a backend
of your own. Every agent you list gets an [A2A](https://a2a-protocol.org/) Agent Card, a row in
the directory and an address that the [MCP](https://modelcontextprotocol.io/) tool `send_message`
takes.

A config names backends, the connections, and agents, each of which names a backend. One backend
entry serves every agent that names it: a `{key}` in its URL is filled from the agent's `params`,
then from its name and namespace. Every field is in [Configuration](Configuration), and
[`examples/config.yaml`](https://github.com/kubed-io/hotline/blob/main/examples/config.yaml) has
one of each.

## An n8n Agent

Hotline reaches an n8n standalone Agent through the `openai_responses` backend, over the Agent's
webhook channel. Each agent names its Agent's id in `params`:

```yaml
backends:
- name: n8n
  kind: openai_responses
  url: https://agents.example.com/agent-webhook/{agent_id}/responses
  approvals_url: https://agents.example.com/agent-webhook/{agent_id}/approvals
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

- `continuity: conversation`: n8n ignores `previous_response_id` and continues by `conversation`.
- n8n serves no stream, background or cancel, so leave those unset.
- `approvals_url` is where Hotline answers the Agent's approvals: see [Approvals](#approvals).

The agent then appears in `a2a://agents/_index.md`, in `GET /agents` and as an A2A Agent Card.

## An OpenAI-style Responses endpoint

<!-- Writer B: OpenAI itself (conversations_url, continuity), a gateway or LiteLLM, model and body,
a credential in the query through params and {env:}. Source: examples/config.yaml's openai backend
and researcher agent, spec backends.md (BCK-3, BCK-4). -->

## Approvals

An approval an n8n Agent asks for comes back to the caller as a task waiting for input. Its
`status_message` says how to answer:

```text
Waiting for input: call send_message(to='deployer', task_id='tsk_…', inputs={'<id>': true|false}); a reply without inputs accepts them all.
```

Answer with `send_message`, the `task_id` and `inputs`, `true` or `false` per input; a `message`
beside a `false` is the reason. Hotline posts the answers to the agent's `approvals_url`, and the
turn goes on.

<!-- Writer B: two approvals in one answer, an OpenAI MCP tool approval (BCK-10), what an A2A
caller sees (input-required). Source: spec backends.md BCK-9, BCK-10; tests/test_mcp_tasks_e2e.py. -->

## A backend of your own

<!-- Writer B: a Backend subclass, its kind, the entry-point group backends.hotline.kubed.io in the
package's pyproject.toml, installed beside Hotline. Source: spec backends.md BCK-20, BCK-21. -->

---

See also: [Configuration](Configuration) · [Clients](Clients) · [How Hotline works](Architecture) ·
[the backends spec](https://github.com/kubed-io/hotline/wiki/backends)
