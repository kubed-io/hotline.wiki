> **History.** Planned 2026-12-03 from the spec. Revised the same day after the skeleton was built (see `2026-12-03-skeleton.md`): the packaging, the sections and the CLI exist, so this plan now fills the `TODO(kubed-io/hotline#3)` blanks and commits the schema and the example.

# Config and CLI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A config that breaks one of the spec's rules fails the load naming the rule: an unset or empty env reference, a URL with a credential or no HTTP scheme, a `max_wait` below `default_wait`, a `default_agent` that isn't configured, two agents with one name. The repo commits the config's JSON Schema and an example that loads.

**Architecture:** The skeleton already declares everything. `kubed/hotline/config.py` holds the sections: `HubSettings`, `A2ASettings` and the root `HotlineConfig`, each taken by a component in `kubed/hotline/components.py`, and `HotlineServing`, which replaces `kubed-mcp`'s `serving` through `SECTIONS`. An agent entry's models are the backends': `AgentConfig`, `HttpAgentConfig`, `AgentAuth` and `EnvRef` in `kubed/hotline/backends/base.py`, `OpenAIResponsesAgent` in `kubed/hotline/backends/openai_responses.py`. `kubed-mcp`'s `load_config` composes and loads them, and `kubed.hotline.main:cli` (a `Cli`, `kubed/hotline/upstream/cli.py`) is the entry point. Each blank is a pydantic validator on the model that owns the field. A validator raises `ValueError`, and `kubed-mcp` reports its text under the item's path and source.

**Tech Stack:** Python 3.11+, `kubed-mcp` 0.8 (`load_config`, `config`, `Field`), pydantic 2 (`field_validator`, `model_validator`, `AfterValidator`), pytest.

**Spec:** `wiki/superpowers/specs/package.md` (PKG-6, PKG-7, PKG-10) and `wiki/superpowers/specs/config.md` (CFG-1 to CFG-3, CFG-6 to CFG-12). Reasoning: `wiki/superpowers/plans/2026-12-03-hotline-design.md` §3 and §10 (sub-issue 1). What the skeleton built: `wiki/superpowers/plans/2026-12-03-skeleton.md`.

