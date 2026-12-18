# Installing

Run Hotline as a stdio [MCP][] server that your client starts on its own machine, with one client
and the agents you configure. Pick the package manager you already have:

[PyPI][]

```sh
pip install kubed-hotline
hotline
```

[uvx][]

```sh
uvx kubed-hotline
```

[Docker Hub][]

```sh
docker run -i --rm -e HOTLINE_BACKENDS -e HOTLINE_AGENTS -e ASSISTANT_TOKEN kubed/hotline --transport stdio
```

[MCP Registry][] entry: [io.kubed/hotline][registry-entry]

Each one starts the server and waits for a client on stdin. With no settings it fronts no agent, so
[What it needs](#what-it-needs) has a setup to paste first.

To share one Hotline between several sessions, with members and mail, run it over HTTP instead:
see [Deployment](Deployment), or [Getting started](Getting-Started) for a local one.

## What it needs

Two settings, or the hub fronts no agent. Each is a JSON array (or a YAML list):

| Variable | What it is |
|---|---|
| `HOTLINE_BACKENDS` | The connections to remote agents. An entry's `kind` names an installed backend (`openai_responses`) and adds its own fields. |
| `HOTLINE_AGENTS` | The agents the hub fronts. Each names a backend, and its `params` fill that backend's `{key}` placeholders. |

A credential goes through `{env: NAME}`, so the variable it names is set too. Paste these three
lines, then replace the placeholder URL and `abc123` with your agent's real address and id before
you message it:

```sh
export ASSISTANT_TOKEN=replace-me
export HOTLINE_BACKENDS='[{"name":"n8n","kind":"openai_responses","url":"https://agents.example.com/agent-webhook/{agent_id}/responses","continuity":"conversation","auth":{"type":"bearer","token":{"env":"ASSISTANT_TOKEN"}}}]'
export HOTLINE_AGENTS='[{"name":"assistant","description":"General-purpose assistant.","backend":"n8n","params":{"agent_id":"abc123"}}]'
```

Set both variables together: agents without their backend fail the start. A config file does the
same job: pass `--config-file config.yaml` in place of the two variables, in the shape of
[`examples/config.yaml`][example-config]. [Configuration](Configuration) lists every other
setting. You do not need [Redis][]: the memory store is the default, and a stdio server is one
process.

## pip

```sh
pip install kubed-hotline
hotline
```

`hotline` with no command serves MCP on stdio. The package also installs `kubed-hotline`, the same
command under the package's name, and `hotline member` and `hotline hook`, which make a session a
member: see [Members and mail](Members-and-Mail).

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
the client. Each `-e NAME` passes that variable through from your shell. To use a config file,
mount it and name it:

```sh
docker run -i --rm -e ASSISTANT_TOKEN \
  --mount type=bind,source="$PWD/config.yaml",target=/etc/hotline/config.yaml,readonly \
  kubed/hotline --transport stdio --config-file /etc/hotline/config.yaml
```

The flag beats the file's own `transport`.

With no tag, Docker pulls the newest build of `main`, which can be ahead of the last release. To
run a release, add the tag from the [Releases][releases] page: `kubed/hotline:v<version>`.

## Add it to a client

An entry in [Claude Code][]'s `.mcp.json` that starts Hotline with the variables from your shell:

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

Over stdio there is no `Hotline-Agent` header to send, so the caller is `anonymous`. For the
other clients, and for a Hotline reached over HTTP, see [Clients](Clients).

---

See also: [Getting started](Getting-Started) (a local HTTP server and your first message) ·
[Clients](Clients) (setup per client) · [Configuration](Configuration) (every setting) ·
[Deployment](Deployment) (run it for a team)

[Claude Code]: https://code.claude.com/docs/en/overview
[Docker Hub]: https://hub.docker.com/r/kubed/hotline
[example-config]: https://github.com/kubed-io/hotline/blob/main/examples/config.yaml
[MCP]: https://modelcontextprotocol.io/
[MCP Registry]: https://registry.modelcontextprotocol.io/
[PyPI]: https://pypi.org/project/kubed-hotline/
[Redis]: https://redis.io/
[registry-entry]: https://registry.modelcontextprotocol.io/v0.1/servers/io.kubed%2Fhotline/versions/latest
[releases]: https://github.com/kubed-io/hotline/releases
[uvx]: https://docs.astral.sh/uv/guides/tools/
