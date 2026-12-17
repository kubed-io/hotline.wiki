# Installing

PyPI

```sh
pip install kubed-hotline
hotline
```

uvx

```sh
uvx kubed-hotline
```

Docker Hub

```sh
docker run -i --rm -e HOTLINE_BACKENDS -e HOTLINE_AGENTS -e ASSISTANT_TOKEN kubed/hotline --transport stdio
```

MCP Registry · [io.kubed/hotline](https://registry.modelcontextprotocol.io/v0.1/servers/io.kubed%2Fhotline/versions/latest)

Each one starts an MCP server on stdio. It fronts no agent until you set `HOTLINE_BACKENDS` and
`HOTLINE_AGENTS`, and the token their entries read: [What it needs](#what-it-needs) has a setup to
paste.

Hotline runs as a stdio MCP server on your own machine, for one client to reach the agents you
configure. It is `io.kubed/hotline` in the [MCP Registry](https://registry.modelcontextprotocol.io).
A hub that several sessions share, members and mail included, runs over HTTP: see
[Deployment](Deployment).

## What it needs

Two settings, without which the hub fronts no agent. Each is a JSON array (or a YAML list):

| Variable | What it is |
|---|---|
| `HOTLINE_BACKENDS` | The connections to remote agents. An entry's `kind` names an installed backend (`openai_responses`), which adds its own fields. |
| `HOTLINE_AGENTS` | The agents the hub fronts. Each names a backend, and its `params` fill that backend's `{key}` placeholders. |

```sh
export ASSISTANT_TOKEN=replace-me
export HOTLINE_BACKENDS='[{"name":"n8n","kind":"openai_responses","url":"https://agents.example.com/agent-webhook/{agent_id}/responses","continuity":"conversation","auth":{"type":"bearer","token":{"env":"ASSISTANT_TOKEN"}}}]'
export HOTLINE_AGENTS='[{"name":"assistant","description":"General-purpose assistant.","backend":"n8n","params":{"agent_id":"abc123"}}]'
```

A credential goes through `{env: NAME}`, so the variable it names is set too. A config file does
the same job: `--config-file config.yaml` in place of the two variables, with the
[`examples/config.yaml`](https://github.com/kubed-io/hotline/blob/main/examples/config.yaml) shape.
Every other setting is in [Configuration](Configuration). Redis is not needed: the memory store is
the default, and a stdio server is one process.

## pip

```sh
pip install kubed-hotline
hotline
```

`hotline` with no command serves MCP on stdio. The package also installs `kubed-hotline`, the same
command under the package's name. `hotline member` and `hotline hook` are there too: see
[Clients](Clients).

## uvx

```sh
uvx kubed-hotline
```

Nothing to install first. `uvx kubed-hotline@<version>` pins a release.

## Docker

```sh
docker run -i --rm -e HOTLINE_BACKENDS -e HOTLINE_AGENTS -e ASSISTANT_TOKEN \
  kubed/hotline --transport stdio
```

The image serves HTTP by default, so `--transport stdio` switches it, and `-i` keeps stdin open for
the client. Each `-e NAME` passes that variable through from your shell. For a config file, mount
it and name it:

```sh
docker run -i --rm -e ASSISTANT_TOKEN \
  --mount type=bind,source="$PWD/config.yaml",target=/etc/hotline/config.yaml,readonly \
  kubed/hotline --transport stdio --config-file /etc/hotline/config.yaml
```

The flag beats the file's own `transport`.

## A client

A Claude Code `.mcp.json` entry, with the variables from your shell:

```json
{
  "mcpServers": {
    "hotline": {
      "command": "uvx",
      "args": ["kubed-hotline"],
      "env": {
        "HOTLINE_BACKENDS": "${HOTLINE_BACKENDS}",
        "HOTLINE_AGENTS": "${HOTLINE_AGENTS}",
        "ASSISTANT_TOKEN": "${ASSISTANT_TOKEN}"
      }
    }
  }
}
```

Over stdio the caller has no `Hotline-Agent` header to send, so it is `anonymous`.
