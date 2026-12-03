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
resolved at load. Neither the value nor the variable's content is logged.

**CFG-3.** *(proposed)* A URL with userinfo (`user:pass@host`) in an agent's `url` or
`approvals_url` fails the load: credentials go in `auth`.

## Sections

**CFG-4.** *(proposed)* The config is composed of `kubed-mcp`'s built-in sections (`serving`,
`telemetry`, `delivery`, `store`), the tasks component's `tasks`, and Hotline's `hub`, `a2a` and
`agents`. Hotline declares no `redis` section and no store backend switch: `store.url` picks the
backend (`kubed-mcp` STO-2).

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

A `default_agent` that names no configured agent fails the load.

## Agents

**CFG-8.** *(proposed)* `agents` is a list of `AgentConfig`, also settable as JSON in
`HOTLINE_AGENTS` or `--agents`. Default `[]`. Each entry:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `name` | slug `^[a-z0-9]([a-z0-9-]{0,62}[a-z0-9])?$` | required | Unique across the list |
| `title` | `str` | `name` | Display name |
| `description` | `str` | required | Routing description for callers and models |
| `enabled` | `bool` | `true` | A disabled agent is listed `offline` and refuses messages |
| `kind` | `Literal["openai_responses"]` | required | The adapter (more kinds later) |
| `url` | URL | required | The backend endpoint |
| `continuity` | `previous_response_id \| conversation` | `previous_response_id` | BCK-4 |
| `approvals_url` | URL `\| None` | `None` | BCK-9 |
| `auth` | `{type: none \| bearer \| header, header: str, token}` | `{type: none}` | `header` defaults to `Authorization`; `token` per CFG-2, required unless `none` |
| `model` | `str \| None` | `None` | Sent when set |
| `body` | `dict` | `{}` | Merged into every request body (BCK-3) |
| `stream` | `bool` | `false` | Consume SSE (BCK-5) |
| `timeout` | `float`, seconds, `> 0` | `300` | Per outbound HTTP exchange |
| `skills` | list of `{id, name, description, tags}` | `[]` | A2A skills (DOM-2) |

**CFG-9.** *(proposed)* Two agents with the same `name` fail the load, naming the name.

## The CLI

The CLI becomes `kubed-mcp`'s `Cli("hotline", build=…, sections=…, components=…)` (its CLI area,
CLI-1 to CLI-8) once that ships, with the script entry `hotline = "kubed.hotline.main:cli"`;
Hotline's own argument parsing goes then. CFG-10 to CFG-12 hold either way. With it, the log level
moves from `serving.log_level` to `logging.level` (still `LOG_LEVEL`, its LOG area).

**CFG-10.** *(proposed)* `hotline [serve] [flags]` serves; `serve` is the default subcommand, so
`hotline --port 9000` and `hotline serve --port 9000` are the same.

**CFG-11.** *(proposed)* `hotline schema` prints the composed config JSON Schema. The repo commits
it as `config.schema.json`, and a test fails when the committed file differs from the output.

**CFG-12.** *(proposed)* A config error exits with code `2` and one `hotline:`-prefixed line on stderr naming every problem (joined with `; `), and no traceback. The repo ships `examples/config.yaml`, which loads without error.