**Not in this plan.** CFG-5 (`HotlineTasks`) and the `store` and `tasks` sections are `kubed-mcp`'s and arrive with quick-mcp Epic 8's release (kubed-io/quick-mcp#109); until then a `store:` key fails the load like any unknown key, and CFG-4 keeps its *(proposed)* mark. The CLI itself is done: `Cli` serves, prints the schema and the help, and exits 2 on a config that doesn't load (`tests/test_main.py`). Which agent `/a2a` serves when `a2a.default_agent` is unset is `A2A.default_agent` (`kubed/hotline/a2a/service.py`, kubed-io/hotline#7); this plan only checks a name that is given.

## Global Constraints

- Run everything after `pip install -e ".[test]"`: the backends are entry points, which exist only in an installed distribution (PKG-11).
- Python 3.11 floor: no 3.12+ syntax. `ruff check .` clean at 88 columns.
- No new module or subpackage under `kubed/`. `kubed/hotline/config.py` and `kubed/hotline/backends/` import no FastMCP (`tests/test_main.py::test_schema_loads_no_fastmcp` holds this).
- A check is a validator on the model that owns the field. It raises `ValueError`, and its message never quotes the value: `kubed-mcp` keeps a validator's text as written.
- Filling a blank deletes its `# TODO(kubed-io/hotline#3): ...` comment. When this plan is done, `grep -rn "hotline#3" kubed/` prints nothing.
- `tests/test_skeleton.py` asserts no blank of this issue. Leave it as it is.
- Tests load a config with `create_app({...})`, or with `load_config(...)` as `Cli` calls it. A test never calls `cli` with a config that loads: `serve` then runs the server and the test never returns.
- **Env references read `os.environ`.** `kubed-mcp` 0.8 validates the composed model with `model_validate(data)` and no context, so a validator cannot see the `environ` mapping given to `load_config` or to `cli(argv, environ)`. The `hotline` script passes no mapping, so both are `os.environ` there. A test sets a referenced variable with `monkeypatch.setenv`, also when it passes its own `environ` (Review Focus 1).
- Public repo: `example.com` hosts only; no hostnames or personal names.
- `CHANGELOG.md`: only `[Unreleased]`.
- Shared with `2026-12-03-responses-adapter`: both plans edit `kubed/hotline/backends/openai_responses.py`. This plan changes one line there, the type of `OpenAIResponsesAgent.approvals_url`; that plan changes the imports and everything below the class. Either can merge first. The adapter does not rely on this plan's checks: it reads `agent.title or agent.name` and takes a token only when it is a `SecretStr`.

## Review Focus

1. **Open question.** `{env: NAME}` is read from `os.environ`, not from the `environ` mapping a caller hands `load_config` or `cli`. Nothing in `kubed-mcp` 0.8 carries that mapping to a validator. The alternatives each add machinery: a context variable that the `Cli` stand-in would have to set (a feature `upstream/` must not grow), or resolving after the load in `build`, where a failure escapes the exit-2 path. Accept `os.environ`, or ask quick-mcp for `load_config` to pass its `environ` as validation context? (Task 3)
2. A `{env: NAME}` token whose variable is set but empty or blank: the load fails naming `NAME`, rather than sending `Bearer ` with nothing after it. (Task 3)
3. An agent `url` with no scheme (`agents.example.com/responses`) or a non-HTTP one (`ftp://…`): the load fails naming `agents[0].url`, and the value is not in the message. (Task 3)
4. `A2A_DEFAULT_AGENT=assistant` with no agent configured: the load fails. The line reads `the root section (env A2A_DEFAULT_AGENT): …`, because the check runs on the composed config, not on the `a2a` section. (Task 2)
5. `config.schema.json` carries every installed backend's fields. Generate it in an environment with only `kubed-hotline` installed. (Task 4)

---

### Task 1: Packaging on kubed-mcp 0.8 and an image with no serving env (PKG-6, PKG-7, PKG-10)

**Done with the skeleton.** Nothing to build.

**Files:**
- Built: `pyproject.toml` (`kubed-mcp>=0.8.0,<0.9`, the same range in the `telemetry` extra, and `pydantic`, `httpx2`, `anyio`, `starlette` declared), `Dockerfile` (no `TRANSPORT`, `HOST` or `PORT`), `AGENTS.md` (the invariant)
- Test: `tests/test_packaging.py` (`test_the_telemetry_extra_pins_kubed_mcp_as_the_dependency_does`, `test_direct_imports_are_declared`, `test_the_image_sets_no_serving_env`)

**Interfaces:**
- Consumes: nothing.
- Produces: the dependency set both plans import, and serving defaults in `config.HotlineServing` (`http`, `0.0.0.0`, port `8000`).

- [x] **Step 1: Verify**

Run: `pytest tests/test_packaging.py -v`
Expected: PASS

---

### Task 2: The sections' checks (CFG-1, CFG-6, CFG-7, CFG-9)

**Files:**
- Modify: `kubed/hotline/config.py` (`HotlineServing`, `HubSettings`, `HotlineConfig`)
- Create: `tests/test_config.py`

**Interfaces:**
- Consumes: `kubed.mcp.load_config(*, sections, components, argv, environ)`; `kubed.hotline.config.SECTIONS`, `HubSettings`, `A2ASettings`, `HotlineConfig`; `kubed.hotline.main.components()` and `create_app(config: Mapping | None)`.
- Produces:
  - `HotlineServing` sets `model_config = STRICT`. The skeleton left it with `kubed-mcp`'s `extra="forbid"` alone, and CFG-1 asks every Hotline section for `hide_input_in_errors` too.
  - `HubSettings` refuses `max_wait < default_wait`: `max_wait must be at least default_wait`.
  - `HotlineConfig` refuses two agents with one name: `two agents are named <name>`.
  - `HotlineConfig`, on the composed config, refuses an `a2a.default_agent` that no agent has: `a2a.default_agent names no configured agent`.
  - In `tests/test_config.py`: `AGENT` (a minimal entry), `load(argv=(), environ=None)` (the config as `hotline` loads it, without serving) and `agents(*entries, **sections)` (the config of `create_app`). Tasks 3 and 4 use them.

- [ ] **Step 1: Write the tests**

`tests/test_config.py`:

```python
"""The config: what each section accepts, and what fails the load."""

from __future__ import annotations

import json
from collections.abc import Mapping, Sequence
from typing import Any

import pytest
from kubed.mcp import load_config

from kubed.hotline.config import SECTIONS, A2ASettings, HotlineConfig, HubSettings
from kubed.hotline.main import components, create_app

pytestmark = pytest.mark.unit

AGENT: dict[str, Any] = {
    "name": "assistant",
    "description": "General help.",
    "kind": "openai_responses",
    "url": "https://agents.example.com/agent-webhook/assistant/responses",
}

ITEMS = [
    ("HUB_TASK_TTL", "--hub-task-ttl", "hub", "task_ttl", "60", 60),
    ("HUB_CONTEXT_TTL", "--hub-context-ttl", "hub", "context_ttl", "120", 120),
    ("HUB_POLL_INTERVAL", "--hub-poll-interval", "hub", "poll_interval", "0.5", 0.5),
    ("HUB_DEFAULT_WAIT", "--hub-default-wait", "hub", "default_wait", "0", 0.0),
    ("HUB_MAX_WAIT", "--hub-max-wait", "hub", "max_wait", "45", 45.0),
    ("A2A_ENABLED", "--a2a-enabled", "a2a", "enabled", "false", False),
    (
        "A2A_PUBLIC_URL",
        "--a2a-public-url",
        "a2a",
        "public_url",
        "https://hotline.example.com",
        "https://hotline.example.com",
    ),
]


def load(argv: Sequence[str] = (), environ: Mapping[str, str] | None = None):
    """The config as ``hotline`` loads it, without serving: the call ``Cli`` makes."""
    return load_config(
        sections=SECTIONS,
        components=components(),
        argv=list(argv),
        environ=environ or {},
    ).config


def agents(*entries: dict[str, Any], **sections: Any):
    """The config of a server given ``entries`` in code."""
    return create_app({"agents": list(entries), **sections}).config


def test_the_hub_and_a2a_defaults_are_the_specs() -> None:
    config = load()
    assert config.hub.model_dump() == {
        "task_ttl": 86400,
        "context_ttl": 604800,
        "poll_interval": 1.0,
        "default_wait": 30.0,
        "max_wait": 90.0,
    }
    assert config.a2a.model_dump() == {
        "enabled": True,
        "public_url": None,
        "default_agent": None,
    }
    assert config.agents == []


@pytest.mark.parametrize(("env", "arg", "section", "field", "raw", "value"), ITEMS)
def test_each_item_reads_its_env_var_and_its_flag(
    env: str, arg: str, section: str, field: str, raw: str, value: object
) -> None:
    assert getattr(getattr(load(environ={env: raw}), section), field) == value
    assert getattr(getattr(load([arg, raw]), section), field) == value


def test_a_flag_beats_env_beats_the_file(tmp_path) -> None:
    path = tmp_path / "config.yaml"
    path.write_text("hub:\n  max_wait: 50\n", encoding="utf-8")
    env = {"CONFIG_FILE": str(path)}
    assert load(environ=env).hub.max_wait == 50
    assert load(environ={**env, "HUB_MAX_WAIT": "60"}).hub.max_wait == 60
    both = load(["--hub-max-wait", "70"], {**env, "HUB_MAX_WAIT": "60"})
    assert both.hub.max_wait == 70


def test_agents_load_from_env_as_json() -> None:
    config = load(environ={"HOTLINE_AGENTS": json.dumps([AGENT])})
    assert [agent.name for agent in config.agents] == ["assistant"]


def test_every_section_forbids_unknown_keys_and_hides_input() -> None:
    for section in (*SECTIONS, HotlineConfig, HubSettings, A2ASettings):
        assert section.model_config["extra"] == "forbid", section
        assert section.model_config["hide_input_in_errors"] is True, section


def test_an_unknown_key_fails_naming_it_and_no_value_is_echoed(tmp_path) -> None:
    path = tmp_path / "config.yaml"
    path.write_text(
        "hub:\n  task_tll: 5\n  poll_interval: s3cr3t-value\n", encoding="utf-8"
    )
    with pytest.raises(ValueError, match="task_tll") as raised:
        load(["--config-file", str(path)])
    assert "hub.poll_interval" in str(raised.value)
    assert "s3cr3t-value" not in str(raised.value)


@pytest.mark.parametrize(
    "env",
    [
        {"HUB_TASK_TTL": "0"},
        {"HUB_CONTEXT_TTL": "-1"},
        {"HUB_POLL_INTERVAL": "0"},
        {"HUB_DEFAULT_WAIT": "-0.5"},
    ],
)
def test_an_out_of_range_hub_value_fails_naming_its_item(env: dict[str, str]) -> None:
    with pytest.raises(ValueError, match=r"hub\.\w+ \(env HUB_"):
        load(environ=env)


@pytest.mark.parametrize(
    "hub", [{"default_wait": 100}, {"max_wait": 10}, {"default_wait": 5, "max_wait": 4}]
)
def test_max_wait_below_default_wait_fails(hub: dict[str, float]) -> None:
    with pytest.raises(ValueError, match="max_wait must be at least default_wait"):
        create_app({"hub": hub})


def test_max_wait_may_equal_default_wait() -> None:
    hub = create_app({"hub": {"default_wait": 45, "max_wait": 45}}).config.hub
    assert (hub.default_wait, hub.max_wait) == (45, 45)


def test_two_agents_with_one_name_fail_naming_it() -> None:
    with pytest.raises(ValueError, match="two agents are named assistant"):
        agents(AGENT, {**AGENT, "description": "Another."})


def test_default_agent_must_name_a_configured_agent() -> None:
    with pytest.raises(
        ValueError, match=r"a2a\.default_agent names no configured agent"
    ):
        agents(AGENT, a2a={"default_agent": "nobody"})
    with pytest.raises(
        ValueError, match=r"a2a\.default_agent names no configured agent"
    ):
        load(environ={"A2A_DEFAULT_AGENT": "assistant"})
    config = agents(AGENT, a2a={"default_agent": "assistant"})
    assert config.a2a.default_agent == "assistant"
```

- [ ] **Step 2: Run to verify which fail**

Run: `pytest tests/test_config.py -v`
Expected: six FAIL. `test_every_section_forbids_unknown_keys_and_hides_input` fails with `KeyError: 'hide_input_in_errors'` on `HotlineServing`. Five fail with `DID NOT RAISE`: the three `test_max_wait_below_default_wait_fails` cases, `test_two_agents_with_one_name_fail_naming_it` and `test_default_agent_must_name_a_configured_agent`. The rest PASS: they pin what the skeleton's sections already do (CFG-6's and CFG-7's fields, each item's env var and flag).

