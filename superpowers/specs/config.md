# Config

The config file, its sections, the env vars and flags that override it, and the CLI. Loading,
precedence (flag > env > file > default) and the schema machinery are `kubed-mcp`'s `load_config`.

## Use cases

- An operator lists two agents in `config.yaml`, keeps their tokens in env vars, and a typo in a key
  stops the boot with the key named.
- A developer runs `hotline schema` to get the JSON Schema an editor validates the file with.

## Loading

**CFG-1.** Every Hotline section sets `extra="forbid"` and `hide_input_in_errors=True`:
an unknown key fails the boot, and a rejected value is never echoed into the error.

**CFG-2.** A credential field takes a `SecretStr` or an env reference `{env: NAME}`,
resolved at load from the process environment. A reference to a variable that is unset or empty
fails the load, naming the variable; so does a missing or blank token when `auth.type` is not
`none`. Neither the value nor the
variable's content is logged.

**CFG-3.** Every URL field of a backend entry (`url`, `approvals_url`, `conversations_url`,
`card_url`) is an `http://` or `https://` URL with a host, checked after its placeholders are
filled (CFG-16). One with userinfo (`user:pass@host`), no scheme, or another scheme fails the load:
credentials go in `auth`. A wake webhook's `url` is checked the same way (*(to go)*; *(proposed)*:
a `webhook` notifier's `url`, CFG-19).

## Sections

**CFG-4.** The config is composed of `kubed-mcp`'s built-in sections (`server`,
`transport`, `telemetry`, `delivery`, `logging`, `store`, `redis`) and Hotline's `hub`, `a2a`,
`members`, `backends` and `agents` (*(proposed)*: `members` goes, and `auth`, `oidc`, `mail` and
`notifiers` join, CFG-17 to CFG-20). Each of Hotline's sections is taken by the component that reads
it (`kubed-mcp` CMP-2), which is how it joins the config. `store.engine` (`memory` | `redis`) picks
the store's backend, and the `redis` section is its connection (`kubed-mcp` STO-2). Hotline restates
neither.

**CFG-5.** Hotline runs `kubed-mcp`'s tasks component with a concurrency of `20`:
`main.components()` includes Hotline's own `TasksComponent`, which wraps kubed-mcp's with
`concurrency=20` and `execution_ttl=max(900, hub.input_timeout + 300)` (STA-16) inside `register`
and is listed last, so `HotlineVisibility` runs before the header carry. `execution_ttl` is an MCP
task's `ttlMs` (MCP-12). Work takes `Inject[Hub]`, and `Turns` resolves `Docket` per use.
`kubed-mcp`'s tasks component has no config section of its own, so there is nothing to subclass.

**CFG-6.** `hub` (`HubSettings`):

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `task_ttl` | `int`, seconds, `> 0` | `86400` | `HUB_TASK_TTL` | `--hub-task-ttl` |
| `context_ttl` | `int`, seconds, `> 0` | `604800` | `HUB_CONTEXT_TTL` | `--hub-context-ttl` |
| `poll_interval` | `float`, seconds, `> 0` | `1.0` | `HUB_POLL_INTERVAL` | `--hub-poll-interval` |
| `default_wait` | `float`, seconds, `>= 0` | `30.0` | `HUB_DEFAULT_WAIT` | `--hub-default-wait` |
| `max_wait` | `float`, seconds, `>= default_wait` | `90.0` | `HUB_MAX_WAIT` | `--hub-max-wait` |
| `input_timeout` | `int`, seconds, `> 0`, `<= 3000`, `< task_ttl` | `1800` | `HUB_INPUT_TIMEOUT` | `--hub-input-timeout` |

`input_timeout` is how long a task waits in `input_required` for an answer before it fails
(STA-16). It stays under fastmcp-tasks' fixed one-hour input TTL, and under `task_ttl`.

**CFG-7.** `a2a` (`A2ASettings`):

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `enabled` | `bool` | `true` | `A2A_ENABLED` | `--a2a-enabled` |
| `public_url` | `str \| None` | `None`: the request's base URL | `A2A_PUBLIC_URL` | `--a2a-public-url` |
| `default_agent` | `str \| None` | `None`: the sole agent when exactly one is configured | `A2A_DEFAULT_AGENT` | `--a2a-default-agent` |

