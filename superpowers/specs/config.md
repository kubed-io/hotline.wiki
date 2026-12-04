# Config

The config file, its sections, the env vars and flags that override it, and the CLI. Loading,
precedence (flag > env > file > default) and the schema machinery are `kubed-mcp`'s `load_config`.

## Use cases

- An operator lists two agents in `config.yaml`, keeps their tokens in env vars, and a typo in a key
  stops the boot with the key named.
- A developer runs `hotline schema` to get the JSON Schema an editor validates the file with.

## Loading

**CFG-1.** *(proposed)* Every Hotline section sets `extra="forbid"` and `hide_input_in_errors=True`:
an unknown key fails the boot, and a rejected value is never echoed into the error.

**CFG-2.** *(proposed)* A credential field takes a `SecretStr` or an env reference `{env: NAME}`,
resolved at load from the process environment. A reference to a variable that is unset or empty
fails the load, naming the variable; so does an empty literal token. Neither the value nor the
variable's content is logged.

**CFG-3.** *(proposed)* Every URL field of a backend entry (`url`, `approvals_url`,
`conversations_url`, `card_url`) and a wake webhook's `url` is an `http://` or `https://` URL with
a host, checked after its placeholders are filled (CFG-16). One with userinfo
(`user:pass@host`), no scheme, or another scheme fails the load: credentials go in `auth`.

## Sections

**CFG-4.** *(proposed)* The config is composed of `kubed-mcp`'s built-in sections (`serving`,
`telemetry`, `delivery`, `store`), the tasks component's `tasks`, and Hotline's `hub`, `a2a`,
`members`, `backends` and `agents`. Each of Hotline's sections is taken by the component that reads
it (`kubed-mcp` CMP-2), which is how it joins the config. Hotline declares no `redis` section and no
store backend switch: `store.url` picks the backend (`kubed-mcp` STO-2).

**CFG-5.** *(proposed)* Hotline raises `tasks.concurrency`'s default to `20` by subclassing the
tasks section under its own key, restating the field's `env` and `arg`:

```python
@config("tasks")
class HotlineTasks(TasksSettings):
    concurrency: int = Field(20, env="TASKS_CONCURRENCY", arg="--tasks-concurrency")
```

**CFG-6.** *(proposed)* `hub` (`HubSettings`):

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `task_ttl` | `int`, seconds, `> 0` | `86400` | `HUB_TASK_TTL` | `--hub-task-ttl` |
| `context_ttl` | `int`, seconds, `> 0` | `604800` | `HUB_CONTEXT_TTL` | `--hub-context-ttl` |
| `poll_interval` | `float`, seconds, `> 0` | `1.0` | `HUB_POLL_INTERVAL` | `--hub-poll-interval` |
| `default_wait` | `float`, seconds, `>= 0` | `30.0` | `HUB_DEFAULT_WAIT` | `--hub-default-wait` |
| `max_wait` | `float`, seconds, `>= default_wait` | `90.0` | `HUB_MAX_WAIT` | `--hub-max-wait` |

**CFG-7.** *(proposed)* `a2a` (`A2ASettings`):

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `enabled` | `bool` | `true` | `A2A_ENABLED` | `--a2a-enabled` |
| `public_url` | `str \| None` | `None`: the request's base URL | `A2A_PUBLIC_URL` | `--a2a-public-url` |
| `default_agent` | `str \| None` | `None`: the sole agent when exactly one is configured | `A2A_DEFAULT_AGENT` | `--a2a-default-agent` |

`default_agent` is an address, a bare name being in `default` (MAIL-2); one that names no
configured agent fails the load.

**CFG-13.** *(proposed)* `members` (`MembersSettings`):

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `ttl` | `int`, seconds, `> 0` | `300` | `MEMBERS_TTL` | `--members-ttl` |
| `join_ttl` | `int`, seconds, `> 0` | `3600` | `MEMBERS_JOIN_TTL` | `--members-join-ttl` |
| `undelivered_ttl` | `int`, seconds, `> 0`, `< hub.task_ttl` | `43200` | `MEMBERS_UNDELIVERED_TTL` | `--members-undelivered-ttl` |
| `bus_ingress` | `bool` | `true` | `MEMBERS_BUS_INGRESS` | `--members-bus-ingress` |
| `namespaces` | list of namespace entries | `[]` | `MEMBERS_NAMESPACES` (JSON) | `--members-namespaces` |

A namespace entry is `{name, mailbox: "registered" | "open" = "registered", wake: {stuck_after:
int seconds > 0 = 900, max_attempts: int > 0 = 5, webhook: {url, auth, timeout} | None = None}}`;
`webhook.url` and `auth` follow CFG-2 and CFG-3. A namespace not listed has the defaults. Two
entries with one name fail the load.

**CFG-14.** *(proposed)* `a2a` also has `push_hosts`, a list of host names (default `[]`, env
`A2A_PUSH_HOSTS`, arg `--a2a-push-hosts`) that push webhooks may point at (A2A-17).

## Backends and agents

