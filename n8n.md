# n8n

n8n works with Hotline in two directions.

## n8n agents as Hotline agents

Hotline reaches an n8n standalone Agent through the `openai_responses` backend, over the Agent's
webhook channel. One backend serves every agent; each agent names its id in `params`:

```yaml
backends:
- name: n8n
  kind: openai_responses
  url: https://agents.example.com/agent-webhook/{agent_id}/responses
  approvals_url: https://agents.example.com/agent-webhook/{agent_id}/approvals
  continuity: conversation
  auth:
    type: bearer
    token: {env: ASSISTANT_TOKEN}
agents:
- name: assistant
  backend: n8n
  params: {agent_id: abc123}
```

- `continuity: conversation`: n8n drops `previous_response_id` and continues by `conversation`.
- n8n serves no stream, background or cancel, so those stay unset.
- An approval an Agent asks for comes back to the caller as an input to answer with
  `send_message` and `decision`; Hotline posts the answer to n8n's approval URL.

The agent then appears in `a2a://agents`, `GET /agents` and as an A2A Agent Card. Details are in
[Architecture](Architecture) and the Specification's backends page.

## n8n calling Hotline

n8n's MCP Client Tool node (on an AI Agent) takes the endpoint `https://hotline.example.com/mcp`
with the Streamable HTTP transport and a header credential. Set `Hotline-Agent` to name the
workflow's agent.

The node calls tools and never reads resources, so also set `Hotline-Resources: off` (or add
`?resources=off` to the URL). The node is then shown `list_resources` and `read_resource` beside
`send_message`, and reads `a2a://agents/_index.md` and `a2a://tasks/{task_id}?wait=30` through
them. Without it the node has `send_message` alone and can't follow a task still working. Using
the node against Hotline is not tested yet.

## Next

Not built yet: the `a2a` backend kind for remote A2A peers, and waking a backend on mail.