`default_agent` is an address, a bare name being in `default` (MAIL-2); one that names no
configured agent fails the load.

**CFG-13.** *(to go)* `members` (`MembersSettings`). Built: `ttl`, `join_ttl`, `answer_timeout`,
`record_ttl`, `message_ttl`, the `namespaces` names and a namespace's `mailbox`; the rest is *(proposed)*,
except `bus_ingress`, which is *(not planned)*: outside apps send through A2A over HTTP, never
the bus (MAIL-11):

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `ttl` | `int`, seconds, `> 0` | `300` | `MEMBERS_TTL` | `--members-ttl` |
| `join_ttl` | `int`, seconds, `> 0` | `3600` | `MEMBERS_JOIN_TTL` | `--members-join-ttl` |
| `answer_timeout` | `int`, seconds, `> 0`, `< hub.task_ttl` | `3600` | `MEMBERS_ANSWER_TIMEOUT` | `--members-answer-timeout` |
| `record_ttl` | `int`, seconds, `>= max(ttl, join_ttl)` | `604800` | `MEMBERS_RECORD_TTL` | `--members-record-ttl` |
| `message_ttl` | `int`, seconds, `> 0` | unset: `record_ttl`; at most `record_ttl` | `MEMBERS_MESSAGE_TTL` | `--members-message-ttl` |
| `bus_ingress` *(not planned)* | `bool` | `true` | `MEMBERS_BUS_INGRESS` | `--members-bus-ingress` |
| `namespaces` | list of namespace entries | `[]` | `MEMBERS_NAMESPACES` (JSON) | `--members-namespaces` |