- [ ] **Step 3: Fill the three blanks in `kubed/hotline/config.py`, and make `HotlineServing` strict**

Imports: `from typing import Annotated, Any, Literal, Self, Union` and `from pydantic import BaseModel, Field, model_validator`.

In `HotlineServing`, after the docstring: `model_config = STRICT`.

In `HubSettings`, in place of the `# TODO(kubed-io/hotline#3): CFG-6, …` comment:

```python
    @model_validator(mode="after")
    def _max_wait_covers_default_wait(self) -> Self:
        if self.max_wait < self.default_wait:
            raise ValueError("max_wait must be at least default_wait")
        return self
```

In `HotlineConfig`, in place of its two `# TODO(kubed-io/hotline#3): …` comments:

```python
    @model_validator(mode="after")
    def _names_are_unique(self) -> Self:
        seen: set[str] = set()
        for agent in self.agents:
            if agent.name in seen:
                raise ValueError(f"two agents are named {agent.name}")
            seen.add(agent.name)
        return self

    @model_validator(mode="after")
    def _default_agent_is_configured(self) -> Self:
        # kubed-mcp's composed config subclasses the root section, so this runs on
        # it, where ``a2a`` is a field. A bare HotlineConfig has none.
        a2a = getattr(self, "a2a", None)
        wanted = getattr(a2a, "default_agent", None)
        if wanted is not None and wanted not in {agent.name for agent in self.agents}:
            raise ValueError("a2a.default_agent names no configured agent")
        return self
```

