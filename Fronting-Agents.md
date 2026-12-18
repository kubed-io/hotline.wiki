# Fronting agents

Put an agent behind Hotline and every [A2A][] client and [MCP][] client can reach it. This page
covers an [n8n][] Agent, an OpenAI-style [Responses API][] endpoint, a backend you write, and how
callers answer an agent's approvals. Each agent you list gets an A2A Agent Card, a row in the
directory, and an address the MCP tool `send_message` takes.

A config has two lists. `backends` are connections, and `agents` each name one. A backend entry
serves every agent that names it: a `{key}` in its URL is filled from the agent's `params`, then
from the agent's name and namespace. [Configuration](Configuration) has every field, and
[`examples/config.yaml`][example-config] has one of each kind below.

One backend kind is built in, `openai_responses`, which covers the first two sections. A kind
that you add comes from an installed package: see [A backend of your own](#a-backend-of-your-own).

## An n8n Agent

Hotline reaches an n8n standalone Agent through the `openai_responses` backend, over the Agent's
webhook channel. Each agent names its n8n Agent's id in `params`:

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

Replace the URLs with your n8n's, `abc123` with your Agent's id, and set `ASSISTANT_TOKEN` to its
token. Three settings are specific to n8n:

- `continuity: conversation`. n8n ignores `previous_response_id` and continues a chat by
  `conversation`.
- No `stream`, `background` or cancel. n8n serves none of them, so leave them unset.
- `approvals_url`, the address Hotline answers the Agent's approvals at: see
  [Approvals](#approvals).

The agent then shows up in `a2a://agents/_index.md`, in `GET /agents` and as an A2A Agent Card.
[Getting started](Getting-Started) runs this config end to end.

## An OpenAI-style Responses endpoint

The same backend kind speaks to OpenAI itself, to a gateway, and to [LiteLLM][]: any server that
takes `POST /v1/responses`. The differences are fields of the backend or the agent:

```yaml
backends:
- name: openai
  kind: openai_responses
  url: https://api.example.com/v1/responses?key={key}
  conversations_url: https://api.example.com/v1/conversations?key={key}
  continuity: conversation
  auth:
    type: bearer
    token:
      env: OPENAI_API_KEY
agents:
- name: researcher
  description: Research agent that answers with sources.
  backend: openai
  params:
    key:
      env: RESEARCHER_KEY
  model: gpt-5
  body:
    instructions: Answer with sources.
```

Set `OPENAI_API_KEY` and `RESEARCHER_KEY` first, since the config reads both. Then:

- `conversations_url` is for providers that never open a conversation themselves. Hotline makes
  one on a context's first turn and sends its id on every turn after. n8n needs none. To keep
  history by response instead, set `continuity: previous_response_id`.
- `model` is sent with each request, and `body` is merged into the request body. Hotline's own
  keys (`input`, the conversation, `stream`) win over `body`.
- A credential that an endpoint takes in the query string is a placeholder too. The agent's
  `params` gives it through `{env: NAME}`, so the secret stays out of the file.

To check a config without starting a server, run `hotline check --config-file config.yaml`: it
loads the file, prints its boot line, and names any variable that is not set.

## Approvals

When an agent asks to run a gated tool, its task stops and waits for the caller. Both n8n Agents
and OpenAI agents with an MCP tool that needs approval work this way, and the caller answers both
the same way.

An MCP caller sees the task waiting for input, and its `status_message` says how to answer:

```text
Waiting for input: call send_message(to='deployer', task_id='tsk_…', inputs={'<id>': true|false}); a reply without inputs accepts them all.
```

Answer with `send_message`, the `task_id` and `inputs`, `true` or `false` for each pending input.
A `message` beside a `false` is the reason. To answer two approvals at once, give both ids:
`inputs={'call-1': true, 'call-2': false}`. Any input you leave out stays pending, and the task
keeps waiting for it. Hotline posts each answer to the agent's `approvals_url` (n8n) or back to
its `url` (OpenAI), and the turn goes on.

An A2A caller sees the same task as `TASK_STATE_INPUT_REQUIRED`, with one data part per pending
input: its `inputId`, `prompt`, `required` and the schema of its value.

Hotline redacts a URL's credentials and the agent's own secrets from every prompt and status
message before a caller reads one.

## A backend of your own

A backend is a Python class, and it is found like Hotline's own: through an entry point in the
`backends.hotline.kubed.io` group. Write a subclass of `kubed.hotline.backends.Backend`, give it
a `kind` and a `config` model, and implement `send`, plus `answer` and `cancel` if the agent asks
for input or can be stopped. In your package's `pyproject.toml`, register it under its kind:

```toml
[project.entry-points."backends.hotline.kubed.io"]
my_agent = "my_package.backend:MyAgentBackend"
```

Install your package beside Hotline, and a backend entry can then say `kind: my_agent`. The entry
name must equal the class's `kind`. Hotline refuses to start, naming the entry, when a class is
not a `Backend`, the names differ, or two packages register one name. A backend keeps no state of
its own: the hub stores the task and where the conversation stands, and hands both to each call.

---

See also: [Configuration](Configuration) (every backend and agent field) ·
[Clients](Clients) (the callers' side) · [How Hotline works](Architecture) (where backends sit) ·
[the backends spec][backends-spec]

[A2A]: https://a2a-protocol.org/
[backends-spec]: https://github.com/kubed-io/hotline/wiki/backends
[example-config]: https://github.com/kubed-io/hotline/blob/main/examples/config.yaml
[LiteLLM]: https://docs.litellm.ai/
[MCP]: https://modelcontextprotocol.io/
[n8n]: https://n8n.io/
[Responses API]: https://platform.openai.com/docs/api-reference/responses