`answer_timeout` is checked on the root, against `hub.task_ttl`: a config whose `hub.task_ttl` is at
or below it does not load. The two are independent: the sender waits `answer_timeout` for an
answer, and the box lives `message_ttl` after its latest message, for an IDE closed for hours;
no message in it is taken once it is `message_ttl` old (kubed-mcp's `max_age`). Built, a namespace entry is
`{name, mailbox: "registered" | "open" = "registered"}`.
The rest of the entry is `{wake: {stuck_after: int seconds > 0 = 900,
max_attempts: int > 0 = 5, webhook: {url, auth, timeout = 10} | None = None}}`; `webhook.url` and
`auth` follow CFG-2 and CFG-3. A namespace not listed has the defaults. Two entries with one name fail the
load.

**CFG-14.** *(proposed)* `a2a` also has `push_hosts`, a list of host names (default `[]`, env
`A2A_PUSH_HOSTS`, arg `--a2a-push-hosts`) that push webhooks may point at (A2A-17).

## Backends and agents

**CFG-15.** `backends` is a list of named connections, also settable as JSON in
`HOTLINE_BACKENDS` or `--backends`. Default `[]`. An entry's `kind` names an installed backend
(BCK-20), and the entry is validated as that backend's own model (BCK-22), so each kind has its own
fields and the config's JSON Schema describes every installed kind. A `kind` no installed backend
has fails the load. Every entry has a `name` (a slug, unique among backends) and `kind`, and
*(proposed)* `queue`, a `bool`, `true` by default, which says whether a second message in a
conversation waits for the tasks before it (BCK-31). Its URL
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

*(proposed)* The `kagent` backend and its agent `kagent/foo` load only once the `a2a` backend ships
(BCK-24, [#24](https://github.com/kubed-io/hotline/issues/24)). Until then, leave both out: a config
with them fails the load.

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
| `metadata` *(proposed)* | `bool` | `true` | Send Hotline's keys in the request's `metadata` (BCK-3) |

*(proposed)* An `a2a` backend (the `kagent` entry above) has no `url`; it has `auth` and `timeout` as above, and:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `card_url` | URL | required | The agent's card, or a base URL it is found under (BCK-24) |
| `card_ttl` | `int`, seconds, `> 0` | `3600` | How long a card read is used before it is read again (BCK-24) |
| `headers` | map of `str` to `str` | `{}` | Sent on every request (BCK-25) |

**CFG-16.** A placeholder is `{key}`, allowed only in the URL fields a backend kind
lists as its `url_fields` (BCK-22). It is filled from the agent's `params`, then from
`{name}` and `{namespace}`, the agent's own. A placeholder with no value, or a `params` key no
placeholder uses, fails the load naming the agent and the key. The filled URL is checked by CFG-3.
A `params` value is a string or `{env: NAME}`, which is resolved as CFG-2's tokens are: a
`SecretStr`, redacted wherever the agent's secrets are. Any credential in `params`, such as a
query `token` or `sig`, must go through `{env: NAME}`. The HTTP client's request log, which
quotes the whole URL, is held at `WARNING` whatever `logging.level` and `logging.levels` say.

**CFG-8.** `agents` is a list of entries, also settable as JSON in `HOTLINE_AGENTS`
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
| `params` | map of `str` to `str` or `{env: NAME}` | `{}` | Values for the backend's placeholders (CFG-16) |
| `skills` | list of `{id, name, description, tags}` | `[]` | A2A skills (DOM-2) |
| `tenants` | list of slugs, at least one | every tenant | The tenants the agent is in (TNT-5); `[]` fails the load |
| `accepts` | string, a selection (MCP-23) | every caller | Who may send to the agent (TNT-12); at most 4096 characters, no alias |

**CFG-9.** Two agents with the same `namespace` and `name`, or two backends with the
same `name`, fail the load, naming the name.

Mismatch: the code also fails the load for an agent named `join` or `leave` (`an agent is never
named join or leave: those are Hotline's tools`). That goes with the two tools (MCP-38).

**CFG-17.** *(proposed)* `auth` has `token`, the server token (a credential, CFG-2), unset by
default. `oidc` has `issuer`, `audience`, `jwks_uri`, `roles` (a list) and `roles_claim` (a dotted
path into the JWT's claims), all unset by default (AUTH-1). The sections are `kubed-mcp`'s, which its
two sign-in components bring. `issuer`, `audience` and `jwks_uri` are set together or not at all,
else the load fails naming the missing fields. Each section works without the other.

**CFG-18.** *(proposed)* A `label:` item in an `accepts` (CFG-8) fails the load, naming the agent:
nothing carries labels once members go (MCP-23).

**CFG-19.** *(proposed)* `notifiers` is a list of entries, also settable as JSON. Default `[]`.
Each entry has `kind` (a notifier's entry-point name, MAIL-38; an unknown one fails the load),
`addresses` (a selection, MAIL-41), `listener` (the subject or user name that reads the names it
covers, MAIL-26) and its kind's own fields: `url`, `auth` and `timeout` (10 seconds) for `webhook`,
the one kind Hotline ships. `listener` is required when `oidc.issuer` is set. Without OIDC every caller is one subject, and
it is left out. A `url` follows CFG-2 and CFG-3.

```yaml
notifiers:
- kind: webhook
  addresses: web/*
  listener: ci-runner
  url: https://ci.example.com/hooks/agent-mail
  auth:
    type: bearer
    token:
      env: NOTIFY_TOKEN
```

**CFG-20.** *(proposed)* `mail` has `answer_timeout` (seconds, `> 0`, `< hub.task_ttl`, default
`3600`, MAIL-27) and `inbox_ttl` (seconds, `> 0`, default `604800`, MAIL-27).

## The CLI

The CLI is `kubed-mcp`'s `Cli("hotline", build=…, components=…)` (its CLI area, CLI-1 to CLI-8),
with the script entry `hotline = "kubed.hotline.main:cli"`. `--version` reads the `hotline` script's
distribution, and `hotline check` loads the config and prints the boot line without serving. The log
level is `logging.level` (`LOG_LEVEL`, its LOG area).

**CFG-10.** `hotline [serve] [flags]` serves; `serve` is the default subcommand, so
`hotline --port 9000` and `hotline serve --port 9000` are the same.

**CFG-11.** `hotline schema` prints the composed config's JSON Schema. The repo commits it as
`generated/config.schema.json`, beside the OpenAPI document `generated/openapi.yaml`.
`python -m kubed.mcp.generate kubed.hotline.main:create_app --write` writes both, and a test runs it
with `--check`, failing when either is stale. A change to a route or to the config regenerates them
in the same pull request.

**CFG-12.** A config error exits with code `2` and prints the load's whole message to stderr, with
no traceback and no rejected value. Only its first line is prefixed `hotline: `; the lines after it
are the indented `<path> (<source>): <message>` entries (`kubed-mcp` CLI-7). The repo ships
`examples/config.yaml`, which loads without error.