A name is a slug the pattern already accepted, so naming it quotes no secret.

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest tests/test_config.py tests/test_main.py tests/test_skeleton.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/config.py tests/test_config.py
git commit -m "feat: the config refuses max_wait below default_wait, duplicate agent names and an unknown default agent"
```

---

### Task 3: An agent entry's checks (CFG-2, CFG-3, `title`)

**Files:**
- Modify: `kubed/hotline/backends/base.py` (`AgentConfig`, `AgentAuth`, `HttpAgentConfig`; new `AgentUrl`)
- Modify: `kubed/hotline/backends/__init__.py` (export `AgentUrl`)
- Modify: `kubed/hotline/backends/openai_responses.py` (the type of `OpenAIResponsesAgent.approvals_url`, and its import; nothing else)
- Test: `tests/test_config.py`

**Interfaces:**
- Consumes: Task 2's `AGENT`, `load` and `agents`; `kubed.hotline.backends`: `AgentConfig`, `HttpAgentConfig`, `AgentAuth`, `EnvRef`; `kubed.hotline.backends.openai_responses.OpenAIResponsesAgent`.
- Produces:
  - `kubed.hotline.backends.AgentUrl = Annotated[str, AfterValidator(_http_url)]`: an `http` or `https` URL with a host and no userinfo. A backend's entry model uses it for any endpoint field. Messages: `must not embed a credential: put it in auth` (checked first) and `must be an http or https URL`.
  - `HttpAgentConfig.url: AgentUrl`; `OpenAIResponsesAgent.approvals_url: AgentUrl | None`.
  - `AgentConfig.title` is the entry's `name` once validated, when none was given.
  - `AgentAuth.token` is a `SecretStr` or `None` once validated: an `EnvRef` is replaced by the variable's value from `os.environ`. Messages: `environment variable <NAME> is not set`, `environment variable <NAME> is empty`, and on the model `auth type <type> needs a token`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_config.py`, add `from pydantic import SecretStr` after the `kubed.mcp` import, and these two lines before the `kubed.hotline.config` import:

```python
from kubed.hotline.backends import AgentAuth, AgentConfig, EnvRef, HttpAgentConfig
from kubed.hotline.backends.openai_responses import OpenAIResponsesAgent
```

Append:

```python
BEARER_REF = {"type": "bearer", "token": {"env": "ASSISTANT_TOKEN"}}


def test_an_agent_takes_the_spec_defaults() -> None:
    (agent,) = agents(AGENT).agents
    assert (agent.title, agent.enabled, agent.skills) == ("assistant", True, [])
    assert (agent.auth.type, agent.auth.header, agent.auth.token) == (
        "none",
        "Authorization",
        None,
    )
    assert (agent.continuity, agent.approvals_url, agent.model) == (
        "previous_response_id",
        None,
        None,
    )
    assert (agent.body, agent.stream, agent.timeout) == ({}, False, 300)


def test_a_title_given_is_kept() -> None:
    assert agents({**AGENT, "title": "Assistant"}).agents[0].title == "Assistant"


@pytest.mark.parametrize("name", ["Assistant", "-a", "a-", "a_b", "x" * 65, ""])
def test_a_name_off_the_slug_rule_fails(name: str) -> None:
    with pytest.raises(ValueError, match=r"agents\[0\]\.name"):
        agents({**AGENT, "name": name})


@pytest.mark.parametrize(
    ("change", "where"),
    [
        ({"modle": "gpt-5"}, r"agents\[0\]\.modle"),
        ({"kind": "a2a"}, r"agents\[0\]\.kind"),
        ({"timeout": 0}, r"agents\[0\]\.timeout"),
        ({"continuity": "session"}, r"agents\[0\]\.continuity"),
    ],
)
def test_a_bad_agent_field_fails_naming_it(change: dict[str, Any], where: str) -> None:
    with pytest.raises(ValueError, match=where):
        agents({**AGENT, **change})


def test_an_env_reference_resolves_and_never_shows(monkeypatch) -> None:
    monkeypatch.setenv("ASSISTANT_TOKEN", "tok-123")
    config = agents({**AGENT, "auth": BEARER_REF})
    token = config.agents[0].auth.token
    assert isinstance(token, SecretStr)
    assert token.get_secret_value() == "tok-123"
    assert "tok-123" not in repr(config)
    assert "tok-123" not in config.model_dump_json()


def test_an_env_reference_in_hotline_agents_resolves(monkeypatch) -> None:
    monkeypatch.setenv("ASSISTANT_TOKEN", "tok-123")
    entry = json.dumps([{**AGENT, "auth": BEARER_REF}])
    token = load(environ={"HOTLINE_AGENTS": entry}).agents[0].auth.token
    assert token.get_secret_value() == "tok-123"


def test_a_literal_token_is_a_secret() -> None:
    auth = {"type": "header", "header": "X-Api-Key", "token": "tok-456"}
    token = agents({**AGENT, "auth": auth}).agents[0].auth.token
    assert isinstance(token, SecretStr)
    assert token.get_secret_value() == "tok-456"


def test_an_unset_env_reference_fails_naming_the_variable(monkeypatch) -> None:
    monkeypatch.delenv("ASSISTANT_TOKEN", raising=False)
    with pytest.raises(
        ValueError, match="environment variable ASSISTANT_TOKEN is not set"
    ):
        agents({**AGENT, "auth": BEARER_REF})


@pytest.mark.parametrize("value", ["", "  "])
def test_an_empty_env_reference_fails(monkeypatch, value: str) -> None:
    monkeypatch.setenv("ASSISTANT_TOKEN", value)
    with pytest.raises(
        ValueError, match="environment variable ASSISTANT_TOKEN is empty"
    ):
        agents({**AGENT, "auth": BEARER_REF})


@pytest.mark.parametrize(
    "auth", [{"type": "bearer"}, {"type": "header"}, {"type": "bearer", "token": ""}]
)
def test_bearer_and_header_need_a_token(auth: dict[str, str]) -> None:
    with pytest.raises(ValueError, match=r"agents\[0\]\.auth .*needs a token"):
        agents({**AGENT, "auth": auth})


@pytest.mark.parametrize("field", ["url", "approvals_url"])
def test_a_url_with_userinfo_fails_without_echoing_it(field: str) -> None:
    with pytest.raises(ValueError, match="put it in auth") as raised:
        agents({**AGENT, field: "https://bot:hunter2@agents.example.com/x"})
    assert f"agents[0].{field}" in str(raised.value)
    assert "hunter2" not in str(raised.value)


@pytest.mark.parametrize("field", ["url", "approvals_url"])
@pytest.mark.parametrize(
    "url",
    [
        "agents.example.com/responses",
        "ftp://agents.example.com/r",
        "https:///responses",
    ],
)
def test_a_url_that_is_not_http_fails(field: str, url: str) -> None:
    with pytest.raises(ValueError, match="must be an http or https URL") as raised:
        agents({**AGENT, field: url})
    assert f"agents[0].{field}" in str(raised.value)


def test_every_agent_model_forbids_unknown_keys_and_hides_input() -> None:
    models = (AgentConfig, HttpAgentConfig, AgentAuth, EnvRef, OpenAIResponsesAgent)
    for model in models:
        assert model.model_config["extra"] == "forbid", model
        assert model.model_config["hide_input_in_errors"] is True, model
```