**CFG-15.** *(proposed)* `backends` is a list of named connections, also settable as JSON in
`HOTLINE_BACKENDS` or `--backends`. Default `[]`. An entry's `kind` names an installed backend
(BCK-20), and the entry is validated as that backend's own model (BCK-22), so each kind has its own
fields and the config's JSON Schema describes every installed kind. A `kind` no installed backend
has fails the load. Every entry has a `name` (a slug, unique among backends) and `kind`. Its URL
fields may hold placeholders (CFG-16), so one entry serves many agents:

```yaml
backends:
- name: n8n
  kind: openai_responses
  url: https://agents.example.com/agent-webhook/{agent_id}/responses
  approvals_url: https://agents.example.com/agent-webhook/{agent_id}/approvals
  auth: {type: bearer, token: {env: N8N_WEBHOOK_TOKEN}}
  continuity: conversation
- name: kagent
  kind: a2a
  card_url: https://gateway.example.com/kagent/agents/{namespace}/{name}/.well-known/agent-card.json
agents:
- name: assistant
  description: Answers questions about the team's services.
  backend: n8n
  params: {agent_id: abc123}
- namespace: kagent
  name: foo
  description: Runs cluster checks.
  backend: kagent
```

A backend reached over HTTP (`HttpBackendConfig`) has:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `url` | URL | required | The agent's endpoint |
| `auth` | `{type: none \| bearer \| header, header: str, token}` | `{type: none}` | `header` defaults to `Authorization`; `token` per CFG-2, required unless `none` |
| `timeout` | `float`, seconds, `> 0` | `300` | Per outbound HTTP exchange |

An `openai_responses` backend adds the following; `model` and `body` may also be set on an agent
entry, which wins:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `continuity` | `previous_response_id \| conversation` | `previous_response_id` | BCK-4 |
| `approvals_url` | URL `\| None` | `None` | BCK-9 |
| `conversations_url` | URL `\| None` | `None` | BCK-4: where a first turn makes a conversation (OpenAI's `/v1/conversations`); n8n needs none |
| `model` | `str \| None` | `None` | Sent when set |
| `body` | `dict` | `{}` | Merged into every request body (BCK-3) |
| `stream` | `bool` | `false` | Consume SSE (BCK-5) |

An `a2a` backend has no `url`; it has `auth` and `timeout` as above, and:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `card_url` | URL | required | The agent's card, or a base URL it is found under (BCK-24) |
| `card_ttl` | `int`, seconds, `> 0` | `3600` | How long a card read is used before it is read again (BCK-24) |
| `headers` | map of `str` to `str` | `{}` | Sent on every request (BCK-25) |

**CFG-16.** *(proposed)* A placeholder is `{key}`, allowed only in the URL fields a backend kind
lists as its `url_fields` (BCK-22). It is filled from the agent's `params`, then from
`{name}` and `{namespace}`, the agent's own. A placeholder with no value, or a `params` key no
placeholder uses, fails the load naming the agent and the key. The filled URL is checked by CFG-3.

**CFG-8.** *(proposed)* `agents` is a list of entries, also settable as JSON in `HOTLINE_AGENTS`
or `--agents`. Default `[]`. An entry names its `backend` (a `backends` entry's `name`; an unknown
one fails the load) and carries what makes it this agent rather than the backend's: its card
fields, its `params`, and the per-agent settings its backend's kind allows (BCK-22's
`agent_fields`, such as `model` and `body` for `openai_responses`). A field its kind doesn't list
fails the load naming the field; the schema shows each kind's `agent_fields` on agents.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `namespace` | slug | `default` | The address's namespace (MAIL-1) |
| `name` | slug `^[a-z0-9]([a-z0-9-]{0,62}[a-z0-9])?$` | required | Unique within its namespace (CFG-9) |
| `title` | `str` | `name` | Display name |
| `description` | `str` | required | Routing description for callers and models |
| `enabled` | `bool` | `true` | A disabled agent is listed `offline` and refuses messages |
| `backend` | a `backends` entry's name | required | Which connection carries this agent |
| `params` | map of `str` to `str` | `{}` | Values for the backend's placeholders (CFG-16) |
| `skills` | list of `{id, name, description, tags}` | `[]` | A2A skills (DOM-2) |

**CFG-9.** *(proposed)* Two agents with the same `namespace` and `name`, or two backends with the
same `name`, fail the load, naming the name.

## The CLI

The CLI is `kubed-mcp`'s `Cli("hotline", build=…, sections=…, components=…)` (its CLI area,
CLI-1 to CLI-8), with the script entry `hotline = "kubed.hotline.main:cli"`. Until that ships,
`kubed/hotline/upstream/cli.py` stands in for it with the same call shape. CFG-10 to CFG-12 hold
either way. With it, the log level moves from `serving.log_level` to `logging.level` (still
`LOG_LEVEL`, its LOG area).

**CFG-10.** *(proposed)* `hotline [serve] [flags]` serves; `serve` is the default subcommand, so
`hotline --port 9000` and `hotline serve --port 9000` are the same.

**CFG-11.** *(proposed)* `hotline schema` prints the composed config JSON Schema. The repo commits
it as `config.schema.json`, and a test fails when the committed file differs from the output.

**CFG-12.** *(proposed)* A config error exits with code `2` and prints the load's message to
stderr, each line prefixed `hotline: `, with no traceback and no rejected value (`kubed-mcp`
CLI-7). The repo ships `examples/config.yaml`, which loads without error.
