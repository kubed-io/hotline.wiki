> **History.** Planned 2026-12-03 from the spec; nothing built yet.

# Config and CLI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Hotline loads one composed config (file, env, flags) through `kubed-mcp` 0.8, with its own `hub`, `a2a` and `agents` sections, and the `hotline` CLI serves it, prints its schema, and fails a bad config in one line.

**Architecture:** `kubed/hotline/config.py` declares Hotline's sections as `@config` pydantic models and wraps `kubed-mcp`'s `load_config` and `config_schema`; `main.py` splits a `serve | schema` word off argv (mcp-kb's `split_command`) and hands every other token to the loader; `create_app` builds `QuickMCP` from the loaded config. The image stops baking serving env, so the defaults live in the `serving` subclass.

**Tech Stack:** Python 3.11+, `kubed-mcp` 0.8 (`config`, `Field`, `load_config`, `config_schema`, `ServingSettings`, `LoadedConfig`, `QuickMCP`), pydantic 2, pytest.

**Spec:** `wiki/superpowers/specs/package.md` (PKG-6, PKG-7, PKG-10) and `wiki/superpowers/specs/config.md` (CFG-1 to CFG-4, CFG-6 to CFG-12). Reasoning: `wiki/superpowers/plans/2026-12-03-hotline-design.md` §3 and §10 (sub-issue 1).

**Not in this plan.** CFG-5 (`HotlineTasks`) and the `store` and `tasks` sections are `kubed-mcp`'s and arrive with quick-mcp Epic 8's release (kubed-io/quick-mcp#109), which is not out. Until then the composed config has neither, a `store:` key fails the load like any unknown key, and CFG-4 keeps its *(proposed)* mark. Sub-issue 2 moves the dependency to that release (PKG-5). Task 4's own argument parsing is temporary: when quick-mcp#123 ships `kubed-mcp`'s `Cli`, `main.py` becomes `cli = Cli("hotline", …)` and the parsing goes; keep it small and don't build on it.

## Global Constraints

- `kubed-mcp>=0.8.0,<0.9` in `[project].dependencies`, and `kubed-mcp[telemetry]` in the same range in the `telemetry` extra.
- Python 3.11 floor: no 3.12+ syntax. `ruff check .` clean at 88 columns.
- `kubed/` stays a PEP 420 namespace; this plan adds modules, no subpackages.
- FastMCP and `kubed-mcp` names come from `kubed.mcp`. pydantic is imported directly and so declared.
- Every Hotline model: `model_config = ConfigDict(extra="forbid", hide_input_in_errors=True)`.
- A Hotline validator's message never quotes the value: `kubed-mcp` keeps a server's own validator text as written (`_load` docstring).
- The `hotline:`-prefixed config error is one line, exit code `2` (mcp-kb's code).
- Public repo: `example.com` hosts only; no hostnames or personal names.
- `CHANGELOG.md`: only `[Unreleased]`.
- Names shared with `2026-12-03-responses-adapter` (its `BackendAgent` and `BackendAuth` protocols read them; keep them exactly): `AgentConfig.name`, `.title` (a `str` after load), `.kind`, `.url` (`str`), `.continuity` (`"previous_response_id" | "conversation"`), `.approvals_url` (`str | None`), `.auth.type` (`"none" | "bearer" | "header"`), `.auth.header`, `.auth.token` (`SecretStr | None` after load), `.model`, `.body`, `.stream`, `.timeout` (`float`).

## Review Focus

1. A `{env: NAME}` token whose variable is set but empty: the load fails naming `NAME`, rather than sending `Bearer ` with nothing after it. (Task 3)
2. `HOTLINE_AGENTS` holding invalid JSON: `hotline` exits 2 with one line naming `HOTLINE_AGENTS`, no traceback. (Task 4)
3. `hotline --help` while `CONFIG_FILE` names a missing file: help prints and exits 0, since Package CI runs `hotline --help` on a bare install. (Task 4)
4. An agent `url` with no scheme (`agents.example.com/responses`) or a non-HTTP one (`ftp://…`): the load fails naming `agents[0].url`. (Task 3)
5. A `config.yaml` copied from the design, with a `store:` section: the load fails naming `store` until the Epic 8 release. (Task 2)

---

### Task 1: Packaging on kubed-mcp 0.8 and an image with no serving env (PKG-6, PKG-7, PKG-10)

**Files:**
- Modify: `pyproject.toml` (`[project].dependencies`, `[project.optional-dependencies].telemetry`)
- Modify: `Dockerfile` (delete the `ENV TRANSPORT=http HOST=0.0.0.0 PORT=8000` instruction; keep `EXPOSE 8000`)
- Modify: `AGENTS.md` (one bullet under **Learned invariants**)
- Test: `tests/test_packaging.py`

**Interfaces:**
- Consumes: nothing.
- Produces: the dependency set later tasks import: `kubed-mcp>=0.8.0,<0.9`, `pydantic>=2.12`, `httpx2>=2.10`, `anyio>=4.9` (the backends plan imports `httpx2` and `anyio`; this plan owns the dependency list so the two plans never edit the same hunk).

- [ ] **Step 1: Write the failing tests**

```python
from packaging.requirements import Requirement
from packaging.specifiers import SpecifierSet


def _project() -> dict:
    return tomllib.loads(PYPROJECT.read_text(encoding="utf-8"))["project"]


def _named(deps: list[str], name: str) -> Requirement:
    return next(r for r in map(Requirement, deps) if r.name == name)


def test_kubed_mcp_is_0_8_and_the_telemetry_extra_pins_it_the_same() -> None:
    project = _project()
    base = _named(project["dependencies"], "kubed-mcp")
    extra = _named(project["optional-dependencies"]["telemetry"], "kubed-mcp")
    assert base.specifier == SpecifierSet(">=0.8.0,<0.9")
    assert "telemetry" in extra.extras
    assert extra.specifier == base.specifier, "the telemetry extra must pin kubed-mcp as the dependency does"


def test_direct_imports_are_declared() -> None:
    names = {Requirement(d).name for d in _project()["dependencies"]}
    assert {"httpx2", "pydantic", "anyio", "starlette"} <= names


def test_the_image_sets_no_serving_env() -> None:
    """Env beats a mounted config.yaml, so a baked default would shadow the file."""
    text = DOCKERFILE.read_text(encoding="utf-8")
    assert not re.search(r"\b(TRANSPORT|HOST|PORT)=", text)
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_packaging.py -v`
Expected: the three new tests FAIL (range is `>=0.6.0,<0.7`; `httpx2`, `pydantic`, `anyio` undeclared; `ENV TRANSPORT=http` present).

- [ ] **Step 3: Edit `pyproject.toml` and `Dockerfile`**

`dependencies`: `kubed-mcp>=0.8.0,<0.9`, keep `starlette>=0.48`, add `pydantic>=2.12`, `httpx2>=2.10` and `anyio>=4.9`, each with the repo's one-line "imported directly" comment (`httpx2` and `anyio`: the backends call them; `httpx2` is the client FastMCP's MCP SDK already requires, so no second HTTP client is installed). `telemetry = ["kubed-mcp[telemetry]>=0.8.0,<0.9"]`. In `Dockerfile` delete the three-line `ENV` instruction before `EXPOSE`. `main.py`'s argparse defaults still serve `http` on `0.0.0.0` until Task 4 hands serving to the config. Add to `AGENTS.md` **Learned invariants**: "The image sets no `TRANSPORT`, `HOST` or `PORT`; serving defaults live in `config.py`'s `HotlineServing`."

- [ ] **Step 4: Reinstall and run the whole suite**

Run: `pip install -e ".[test]" && ruff check . && pytest`
Expected: PASS (the bootstrap server runs unchanged on `kubed-mcp` 0.8).

- [ ] **Step 5: Commit**

```bash
git add pyproject.toml Dockerfile AGENTS.md tests/test_packaging.py
git commit -m "build: kubed-mcp 0.8, declare httpx2/pydantic/anyio, drop the image's serving env"
```

---

### Task 2: Serving, `hub` and `a2a` sections, `load` and `schema` (CFG-1, CFG-6, CFG-7 fields, CFG-12 one line)

**Files:**
- Create: `kubed/hotline/config.py`
- Test: `tests/test_config.py`

**Interfaces:**
- Consumes: `kubed.mcp`: `config`, `Field` (imported `as Item`), `ServingSettings`, `LoadedConfig`, `load_config(*, sections, argv, environ)`, `config_schema(*sections)`.
- Produces:
  - `STRICT: ConfigDict` = `ConfigDict(extra="forbid", hide_input_in_errors=True)`
  - `class ConfigError(ValueError)`: one line, safe to print.
  - `@config("serving") class HotlineServing(ServingSettings)`; `@config("hub") class HubSettings(BaseModel)`; `@config("a2a") class A2ASettings(BaseModel)`
  - `SECTIONS: tuple[type[BaseModel], ...]`; Task 3 puts the root section first.
  - `load(argv: Sequence[str], environ: Mapping[str, str] | None = None) -> LoadedConfig` (raises `ConfigError`)
  - `schema() -> dict[str, Any]`
  - `one_line(message: str) -> str`
  - `_ENVIRON: ContextVar[Mapping[str, str] | None]`: set by `load` for the duration of the load; Task 3's env references read it.

- [ ] **Step 1: Write the failing tests**

```python
import pytest

from kubed.hotline.config import SECTIONS, ConfigError, load, one_line, schema

HUB_AND_A2A = [
    ("HUB_TASK_TTL", "--hub-task-ttl", "hub", "task_ttl", "60", 60),
    ("HUB_CONTEXT_TTL", "--hub-context-ttl", "hub", "context_ttl", "120", 120),
    ("HUB_POLL_INTERVAL", "--hub-poll-interval", "hub", "poll_interval", "0.5", 0.5),
    ("HUB_DEFAULT_WAIT", "--hub-default-wait", "hub", "default_wait", "0", 0.0),
    ("HUB_MAX_WAIT", "--hub-max-wait", "hub", "max_wait", "45", 45.0),
    ("A2A_ENABLED", "--a2a-enabled", "a2a", "enabled", "false", False),
    ("A2A_PUBLIC_URL", "--a2a-public-url", "a2a", "public_url", "https://hotline.example.com", "https://hotline.example.com"),
]


def test_the_defaults_serve_http_on_every_address() -> None:
    config = load([], environ={}).config
    serving = config.serving
    assert (serving.transport, serving.host, serving.port, serving.log_level) == ("http", "0.0.0.0", 8000, "INFO")
    assert config.hub.model_dump() == {
        "task_ttl": 86400, "context_ttl": 604800, "poll_interval": 1.0, "default_wait": 30.0, "max_wait": 90.0,
    }
    assert config.a2a.model_dump() == {"enabled": True, "public_url": None, "default_agent": None}


@pytest.mark.parametrize(("env", "arg", "section", "field", "raw", "value"), HUB_AND_A2A)
def test_each_item_reads_its_env_var_and_its_flag(env, arg, section, field, raw, value) -> None:
    assert getattr(getattr(load([], environ={env: raw}).config, section), field) == value
    assert getattr(getattr(load([arg, raw], environ={}).config, section), field) == value


def test_a_flag_beats_env_beats_the_file(tmp_path) -> None:
    path = tmp_path / "config.yaml"
    path.write_text("hub:\n  max_wait: 50\n")
    env = {"CONFIG_FILE": str(path)}
    assert load([], environ=env).config.hub.max_wait == 50
    assert load([], environ={**env, "HUB_MAX_WAIT": "60"}).config.hub.max_wait == 60
    assert load(["--hub-max-wait", "70"], environ={**env, "HUB_MAX_WAIT": "60"}).config.hub.max_wait == 70


@pytest.mark.parametrize("env", [
    {"HUB_TASK_TTL": "0"}, {"HUB_CONTEXT_TTL": "-1"}, {"HUB_POLL_INTERVAL": "0"},
    {"HUB_DEFAULT_WAIT": "-0.5"}, {"HUB_DEFAULT_WAIT": "100"},  # above max_wait's 90
])
def test_an_out_of_range_hub_value_fails_naming_hub(env) -> None:
    with pytest.raises(ConfigError, match="hub"):
        load([], environ=env)


def test_an_unknown_key_fails_naming_it_and_no_value_is_echoed(tmp_path) -> None:
    path = tmp_path / "config.yaml"
    path.write_text("hub:\n  task_tll: 5\n  poll_interval: s3cr3t-value\n")
    with pytest.raises(ConfigError) as raised:
        load(["--config-file", str(path)], environ={})
    message = str(raised.value)
    assert "task_tll" in message and "poll_interval" in message
    assert "s3cr3t-value" not in message and "\n" not in message


def test_a_store_section_is_refused_until_kubed_mcp_ships_one(tmp_path) -> None:
    path = tmp_path / "config.yaml"
    path.write_text("store:\n  url: redis://redis.example.com:6379/3\n")
    with pytest.raises(ConfigError, match="store") as raised:
        load(["--config-file", str(path)], environ={})
    assert "redis.example.com" not in str(raised.value)


def test_every_section_forbids_unknown_keys_and_hides_input() -> None:
    for section in SECTIONS:
        assert section.model_config["extra"] == "forbid", section
        assert section.model_config["hide_input_in_errors"] is True, section


def test_one_line() -> None:
    message = "the config did not load:\n  a (env A): bad\n  b (arg --b): worse"
    assert one_line(message) == "the config did not load: a (env A): bad; b (arg --b): worse"
    assert one_line("the config did not load:\n  config file /nope does not exist") == (
        "the config did not load: config file /nope does not exist"
    )
    assert one_line("plain") == "plain"


def test_the_schema_has_hotlines_sections_and_no_store() -> None:
    properties = schema()["properties"]
    assert {"serving", "telemetry", "delivery", "hub", "a2a"} <= set(properties)
    assert "store" not in properties and "redis" not in properties
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_config.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.hotline.config'`.

- [ ] **Step 3: Implement `kubed/hotline/config.py`**

A module docstring with the item, env, flag and default table (mcp-kb's `config.py` layout). `HotlineServing` restates only `transport: Literal["stdio", "http"] = Item("http", env="TRANSPORT", arg="--transport")` and `host: str = Item("0.0.0.0", env="HOST", arg="--host")`, each with a `doc=` (`kubed-mcp` refuses a redefined field without its names). `HubSettings` and `A2ASettings` take CFG-6's and CFG-7's tables as written (types, defaults, `gt=0` / `ge=0`, env and arg names, a `doc=` from the spec's wording); `HubSettings` has a `mode="after"` validator raising `ValueError("max_wait must be at least default_wait")`. `SECTIONS = (HotlineServing, HubSettings, A2ASettings)`. `load` sets `_ENVIRON` to `environ` (or `os.environ` when None), calls `load_config(sections=SECTIONS, argv=list(argv), environ=environ)`, resets `_ENVIRON` in a `finally`, and turns a `ValueError` into `ConfigError(one_line(str(exc)))` raised `from None`. `one_line` keeps the first non-blank line and appends the rest, stripped, joined by `"; "`, after one space. `schema` is `config_schema(*SECTIONS)`.

- [ ] **Step 4: Run to verify they pass**

Run: `pytest tests/test_config.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/config.py tests/test_config.py
git commit -m "feat: serving, hub and a2a config sections on kubed-mcp's loader"
```

---

### Task 3: Agents (CFG-2, CFG-3, CFG-4, CFG-7 `default_agent`, CFG-8, CFG-9)

**Files:**
- Modify: `kubed/hotline/config.py`
- Test: `tests/test_config.py`

**Interfaces:**
- Consumes: Task 2's `STRICT`, `_ENVIRON`, `SECTIONS`, `load`, `ConfigError`.
- Produces:
  - `Continuity = Literal["previous_response_id", "conversation"]`; `AuthType = Literal["none", "bearer", "header"]`
  - `class EnvRef(BaseModel)`: `env: str`
  - `class AgentSkill(BaseModel)`: `id: str`, `name: str`, `description: str`, `tags: list[str] = []`
  - `class AgentAuth(BaseModel)`: `type: AuthType = "none"`, `header: str = "Authorization"`, `token: SecretStr | EnvRef | None = None` (a `SecretStr` or `None` once validated)
  - `class AgentConfig(BaseModel)`: CFG-8's fields, names and defaults exactly; `url: str`, `approvals_url: str | None`, `title: str | None = None` filled with `name` after validation, `timeout: float = 300` with `gt=0`.
  - `@config() class HotlineConfig(BaseModel)`: `agents: list[AgentConfig] = Item(default_factory=list, env="HOTLINE_AGENTS", arg="--agents", doc=...)`
  - `SECTIONS = (HotlineConfig, HotlineServing, HubSettings, A2ASettings)`
  - `default_agent_name(config: kubed.mcp.Config) -> str | None`

- [ ] **Step 1: Write the failing tests**

```python
import json

from pydantic import SecretStr

from kubed.hotline.config import (
    AgentAuth, AgentConfig, AgentSkill, EnvRef, default_agent_name,
)

AGENT = {
    "name": "assistant",
    "description": "General help.",
    "kind": "openai_responses",
    "url": "https://agents.example.com/agent-webhook/assistant/responses",
}
BEARER_REF = {"type": "bearer", "token": {"env": "ASSISTANT_TOKEN"}}


def _loaded(*agents: dict, **env: str):
    return load([], environ={"HOTLINE_AGENTS": json.dumps(list(agents)), **env}).config


def test_an_agent_takes_the_spec_defaults() -> None:
    agent = _loaded(AGENT).agents[0]
    assert (agent.title, agent.enabled, agent.continuity, agent.approvals_url) == (
        "assistant", True, "previous_response_id", None,
    )
    assert (agent.auth.type, agent.auth.header, agent.auth.token) == ("none", "Authorization", None)
    assert (agent.model, agent.body, agent.stream, agent.timeout, agent.skills) == (None, {}, False, 300, [])
    assert load([], environ={}).config.agents == []


@pytest.mark.parametrize("name", ["Assistant", "-a", "a-", "a_b", "x" * 65, ""])
def test_a_name_off_the_slug_rule_fails(name) -> None:
    with pytest.raises(ConfigError, match=r"agents\[0\]\.name"):
        _loaded({**AGENT, "name": name})


def test_two_agents_with_one_name_fail_naming_it() -> None:
    with pytest.raises(ConfigError, match="two agents are named assistant"):
        _loaded(AGENT, AGENT)


@pytest.mark.parametrize(("change", "where"), [
    ({"modle": "gpt-5"}, r"agents\[0\]\.modle"),
    ({"kind": "a2a"}, r"agents\[0\]\.kind"),
    ({"timeout": 0}, r"agents\[0\]\.timeout"),
    ({"continuity": "session"}, r"agents\[0\]\.continuity"),
])
def test_a_bad_agent_field_fails_naming_it(change, where) -> None:
    with pytest.raises(ConfigError, match=where):
        _loaded({**AGENT, **change})


def test_an_env_reference_resolves_from_the_loads_environ_and_never_shows() -> None:
    config = _loaded({**AGENT, "auth": BEARER_REF}, ASSISTANT_TOKEN="tok-123")
    token = config.agents[0].auth.token
    assert isinstance(token, SecretStr) and token.get_secret_value() == "tok-123"
    assert "tok-123" not in repr(config) and "tok-123" not in config.model_dump_json()


def test_a_literal_token_is_a_secret() -> None:
    auth = {"type": "header", "header": "X-Api-Key", "token": "tok-456"}
    token = _loaded({**AGENT, "auth": auth}).agents[0].auth.token
    assert isinstance(token, SecretStr) and token.get_secret_value() == "tok-456"


def test_an_unset_env_reference_fails_naming_only_the_variable(monkeypatch) -> None:
    monkeypatch.setenv("ASSISTANT_TOKEN", "from-os-environ")  # the load's environ is the one read
    with pytest.raises(ConfigError, match="environment variable ASSISTANT_TOKEN is not set"):
        _loaded({**AGENT, "auth": BEARER_REF})


def test_an_empty_env_reference_fails() -> None:
    with pytest.raises(ConfigError, match="environment variable ASSISTANT_TOKEN is empty"):
        _loaded({**AGENT, "auth": BEARER_REF}, ASSISTANT_TOKEN="")


@pytest.mark.parametrize("auth_type", ["bearer", "header"])
def test_bearer_and_header_need_a_token(auth_type) -> None:
    with pytest.raises(ConfigError, match="needs a token"):
        _loaded({**AGENT, "auth": {"type": auth_type}})


@pytest.mark.parametrize("field", ["url", "approvals_url"])
def test_a_url_with_userinfo_fails_without_echoing_it(field) -> None:
    with pytest.raises(ConfigError) as raised:
        _loaded({**AGENT, field: "https://bot:hunter2@agents.example.com/x"})
    message = str(raised.value)
    assert f"agents[0].{field}" in message and "put it in auth" in message
    assert "hunter2" not in message


@pytest.mark.parametrize("url", ["agents.example.com/responses", "ftp://agents.example.com/r", "https:///responses"])
def test_a_url_that_is_not_http_fails(url) -> None:
    with pytest.raises(ConfigError, match=r"agents\[0\]\.url"):
        _loaded({**AGENT, "url": url})


def test_default_agent_must_name_a_configured_agent() -> None:
    with pytest.raises(ConfigError, match="a2a.default_agent names no configured agent"):
        _loaded(AGENT, A2A_DEFAULT_AGENT="nobody")
    assert _loaded(AGENT, A2A_DEFAULT_AGENT="assistant").a2a.default_agent == "assistant"


def test_default_agent_name() -> None:
    researcher = {**AGENT, "name": "researcher"}
    assert default_agent_name(_loaded(AGENT)) == "assistant"
    assert default_agent_name(_loaded(AGENT, researcher)) is None
    assert default_agent_name(_loaded(AGENT, researcher, A2A_DEFAULT_AGENT="researcher")) == "researcher"
    assert default_agent_name(_loaded()) is None


def test_the_config_is_kubed_mcps_sections_and_hotlines() -> None:
    assert set(schema()["properties"]) == {"agents", "serving", "telemetry", "delivery", "hub", "a2a"}


def test_every_hotline_model_forbids_unknown_keys_and_hides_input() -> None:
    for model in (*SECTIONS, AgentConfig, AgentAuth, AgentSkill, EnvRef):
        assert model.model_config["extra"] == "forbid", model
        assert model.model_config["hide_input_in_errors"] is True, model
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_config.py -v`
Expected: the new tests FAIL with `ImportError: cannot import name 'AgentAuth'`.

- [ ] **Step 3: Implement the agent models in `kubed/hotline/config.py`**

- `AgentAuth.token`: a `field_validator("token")` turns an `EnvRef` into `SecretStr` from `_ENVIRON.get()`, else `os.environ`, raising `ValueError(f"environment variable {name} is not set")` or `"… is empty"`; a `mode="after"` model validator raises `ValueError(f"auth type {type} needs a token")` when `type != "none"` and the token is `None`.
- `url` and `approvals_url`: `Annotated[str, AfterValidator(_http_url)]`, where `_http_url(value: str) -> str` refuses userinfo (`"must not embed a credential: put it in auth"`, checked first) and anything whose `urlsplit` scheme is not `http`/`https` or has no hostname (`"must be an http or https URL"`). Neither message quotes the value.
- `name`: `Field(pattern=r"^[a-z0-9]([a-z0-9-]{0,62}[a-z0-9])?$")`. `kind: Literal["openai_responses"]`. Every field carries a `description` from CFG-8's "Meaning" column.
- `HotlineConfig`: one `mode="after"` validator. It raises `ValueError(f"two agents are named {name}")` for the first duplicate in list order, then, reading `getattr(self, "a2a", None)` (the composed model subclasses the root, so the root's validator sees every section), raises `ValueError("a2a.default_agent names no configured agent")`.
- `default_agent_name`: `config.a2a.default_agent`, else the sole agent's `name`, else `None`.

- [ ] **Step 4: Run to verify they pass**

Run: `pytest tests/test_config.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/config.py tests/test_config.py
git commit -m "feat: agents config with env-referenced tokens, slug names and URL checks"
```

---

### Task 4: The CLI: `serve | schema`, help, one-line failures (CFG-10, CFG-12)

**Files:**
- Modify: `kubed/hotline/main.py` (drop `build_parser` and argparse; keep `THIRD_PARTY_LOGGERS` and `configure_logging`)
- Modify: `kubed/hotline/app.py` (`create_app` takes the loaded config)
- Modify: `tests/test_hello.py` (delete `test_cli_defaults` and the `build_parser` import; Task 2's defaults test replaces it)
- Test: `tests/test_main.py`

**Interfaces:**
- Consumes: Task 3's `SECTIONS`, `load`, `schema`, `ConfigError`; `kubed.mcp.load_config(sections=, config={})`, `QuickMCP(name, loaded=, version=)`, `QuickMCP.run(**http_options)`.
- Produces:
  - `COMMANDS = ("serve", "schema")`
  - `split_command(argv: Sequence[str]) -> tuple[str, list[str]]`: mcp-kb's, verbatim.
  - `named_items(published: dict) -> list[tuple[str, str, str]]` and `help_text() -> str`: mcp-kb's, with `hotline` in the usage line.
  - `main(argv: list[str] | None = None) -> None`
  - `create_app(loaded: LoadedConfig | None = None) -> QuickMCP`: `None` builds from `load_config(sections=SECTIONS, config={})`, which reads no file, env var or flag.

- [ ] **Step 1: Write the failing tests**

```python
import json
from types import SimpleNamespace

import pytest

from kubed.hotline import create_app, main as main_module
from kubed.hotline.config import schema
from kubed.hotline.main import main, split_command


@pytest.fixture
def no_env(monkeypatch):
    for name in ("CONFIG_FILE", "PORT", "TRANSPORT", "HOST", "HOTLINE_AGENTS", "HUB_MAX_WAIT"):
        monkeypatch.delenv(name, raising=False)


def test_split_command() -> None:
    assert split_command([]) == ("serve", [])
    assert split_command(["schema"]) == ("schema", [])
    assert split_command(["serve", "--port", "9000"]) == ("serve", ["--port", "9000"])
    assert split_command(["--port", "9000"]) == ("serve", ["--port", "9000"])


def test_serve_is_the_default_subcommand(monkeypatch, no_env) -> None:
    ports = []
    monkeypatch.setattr(main_module, "configure_logging", lambda level: None)
    monkeypatch.setattr(
        main_module, "create_app",
        lambda loaded: SimpleNamespace(run=lambda **_: ports.append(loaded.config.serving.port)),
    )
    main(["--port", "9000"])
    main(["serve", "--port", "9000"])
    assert ports == [9000, 9000]


def test_schema_prints_the_composed_schema_and_reads_no_config(monkeypatch, capsys) -> None:
    monkeypatch.setenv("CONFIG_FILE", "/nope")
    main(["schema", "--port", "not-a-port"])
    assert json.loads(capsys.readouterr().out) == schema()


@pytest.mark.parametrize("argv", [["--help"], ["serve", "-h"]])
def test_help_lists_the_flags_and_reads_no_config(monkeypatch, capsys, argv) -> None:
    monkeypatch.setenv("CONFIG_FILE", "/nope")
    main(argv)
    out = capsys.readouterr().out
    assert out.startswith("usage: hotline [serve|schema]")
    for flag in ("--config-file", "--agents", "--hub-max-wait", "--a2a-default-agent", "--port"):
        assert flag in out


def test_a_config_error_exits_2_in_one_line_without_a_traceback(monkeypatch, capsys, no_env) -> None:
    monkeypatch.setenv("HOTLINE_AGENTS", "[nope")
    monkeypatch.setenv("HUB_MAX_WAIT", "abc")
    with pytest.raises(SystemExit) as raised:
        main(["serve"])
    assert raised.value.code == 2
    err = capsys.readouterr().err
    assert err.startswith("hotline: the config did not load:") and err.count("\n") == 1
    assert "HOTLINE_AGENTS" in err and "HUB_MAX_WAIT" in err and "Traceback" not in err


def test_a_missing_config_file_exits_2_naming_it(capsys, no_env) -> None:
    with pytest.raises(SystemExit) as raised:
        main(["--config-file", "/nope"])
    assert raised.value.code == 2
    assert "/nope" in capsys.readouterr().err


def test_create_app_without_a_config_reads_nothing(monkeypatch) -> None:
    monkeypatch.setenv("PORT", "not-a-port")
    assert create_app().config.serving.port == 8000
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_main.py -v`
Expected: FAIL with `ImportError: cannot import name 'split_command'`.

- [ ] **Step 3: Implement `main` and `create_app`**

`main`: `tokens = sys.argv[1:] if argv is None else list(argv)`; when `-h` or `--help` is among the tokens before any `--`, print `help_text()` and return; `split_command`; `schema` prints `json.dumps(schema(), indent=2)` and returns; `serve` calls `load(rest)`, and on `ConfigError` prints `f"hotline: {exc}"` to stderr and raises `SystemExit(2) from None`; then `configure_logging(loaded.config.serving.log_level)` and `create_app(loaded).run(uvicorn_config={"log_config": None})`. `create_app` keeps `hello-world` and `/health` (sub-issue 4 replaces them) and passes `version=package_version()` through to `QuickMCP`.

- [ ] **Step 4: Run the suite**

Run: `ruff check . && pytest`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/main.py kubed/hotline/app.py tests/test_main.py tests/test_hello.py
git commit -m "feat: hotline [serve|schema] on the composed config; one-line config errors"
```

---

### Task 5: The committed schema, the example config, docs and spec marks (CFG-11, CFG-12)

**Files:**
- Create: `config.schema.json` (generated: `hotline schema > config.schema.json`)
- Create: `examples/config.yaml`
- Modify: `CHANGELOG.md` (`[Unreleased]`), `AGENTS.md` (Layout table: one row for `kubed/hotline/config.py` after the `main.py` row, one for `config.schema.json` and `examples/`)
- Modify (wiki submodule): `wiki/superpowers/specs/package.md`, `wiki/superpowers/specs/config.md`
- Test: `tests/test_main.py`

**Interfaces:**
- Consumes: Task 3's `load`, `schema`; Task 4's `main`.
- Produces: `config.schema.json` (editors and the drift test read it) and `examples/config.yaml`.

- [ ] **Step 1: Write the failing tests**

```python
from pathlib import Path

from kubed.hotline.config import load

ROOT = Path(__file__).resolve().parents[1]


def test_the_committed_schema_is_what_hotline_schema_prints(capsys) -> None:
    main(["schema"])
    committed = (ROOT / "config.schema.json").read_text(encoding="utf-8")
    assert committed == capsys.readouterr().out, "config.schema.json is stale: run `hotline schema > config.schema.json`"


def test_the_example_config_loads() -> None:
    example = ROOT / "examples" / "config.yaml"
    loaded = load(["--config-file", str(example)], environ={"ASSISTANT_TOKEN": "a", "OPENAI_API_KEY": "b"})
    agents = loaded.config.agents
    assert [a.name for a in agents] == ["assistant", "researcher"]
    assert agents[0].continuity == "conversation" and agents[0].approvals_url
    assert agents[1].model == "gpt-5" and agents[1].body["tools"] == []
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_main.py -k "committed or example" -v`
Expected: FAIL with `FileNotFoundError` for both files.

- [ ] **Step 3: Write the files**

`examples/config.yaml` is the design's §3 example with its `store:` and `tasks:` sections replaced by one comment: "`store` and `tasks` are kubed-mcp's and arrive with its Epic 8 release." Generate the schema with `hotline schema > config.schema.json`. `CHANGELOG.md` `[Unreleased]`:

```markdown
### Added

- **Config file, env and flags** for `agents`, `hub` and `a2a` (`examples/config.yaml`), with tokens read from env references.
- **`hotline schema`** prints the config's JSON Schema (`config.schema.json`).

### Changed

- **The image sets no `TRANSPORT`, `HOST` or `PORT`**, so a mounted `config.yaml` decides how it serves.
```

Wiki: drop *(proposed)* from PKG-6, PKG-7, PKG-10, CFG-1 to CFG-3 and CFG-6 to CFG-12. CFG-4 (its `store` and `tasks` half) and CFG-5 keep it.

- [ ] **Step 4: Run the full check**

Run: `ruff check . && pytest && python scripts/generate_wiki.py --check && hotline --help`
Expected: PASS, and the help lists `--agents`.

- [ ] **Step 5: Commit (wiki first, then the repo)**

```bash
git -C wiki add superpowers/specs/package.md superpowers/specs/config.md
git -C wiki commit -m "spec: config and CLI shipped (PKG-6/7/10, CFG-1-3, CFG-6-12)"
git add config.schema.json examples/config.yaml CHANGELOG.md AGENTS.md tests/test_main.py wiki
git commit -m "feat: commit config.schema.json and examples/config.yaml"
```

---

## Spec coverage

| Requirement | Task |
|---|---|
| PKG-6, PKG-7, PKG-10 | 1 |
| CFG-1 | 2 (sections), 3 (agent models) |
| CFG-2, CFG-3, CFG-8, CFG-9 | 3 |
| CFG-4 | 2 and 3 (`serving`, `telemetry`, `delivery`, `hub`, `a2a`, `agents`); `store` and `tasks` wait on quick-mcp#109 |
| CFG-6 | 2 |
| CFG-7 | 2 (fields), 3 (`default_agent` check, `default_agent_name`) |
| CFG-10 | 4 |
| CFG-11 | 5 |
| CFG-12 | 2 (`one_line`), 4 (exit 2, no traceback), 5 (example loads) |