`test_an_env_reference_in_hotline_agents_resolves` passes `environ` and still sets the variable with `monkeypatch`: the entry is read from the mapping, the reference from `os.environ` (Global Constraints).

- [ ] **Step 2: Run to verify which fail**

Run: `pytest tests/test_config.py -v`
Expected: FAIL for `test_an_agent_takes_the_spec_defaults` (`title` is `None`), the two `test_an_env_reference_…` tests (the token is still an `EnvRef`), and with `DID NOT RAISE` for the unset and empty references, `test_bearer_and_header_need_a_token`, and the two URL tests. The slug, bad-field, literal-token and model-config tests PASS already.

- [ ] **Step 3: Fill the three blanks in `kubed/hotline/backends/base.py`**

Imports: add `import os` and `from urllib.parse import urlsplit`; add `Annotated` and `Self` to the `typing` import; add `AfterValidator`, `field_validator` and `model_validator` to the `pydantic` import.

After `AuthType`:

```python
def _http_url(value: str) -> str:
    """CFG-3. Neither message quotes the value: it may hold a credential."""
    parts = urlsplit(value)
    if "@" in parts.netloc:
        raise ValueError("must not embed a credential: put it in auth")
    if parts.scheme not in ("http", "https") or not parts.hostname:
        raise ValueError("must be an http or https URL")
    return value


# An agent's endpoint: http or https, with a host and no userinfo.
AgentUrl = Annotated[str, AfterValidator(_http_url)]
```

In `AgentConfig`, in place of the `# TODO(kubed-io/hotline#3): title defaults …` comment:

```python
    @model_validator(mode="after")
    def _title_defaults_to_name(self) -> Self:
        if self.title is None:
            self.title = self.name
        return self
```

In `AgentAuth`, in place of its `# TODO(kubed-io/hotline#3): CFG-2, …` comment:

```python
    @field_validator("token")
    @classmethod
    def _resolve(cls, value: SecretStr | EnvRef | None) -> SecretStr | None:
        """CFG-2. Reads ``os.environ``: kubed-mcp hands a validator no environ."""
        if not isinstance(value, EnvRef):
            return value
        found = os.environ.get(value.env)
        if found is None:
            raise ValueError(f"environment variable {value.env} is not set")
        if not found.strip():
            raise ValueError(f"environment variable {value.env} is empty")
        return SecretStr(found)

    @model_validator(mode="after")
    def _token_goes_with_type(self) -> Self:
        token = self.token
        if self.type != "none" and (
            not isinstance(token, SecretStr) or not token.get_secret_value()
        ):
            raise ValueError(f"auth type {self.type} needs a token")
        return self
```

The message names the variable, never its content. `_resolve` returns a `SecretStr` unchanged, so validating a loaded entry a second time, as `kubed-mcp` does with section instances given in code, changes nothing.

In `HttpAgentConfig`, delete the `# TODO(kubed-io/hotline#3): CFG-3, …` comment and change the field: `url: AgentUrl = Field(description="The agent's endpoint.")`.

In `kubed/hotline/backends/__init__.py`, add `AgentUrl` to the `.base` import and to `__all__`, each after `AgentConfig`.

In `kubed/hotline/backends/openai_responses.py`, add `AgentUrl` to the `.base` import and change one field's type: `approvals_url: AgentUrl | None = Field(`. Leave the rest of the file to `2026-12-03-responses-adapter`.

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest`
Expected: PASS. `grep -rn "hotline#3" kubed/` prints nothing.

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/base.py kubed/hotline/backends/__init__.py kubed/hotline/backends/openai_responses.py tests/test_config.py
git commit -m "feat: agent entries resolve env-referenced tokens and refuse a URL with a credential or no HTTP scheme"
```

---

### Task 4: The committed schema, the example config, docs and spec marks (CFG-10, CFG-11, CFG-12)

**Files:**
- Create: `config.schema.json` (generated: `hotline schema > config.schema.json`)
- Create: `examples/config.yaml`
- Modify: `CHANGELOG.md` (`[Unreleased]`), `AGENTS.md` (two Layout rows, two Learned invariants)
- Modify (wiki submodule): `wiki/superpowers/specs/package.md`, `wiki/superpowers/specs/config.md`
- Test: `tests/test_main.py`, `tests/test_config.py`

**Interfaces:**
- Consumes: `kubed.hotline.main.cli(argv, environ) -> int`; Task 2's `load`; Task 3's env references.
- Produces: `config.schema.json` (editors and the drift test read it) and `examples/config.yaml`.

- [ ] **Step 1: Write the tests**

In `tests/test_main.py`, add `import pathlib` after `import json`, add this constant after `pytestmark`, and append the two tests:

```python
SCHEMA = pathlib.Path(__file__).resolve().parent.parent / "config.schema.json"
```

```python
def test_the_committed_schema_is_what_hotline_schema_prints(capsys) -> None:
    assert cli(["schema"], {}) == 0
    assert SCHEMA.read_text(encoding="utf-8") == capsys.readouterr().out, (
        "config.schema.json is stale: run `hotline schema > config.schema.json`"
    )


def test_serve_is_the_default_command(capsys) -> None:
    assert cli(["serve", "--port", "nine"], {}) == 2
    named = capsys.readouterr().err
    assert cli(["--port", "nine"], {}) == 2
    assert capsys.readouterr().err == named
    assert "serving.port (arg --port)" in named
```

Both `cli` calls in the second test fail the load, so neither serves.

In `tests/test_config.py`, add `import pathlib` after `import json`, add this constant after `pytestmark`, and append the test:

```python
EXAMPLE = pathlib.Path(__file__).resolve().parent.parent / "examples" / "config.yaml"
```

```python
def test_the_example_config_loads(monkeypatch) -> None:
    monkeypatch.setenv("ASSISTANT_TOKEN", "a")
    monkeypatch.setenv("OPENAI_API_KEY", "b")
    config = load(["--config-file", str(EXAMPLE)])
    assistant, researcher = config.agents
    assert (assistant.name, researcher.name) == ("assistant", "researcher")
    assert assistant.continuity == "conversation"
    assert assistant.approvals_url.endswith("/assistant/approvals")
    assert assistant.auth.token.get_secret_value() == "a"
    assert (researcher.model, researcher.body["tools"]) == ("gpt-5", [])
    assert config.a2a.public_url == "https://hotline.example.com"
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_main.py tests/test_config.py -k "committed or example or default_command" -v`
Expected: `test_the_committed_schema_…` FAILS with `FileNotFoundError`, and `test_the_example_config_loads` FAILS naming the missing config file. `test_serve_is_the_default_command` PASSES: it pins CFG-10, which the `Cli` stand-in already does.

- [ ] **Step 3: Write the files**

`examples/config.yaml`:

```yaml
# yaml-language-server: $schema=../config.schema.json
# An example Hotline config. Run it with: hotline --config-file examples/config.yaml
# Every item also has an env var and a flag (hotline --help), and a flag beats an
# env var, which beats this file.

serving:
  transport: http
  host: 0.0.0.0
  port: 8000

hub:
  task_ttl: 86400        # seconds a task record is kept after its last write
  context_ttl: 604800    # seconds a conversation is kept after its last turn
  poll_interval: 1.0     # seconds an MCP tasks client waits between polls
  default_wait: 30.0     # seconds send_message waits when wait_seconds isn't given
  max_wait: 90.0         # the most a caller's wait_seconds is honoured for

a2a:
  enabled: true
  public_url: https://hotline.example.com
  # default_agent: assistant    # the agent /a2a serves; the sole agent when unset

# store and tasks are kubed-mcp's sections and arrive with its next release.

agents:
# An n8n standalone Agent behind its webhook channel.
- name: assistant
  title: Assistant
  description: General-purpose assistant with the team's tools and workflows.
  kind: openai_responses
  url: https://agents.example.com/agent-webhook/assistant/responses
  continuity: conversation    # n8n drops previous_response_id
  approvals_url: https://agents.example.com/agent-webhook/assistant/approvals
  auth:
    type: bearer
    token:
      env: ASSISTANT_TOKEN    # read from the environment at load
  stream: false               # n8n's webhook channel refuses stream: true
  skills:
  - id: general
    name: General assistant
    description: Answers questions and runs the configured tools and workflows.
# An OpenAI-style Responses endpoint: model is required, tools are re-sent every turn.
- name: researcher
  description: Research agent that answers with sources.
  kind: openai_responses
  url: https://openai.example.com/v1/responses
  auth:
    type: bearer
    token:
      env: OPENAI_API_KEY
  model: gpt-5
  body:                       # merged into every request body; Hotline's own keys win
    instructions: Answer with sources.
    tools: []
```

Generate the schema, in an environment with no other backend installed: `hotline schema > config.schema.json`.

`CHANGELOG.md`, under `[Unreleased]`:

```markdown
### Added

- **Config file, env and flags** for `agents`, `hub` and `a2a` (`examples/config.yaml`), with tokens read from env references.
- **`hotline schema`** prints the config's JSON Schema (`config.schema.json`).

### Changed

- **The image sets no `TRANSPORT`, `HOST` or `PORT`**, so a mounted `config.yaml` decides how it serves.
```

`AGENTS.md`, Layout table, two rows after the `scripts/generate_wiki.py` row:

```markdown
| `config.schema.json` | The config's JSON Schema, generated: `hotline schema > config.schema.json`. A test fails when it is stale |
| `examples/config.yaml` | An example config that loads. A test holds it |
```

`AGENTS.md`, two bullets at the end of **Learned invariants**:

```markdown
- **A config check is a validator that quotes no value.** It goes on the model that owns the
  field and raises `ValueError`; `kubed-mcp` keeps its text as written. A check that reads two
  sections goes on the root section, which the composed config subclasses. An `{env: NAME}`
  reference reads `os.environ`, so a test sets it with `monkeypatch.setenv`.
- **A test never serves.** `cli([...])` with a config that loads runs the server and never
  returns. Load with `create_app({...})`, or with `load_config(...)` as `Cli` calls it.
```

Wiki: drop *(proposed)* from PKG-6, PKG-7, PKG-10, CFG-1 to CFG-3 and CFG-6 to CFG-12. CFG-4 (its `store` and `tasks` half) and CFG-5 keep it.

- [ ] **Step 4: Run the full check**

Run: `ruff check . && pytest && python scripts/generate_wiki.py --check && hotline --help`
Expected: PASS, and the help lists `--agents  (env HOTLINE_AGENTS)`.

- [ ] **Step 5: Commit (wiki first, then the repo)**

```bash
git -C wiki add superpowers/specs/package.md superpowers/specs/config.md
git -C wiki commit -m "spec: the config's checks, schema and example shipped (PKG-6/7/10, CFG-1-3, CFG-6-12)"
git add config.schema.json examples/config.yaml CHANGELOG.md AGENTS.md tests/test_main.py tests/test_config.py wiki
git commit -m "feat: commit config.schema.json and examples/config.yaml"
```

---

## Spec coverage

| Requirement | Task |
|---|---|
| PKG-6, PKG-7, PKG-10 | 1 (done with the skeleton) |
| CFG-1 | The skeleton (`STRICT` on its own models); 2 (`HotlineServing`, and a test over every section); 3 (a test over the agent models) |
| CFG-2 | 3 |
| CFG-3 | 3 (`url`, `approvals_url`) |
| CFG-4 | The skeleton (`serving`, `telemetry`, `delivery`, `hub`, `a2a`, `agents`); `store` and `tasks` wait on quick-mcp#109 |
| CFG-6 | The skeleton (fields); 2 (`max_wait >= default_wait`, each item's env var and flag) |
| CFG-7 | The skeleton (fields); 2 (`default_agent` check) |
| CFG-8 | The skeleton (entry models by kind); 3 (`title` default, `auth.token`, URLs) |
| CFG-9 | 2 |
| CFG-10 | The skeleton (`upstream.cli.Cli`); pinned in 4 |
| CFG-11 | The skeleton (`hotline schema`); 4 (the committed file and its drift test) |
| CFG-12 | The skeleton (exit 2, each line prefixed `hotline: `, `tests/test_main.py`); 4 (the example loads) |
