> **History.** Planned 2026-12-03 from the spec. Revised the same day after the skeleton was built (see `2026-12-03-skeleton.md`): the packaging, the sections and the CLI exist, so this plan now fills the `TODO(kubed-io/hotline#3)` blanks and commits the schema and the example. Revised 2026-12-04 for the backends/agents split (CFG-15, CFG-16, CFG-8, CFG-9, BCK-22, BCK-27) and the research corrections, citing `2026-12-04-mail-and-wake-design.md` §3.12: the config now has a `backends` list of named connections and an `agents` list that names one, and this plan owns the models and the load checks of both. **Replaced 2026-12-04** by the hotline repo's `docs/superpowers/plans/2026-12-04-config-and-cli.md` (PR #28). That plan ports to kubed-mcp 0.10 first, then carries Tasks 2–5 over with #3's patches. Read it, not this one.

# Config and CLI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A config that breaks one of the spec's rules fails the load naming the rule: an unset or empty env reference, a URL with a credential or no HTTP scheme, a `max_wait` below `default_wait`, a `default_agent` that isn't configured, two agents in one namespace with one name, two backends with one name, an agent that names no backend, a placeholder with no value, a `params` key no placeholder uses. At load, each agent resolves into one value of its backend's config model (BCK-27). The repo commits the config's JSON Schema and an example that loads.

**Architecture:** The skeleton declares one class per agent entry. This plan splits it. A *backend config model* is a connection: `BackendConfig` (`name`, `kind`), `HttpBackendConfig` (adds `url`, `auth`, `timeout`) and a kind's own subclass, `OpenAIResponsesConfig` (the skeleton's `OpenAIResponsesAgent`, renamed). An `AgentEntry` is what makes one agent this agent: card fields, `namespace`, `backend`, `params`, and the per-agent settings its backend's kind names in `agent_fields`. All of them live in `kubed/hotline/backends/` (`base.py`, `openai_responses.py`), and `kubed/hotline/config.py` composes the root section: `backends` (each entry typed by the installed backend its `kind` names) and `agents`. One root validator runs every cross-entry rule and calls `resolve(entry, backend)` for each agent, so a bad config fails the load; `BackendRegistry` calls the same `resolve` to hold the values each `Backend` method receives as `agent`. Each other check is a pydantic validator on the model that owns the field. A validator raises `ValueError`, and `kubed-mcp` reports its text under the item's path and source.

**Tech Stack:** Python 3.11+, `kubed-mcp` 0.8 (`load_config`, `config`, `Field`), pydantic 2 (`field_validator`, `model_validator`, `AfterValidator`), pytest.

**Spec:** `wiki/superpowers/specs/package.md` (PKG-6, PKG-7, PKG-10) and `wiki/superpowers/specs/config.md` (CFG-1 to CFG-3, CFG-6 to CFG-12, CFG-14's `namespace` half, CFG-15, CFG-16), and `wiki/superpowers/specs/backends.md` (BCK-22, BCK-27). Reasoning: `wiki/superpowers/plans/2026-12-03-hotline-design.md` §3 and §10 (sub-issue 1), and `wiki/superpowers/plans/2026-12-04-mail-and-wake-design.md` §3.12. What the skeleton built: `wiki/superpowers/plans/2026-12-03-skeleton.md`.

**Build order.** This plan builds first. `2026-12-03-responses-adapter` (sub-issue #5) consumes `OpenAIResponsesConfig`, `BackendConfig`, `resolve` and the new `BackendRegistry` from Tasks 2 and 4, and its test agents are built from them. Merge this plan's Tasks 2 and 4 before starting that plan's Task 2.

**Names chosen here** (the spec leaves them open): `BackendConfig` and `HttpBackendConfig` replace the skeleton's `AgentConfig` and `HttpAgentConfig`; `OpenAIResponsesConfig` replaces `OpenAIResponsesAgent`; `AgentEntry` is new; `resolve(entry, backend) -> BackendConfig` and `url_fields` (the fields that hold placeholders and are checked as URLs) are new. `AgentAuth`, `EnvRef`, `AgentUrl` and `STRICT` keep their names.

**Not in this plan.** CFG-5 (`HotlineTasks`) and the `store` and `tasks` sections are `kubed-mcp`'s and arrive with quick-mcp Epic 8's release (kubed-io/quick-mcp#109); until then a `store:` key fails the load like any unknown key, and CFG-4 keeps its *(proposed)* mark. The `peers` section (CFG-13, CFG-4's `peers`) and `a2a.push_hosts` (CFG-14) belong to a later epic: do not add them here, and a `peers:` key fails the load like any unknown one. The CLI itself is done: `Cli` serves, prints the schema and the help, and exits 2 on a config that doesn't load (`tests/test_main.py`). Which agent `/a2a` serves when `a2a.default_agent` is unset is `A2A.default_agent` (`kubed/hotline/a2a/service.py`, kubed-io/hotline#7); this plan only checks a name that is given. The `a2a` backend's `card_url` (BCK-24) is another backend's config model: it will list itself in its own `url_fields`.

## Global Constraints

- Run everything after `pip install -e ".[test]"`: the backends are entry points, which exist only in an installed distribution (PKG-11).
- Python 3.11 floor: no 3.12+ syntax. `ruff check .` clean at 88 columns.
- No new module or subpackage under `kubed/`. `kubed/hotline/config.py` and `kubed/hotline/backends/` import no FastMCP (`tests/test_main.py::test_schema_loads_no_fastmcp` holds this).
- A check is a validator on the model that owns the field. It raises `ValueError`, and its message never quotes the value: `kubed-mcp` keeps a validator's text as written. A message may name an agent, a backend, a `params` key or a placeholder: those are slugs and identifiers the operator wrote, never a credential.
- Filling a blank deletes its `# TODO(kubed-io/hotline#3): ...` comment. When this plan is done, `grep -rn "hotline#3" kubed/` prints nothing.
- `tests/test_skeleton.py` asserts no blank of this issue. Leave it as it is, but for the renamed classes (Task 2, Step 6).
- Tests load a config with `create_app({...})`, or with `load_config(...)` as `Cli` calls it. A test never calls `cli` with a config that loads: `serve` then runs the server and the test never returns.
- **Env references read `os.environ`.** `kubed-mcp` 0.8 validates the composed model with `model_validate(data)` and no context, so a validator cannot see the `environ` mapping given to `load_config` or to `cli(argv, environ)`. The `hotline` script passes no mapping, so both are `os.environ` there. A test sets a referenced variable with `monkeypatch.setenv`, also when it passes its own `environ` (Review Focus 1).
- Public repo: `example.com` hosts only; no hostnames or personal names.
- `CHANGELOG.md`: only `[Unreleased]`.
- Shared with `2026-12-03-responses-adapter`: this plan builds first and owns `backends/base.py`, `backends/registry.py`, `backends/discovery.py`, `backends/__init__.py`, `components.py` and, in `backends/openai_responses.py`, the config class `OpenAIResponsesConfig` (and its imports). That plan fills the backend class below it. A backend method receives the resolved config as `agent` (BCK-27): the adapter's logic is unchanged, and mostly its types change.

## Review Focus

1. **Open question.** `{env: NAME}` is read from `os.environ`, not from the `environ` mapping a caller hands `load_config` or `cli`. Nothing in `kubed-mcp` 0.8 carries that mapping to a validator. The alternatives each add machinery: a context variable that the `Cli` stand-in would have to set (a feature `upstream/` must not grow), or resolving after the load in `build`, where a failure escapes the exit-2 path. Accept `os.environ`, or ask quick-mcp for `load_config` to pass its `environ` as validation context? (Task 4)
2. A `{env: NAME}` token whose variable is set but empty or blank: the load fails naming `NAME`, rather than sending `Bearer ` with nothing after it. (Task 4)
3. A backend `url` with no scheme (`agents.example.com/responses`) or a non-HTTP one (`ftp://…`): the load fails naming `backends[0].url`, and the value is not in the message. A `{key}` placeholder is not a host character, so an entry is checked with each placeholder read as `x`, and the filled URL is checked again when the agent resolves. (Tasks 2 and 4)
4. `A2A_DEFAULT_AGENT=assistant` with no agent configured: the load fails. The line reads `the root section (env A2A_DEFAULT_AGENT): …`, because the check runs on the composed config, not on the `a2a` section. (Task 3)
5. `config.schema.json` carries every installed backend's fields, and the per-agent ones (`model`, `body`) under `agents`. Generate it in an environment with only `kubed-hotline` installed. (Task 5)
6. **Guesses the spec leaves open** (decide before merging): the resolved value is flat, so a `BackendConfig` also has `title`, `namespace` and `backend` (set only by resolution, and its `name` is the agent's); `AgentEntry` allows extra keys, which the root validator checks against the kind's `agent_fields`; `url_fields` lists the placeholder-bearing fields; `BackendRegistry.line(name, namespace="default")`. (Task 2)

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

### Task 2: Backends and agents: the split, the references and the resolution (CFG-8, CFG-9, CFG-14's `namespace`, CFG-15, CFG-16, BCK-22, BCK-27)

The skeleton's one class per agent becomes two lists. This task builds the shapes and every rule that reads more than one entry; Task 3 checks the sections, Task 4 a connection's credential and URLs. Built first because the other tasks, and the adapter plan, name its classes.

**Files:**
- Modify: `kubed/hotline/backends/base.py` (rename `AgentConfig` to `BackendConfig` and `HttpAgentConfig` to `HttpBackendConfig`; new `AgentEntry`; `Backend.agent_fields`, `Backend.config`'s type)
- Modify: `kubed/hotline/backends/openai_responses.py` (rename `OpenAIResponsesAgent` to `OpenAIResponsesConfig`; add `conversations_url`; nothing below the class but the generic parameter)
- Modify: `kubed/hotline/backends/discovery.py` (the `config` check names `BackendConfig`)
- Modify: `kubed/hotline/backends/registry.py` (`resolve`; `BackendRegistry` and `Line`)
- Modify: `kubed/hotline/backends/__init__.py` (exports)
- Modify: `kubed/hotline/config.py` (`HotlineConfig`: `backends`, `agents`, the root validator)
- Modify: `kubed/hotline/components.py` (`BackendsComponent`)
- Modify: `tests/test_backends.py`, `tests/test_main.py` (the renamed classes)
- Create: `tests/test_config.py`

**Interfaces:**
- Consumes: `kubed.mcp.load_config(*, sections, components, argv, environ)`; `kubed.hotline.config.SECTIONS`, `HotlineConfig`; `kubed.hotline.main.components()` and `create_app(config: Mapping | None)`; `kubed.hotline.backends.discover`.
- Produces:
  - `BackendConfig(name: slug, kind: str)`, plus `title: str | None`, `namespace: str = "default"` and `backend: str | None`, which only resolution sets. `ClassVar url_fields: tuple[str, ...] = ()`: the fields that may hold `{key}` placeholders (CFG-16). `HttpBackendConfig` sets `url_fields = ("url",)`; `OpenAIResponsesConfig` sets `("url", "approvals_url", "conversations_url")`. Both keep `model_config = STRICT`.
  - `OpenAIResponsesConfig.conversations_url: AgentUrl | None = None` (CFG-15, BCK-4). The type `AgentUrl` is Task 4's; until then the field is `str | None`.
  - `Backend.config: ClassVar[type[BackendConfig]]` and `Backend.agent_fields: ClassVar[tuple[str, ...]] = ()` (BCK-22); `OpenAIResponsesBackend.agent_fields = ("model", "body")`.
  - `AgentEntry`: `name` (slug), `title` (the name once validated), `description`, `enabled`, `namespace` (slug, `default`), `backend`, `params: dict[str, str]`, `skills`. `extra="allow"`: the keys beyond these are the per-agent settings, which the root validator checks against `agent_fields`. Its JSON Schema gains every installed kind's `agent_fields` as properties.
  - `resolve(entry: AgentEntry, backend: BackendConfig) -> BackendConfig`, exported from `kubed.hotline.backends`: BCK-27. A copy of the backend entry as its own `config` model, with the agent's per-agent settings applied over it, each `url_fields` value's placeholders filled from `params`, then `name` and `namespace`, and `name`, `title`, `namespace` and `backend` set from the agent. It raises `ValueError` naming the agent.
  - `HotlineConfig.backends: list[<one model per installed kind>]` (`HOTLINE_BACKENDS`, `--backends`) and `HotlineConfig.agents: list[AgentEntry]`. A root validator holds CFG-9, the backend reference and every agent's resolution. Messages: `two backends are named <name>`, `two agents are named <name> in namespace <ns>`, `agent <name> names backend <b>, which is not configured`, `agent <name>: <key> is not a per-agent setting of <kind>`, `agent <name>: placeholder {<key>} has no value`, `agent <name>: params key <key> is used by no placeholder`.
  - `BackendRegistry(backends, agents, kinds, build)`: resolves every agent in its constructor, `.agents` (the `AgentEntry` cards), `.kind(name, namespace="default")`, `.line(name, namespace="default")`. `Line.agent` is the resolved `BackendConfig`; `Line.entry` is the `AgentEntry`.
  - In `tests/test_config.py`: `BACKEND`, `N8N`, `AGENT`, `load(argv=(), environ=None)` and `agents(*entries, backends=(BACKEND,), **sections)`. Tasks 3 and 4 use them.

- [ ] **Step 1: Write the tests**

`tests/test_config.py`:

```python
"""The config: what each section accepts, and what fails the load."""

from __future__ import annotations

import json
from collections.abc import Mapping, Sequence
from typing import Any

import anyio
import pytest
from kubed.mcp import load_config

from kubed.hotline.backends import BackendRegistry, discover, resolve
from kubed.hotline.backends.openai_responses import OpenAIResponsesConfig
from kubed.hotline.config import SECTIONS
from kubed.hotline.main import components, create_app

pytestmark = pytest.mark.unit

BACKEND: dict[str, Any] = {
    "name": "main",
    "kind": "openai_responses",
    "url": "https://agents.example.com/agent-webhook/assistant/responses",
}

# One n8n connection, serving every n8n Agent by its id (CFG-15).
N8N: dict[str, Any] = {
    "name": "n8n",
    "kind": "openai_responses",
    "url": "https://agents.example.com/agent-webhook/{agent_id}/responses",
    "approvals_url": "https://agents.example.com/agent-webhook/{agent_id}/approvals",
    "continuity": "conversation",
}

AGENT: dict[str, Any] = {
    "name": "assistant",
    "description": "General help.",
    "backend": "main",
}


def load(argv: Sequence[str] = (), environ: Mapping[str, str] | None = None):
    """The config as ``hotline`` loads it, without serving: the call ``Cli`` makes."""
    return load_config(
        sections=SECTIONS,
        components=components(),
        argv=list(argv),
        environ=environ or {},
    ).config


def agents(
    *entries: dict[str, Any],
    backends: Sequence[dict[str, Any]] = (BACKEND,),
    **sections: Any,
):
    """The config of a server given ``backends`` and ``entries`` in code."""
    config = {"backends": list(backends), "agents": list(entries), **sections}
    return create_app(config).config


def n8n(name: str, agent_id: str, **more: Any) -> dict[str, Any]:
    return {
        "name": name,
        "description": f"The {name} agent.",
        "backend": "n8n",
        "params": {"agent_id": agent_id},
        **more,
    }


def test_there_are_no_backends_or_agents_by_default() -> None:
    config = load()
    assert (config.backends, config.agents) == ([], [])


def test_backends_and_agents_load_from_env_as_json() -> None:
    environ = {
        "HOTLINE_BACKENDS": json.dumps([BACKEND]),
        "HOTLINE_AGENTS": json.dumps([AGENT]),
    }
    config = load(environ=environ)
    assert [b.name for b in config.backends] == ["main"]
    assert [a.name for a in config.agents] == ["assistant"]


def test_a_backend_takes_its_kinds_model_and_defaults() -> None:
    (backend,) = agents(backends=[BACKEND]).backends
    assert type(backend) is OpenAIResponsesConfig
    assert (backend.continuity, backend.approvals_url, backend.conversations_url) == (
        "previous_response_id",
        None,
        None,
    )
    assert (backend.model, backend.body, backend.stream) == (None, {}, False)
    assert (backend.auth.type, backend.auth.header) == ("none", "Authorization")
    assert backend.timeout == 300


@pytest.mark.parametrize(
    ("change", "where"),
    [
        ({"modle": "gpt-5"}, r"backends\[0\]\.modle"),
        ({"kind": "nonesuch"}, r"backends\[0\]"),
        ({"timeout": 0}, r"backends\[0\]\.timeout"),
        ({"continuity": "session"}, r"backends\[0\]\.continuity"),
        ({"name": "Main"}, r"backends\[0\]\.name"),
    ],
)
def test_a_bad_backend_field_fails_naming_it(change: dict[str, Any], where: str) -> None:
    with pytest.raises(ValueError, match=where):
        agents(backends=[{**BACKEND, **change}])


def test_an_agent_takes_the_spec_defaults() -> None:
    (agent,) = agents(AGENT).agents
    assert (agent.title, agent.enabled, agent.skills) == ("assistant", True, [])
    assert (agent.namespace, agent.params) == ("default", {})


def test_a_title_given_is_kept() -> None:
    assert agents({**AGENT, "title": "Assistant"}).agents[0].title == "Assistant"


@pytest.mark.parametrize("name", ["Assistant", "-a", "a-", "a_b", "x" * 65, ""])
def test_a_name_off_the_slug_rule_fails(name: str) -> None:
    with pytest.raises(ValueError, match=r"agents\[0\]\.name"):
        agents({**AGENT, "name": name})


def test_an_agent_must_name_a_configured_backend() -> None:
    with pytest.raises(
        ValueError, match="agent assistant names backend nobody, which is not configured"
    ):
        agents({**AGENT, "backend": "nobody"})
    with pytest.raises(ValueError, match=r"agents\[0\]\.backend"):
        agents({"name": "assistant", "description": "No backend."})


def test_two_backends_with_one_name_fail_naming_it() -> None:
    with pytest.raises(ValueError, match="two backends are named main"):
        agents(backends=[BACKEND, {**BACKEND, "timeout": 5}])


def test_two_agents_with_one_name_fail_naming_it() -> None:
    with pytest.raises(ValueError, match="two agents are named assistant"):
        agents(AGENT, {**AGENT, "description": "Another."})


def test_one_name_in_two_namespaces_is_two_agents() -> None:
    config = agents(AGENT, {**AGENT, "namespace": "ops"})
    assert [(a.namespace, a.name) for a in config.agents] == [
        ("default", "assistant"),
        ("ops", "assistant"),
    ]


def test_an_agent_sets_only_what_its_kind_allows() -> None:
    config = agents({**AGENT, "model": "gpt-5", "body": {"tools": []}})
    assert resolve(config.agents[0], config.backends[0]).model == "gpt-5"
    with pytest.raises(
        ValueError,
        match="agent assistant: timeout is not a per-agent setting of openai_responses",
    ):
        agents({**AGENT, "timeout": 5})


def test_the_agents_setting_wins_over_the_backends() -> None:
    backend = {**BACKEND, "model": "gpt-4.1", "body": {"top_p": 1}}
    config = agents(
        AGENT,
        {**AGENT, "name": "other", "model": "gpt-5", "body": {"tools": []}},
        backends=[backend],
    )
    plain, other = (resolve(a, config.backends[0]) for a in config.agents)
    assert (plain.model, plain.body) == ("gpt-4.1", {"top_p": 1})
    assert (other.model, other.body) == ("gpt-5", {"tools": []})
    assert config.backends[0].model == "gpt-4.1", "the entry itself is not changed"


def test_one_backend_serves_many_agents_by_params() -> None:
    config = agents(n8n("assistant", "abc123"), n8n("ops", "def456"), backends=[N8N])
    first, second = (resolve(a, config.backends[0]) for a in config.agents)
    assert first.url == "https://agents.example.com/agent-webhook/abc123/responses"
    assert second.approvals_url == (
        "https://agents.example.com/agent-webhook/def456/approvals"
    )
    assert type(first) is OpenAIResponsesConfig
    assert (first.name, first.title, first.backend) == ("assistant", "assistant", "n8n")
    assert first.continuity == "conversation"
    assert config.backends[0].url.endswith("/{agent_id}/responses"), "entry unchanged"


def test_name_and_namespace_fill_placeholders_after_params() -> None:
    backend = {**BACKEND, "url": "https://agents.example.com/{namespace}/{name}/r"}
    config = agents({**AGENT, "namespace": "ops"}, backends=[backend])
    assert resolve(config.agents[0], config.backends[0]).url == (
        "https://agents.example.com/ops/assistant/r"
    )
    pinned = {**AGENT, "params": {"name": "other"}}
    config = agents(pinned, backends=[backend])
    assert resolve(config.agents[0], config.backends[0]).url.endswith("/other/r")


def test_a_placeholder_with_no_value_fails_naming_the_agent_and_key() -> None:
    with pytest.raises(ValueError, match=r"agent assistant: placeholder \{agent_id\}"):
        agents({**n8n("assistant", "abc123"), "params": {}}, backends=[N8N])


def test_a_params_key_no_placeholder_uses_fails_naming_it() -> None:
    entry = {**AGENT, "params": {"team": "ops"}}
    with pytest.raises(ValueError, match="agent assistant: params key team is used by"):
        agents(entry)


def test_the_filled_url_is_checked_and_never_echoed() -> None:
    backend = {**BACKEND, "url": "https://{host}/responses"}
    entry = {**AGENT, "params": {"host": "bot:hunter2@agents.example.com"}}
    with pytest.raises(ValueError, match="agent assistant: url must not embed") as raised:
        agents(entry, backends=[backend])
    assert "hunter2" not in str(raised.value)


def test_the_registry_hands_each_call_the_resolved_config() -> None:
    config = agents(n8n("assistant", "abc123"), n8n("ops", "def456"), backends=[N8N])

    async def build(cls: type) -> object:
        return cls(None)

    registry = BackendRegistry(config.backends, config.agents, discover(), build)
    assert [a.name for a in registry.agents] == ["assistant", "ops"]
    assert registry.kind("ops") is discover()["openai_responses"]

    async def run() -> None:
        line = await registry.line("ops")
        assert line.agent.url.endswith("/def456/responses")
        assert line.entry.name == "ops"
        with pytest.raises(KeyError):
            await registry.line("ops", "elsewhere")

    anyio.run(run)


def test_every_backend_model_forbids_unknown_keys_and_hides_input() -> None:
    from kubed.hotline.backends import (
        AgentAuth,
        AgentEntry,
        BackendConfig,
        EnvRef,
        HttpBackendConfig,
    )

    models = (BackendConfig, HttpBackendConfig, AgentAuth, EnvRef, OpenAIResponsesConfig)
    for model in models:
        assert model.model_config["extra"] == "forbid", model
        assert model.model_config["hide_input_in_errors"] is True, model
    # An agent's extra keys are its kind's agent_fields, which the root checks.
    assert AgentEntry.model_config["extra"] == "allow"
    assert AgentEntry.model_config["hide_input_in_errors"] is True
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_config.py -v`
Expected: FAIL at import: `ImportError: cannot import name 'resolve'`.

- [ ] **Step 3: Split the models in `kubed/hotline/backends/base.py`**

Rename `AgentConfig` to `BackendConfig` and `HttpAgentConfig` to `HttpBackendConfig` throughout the module (the `TypeVar` `A` is bound to `BackendConfig`; `Backend.config: ClassVar[type[BackendConfig]] = BackendConfig`). Reword their docstrings: a backend config model is a connection, one entry of `backends`; a backend subclasses it, narrows `kind` to a `Literal` of its own, and adds its own fields.

`BackendConfig` keeps `name` and `kind`; remove `title`, `description`, `enabled` and `skills`, and the title-default TODO (it moves to `AgentEntry`). Fix the `name` description to `Unique across the backends.` Add, after `kind`:

```python
    title: str | None = Field(None, description="Set when an agent resolves it.")
    namespace: str = Field("default", description="Set when an agent resolves it.")
    backend: str | None = Field(None, description="Set when an agent resolves it.")

    # The fields that may hold {key} placeholders (CFG-16) and are checked as URLs.
    url_fields: ClassVar[tuple[str, ...]] = ()
```

`HttpBackendConfig` gains `url_fields: ClassVar[tuple[str, ...]] = ("url",)`.

In `Backend`, add after `config`:

```python
    agent_fields: ClassVar[tuple[str, ...]] = ()
    """The fields of ``config`` an agent entry may set for itself (BCK-22)."""
```

Add `AgentEntry`, after `HttpBackendConfig`:

```python
def _agent_properties(schema: dict[str, Any]) -> None:
    """Every installed kind's agent_fields are properties of an agent in the schema."""
    from .discovery import discover  # discovery imports this module

    properties = schema.setdefault("properties", {})
    for backend in discover().values():
        fields = backend.config.model_json_schema()["properties"]
        for name in backend.agent_fields:
            properties.setdefault(name, fields[name])


class AgentEntry(BaseModel):
    """One entry of the config's ``agents``: what makes this agent itself (CFG-8).

    The keys beyond these are the per-agent settings of its backend's kind
    (``Backend.agent_fields``): the root section rejects any other.
    """

    model_config = ConfigDict(
        extra="allow", hide_input_in_errors=True, json_schema_extra=_agent_properties
    )

    name: str = Field(pattern=SLUG, description="Unique within its namespace.")
    title: str | None = Field(None, description="Display name; the name when unset.")
    description: str = Field(description="What callers and models route by.")
    enabled: bool = Field(
        True, description="A disabled agent is listed offline and refuses messages."
    )
    namespace: str = Field(
        "default", pattern=SLUG, description="The agent's namespace (MAIL-1)."
    )
    backend: str = Field(description="The name of the backends entry that carries it.")
    params: dict[str, str] = Field(
        default_factory=dict, description="Values for the backend's {key} placeholders."
    )
    skills: list[AgentSkill] = Field(
        default_factory=list, description="A2A skills; one default when empty."
    )

    @model_validator(mode="after")
    def _title_defaults_to_name(self) -> Self:
        if self.title is None:
            self.title = self.name
        return self
```

Imports: `Self`, `model_validator`. (`EnvRef` and `AgentAuth` stay where they are.) Leave their and `HttpBackendConfig`'s `# TODO(kubed-io/hotline#3)` comments: Task 4 fills them.

In `backends/discovery.py`, replace `AgentConfig` with `BackendConfig` (the import, the `issubclass` check and its message `config must subclass BackendConfig`).

In `backends/openai_responses.py`: rename the class `OpenAIResponsesConfig`, with docstring `A connection to a Responses endpoint, or one agent resolved against it.`; set `url_fields = ("url", "approvals_url", "conversations_url")` as a `ClassVar`; add the field after `approvals_url`:

```python
    conversations_url: str | None = Field(
        None,
        description="Where a first turn makes a conversation (BCK-4): OpenAI's "
        "/v1/conversations. n8n needs none.",
    )
```

and in the backend class `agent_fields = ("model", "body")`, `config = OpenAIResponsesConfig`, `Backend[OpenAIResponsesConfig]`, and every annotation `agent: OpenAIResponsesConfig`. Nothing else changes.

- [ ] **Step 4: `resolve` and the registry in `kubed/hotline/backends/registry.py`**

Imports: `re`, `from pydantic import ValidationError`, `from .base import AgentEntry, BackendConfig, Backend, ...`, `from .discovery import discover`. Add before `Line`:

```python
_PLACEHOLDER = re.compile(r"\{(\w+)\}")


def resolve(
    entry: AgentEntry,
    backend: BackendConfig,
    kinds: Mapping[str, type[Backend]] | None = None,
) -> BackendConfig:
    """BCK-27: the backend entry as one agent's own value of its ``config`` model.

    The agent's per-agent settings go over the entry's, each URL field's ``{key}``
    placeholders are filled from the agent's ``params``, then its ``name`` and
    ``namespace`` (CFG-16), and the card's ``name``, ``title``, ``namespace`` and
    the backend's name are set beside them. Raises ``ValueError`` naming the agent;
    a message never quotes a value.
    """
    kind = (kinds or discover())[backend.kind]
    who = f"agent {entry.name}"
    extra = dict(entry.model_extra or {})
    for key in extra:
        if key not in kind.agent_fields:
            raise ValueError(
                f"{who}: {key} is not a per-agent setting of {backend.kind}"
            )
    values = {"name": entry.name, "namespace": entry.namespace, **entry.params}
    data = {
        **dict(backend),
        **extra,
        "name": entry.name,
        "title": entry.title,
        "namespace": entry.namespace,
        "backend": backend.name,
    }
    used: set[str] = set()

    def fill(found: re.Match[str]) -> str:
        key = found.group(1)
        if key not in values:
            raise ValueError(f"{who}: placeholder {{{key}}} has no value")
        used.add(key)
        return values[key]

    for field in type(backend).url_fields:
        if isinstance(data.get(field), str):
            data[field] = _PLACEHOLDER.sub(fill, data[field])
    for key in entry.params:
        if key not in used:
            raise ValueError(f"{who}: params key {key} is used by no placeholder")
    try:
        return type(backend).model_validate(data)
    except ValidationError as exc:
        why = "; ".join(
            f"{'.'.join(str(p) for p in e['loc'])} {e['msg']}" for e in exc.errors()
        )
        raise ValueError(f"{who}: {why}") from None
```

(`kinds` lets the registry pass the kinds it was given; `or discover()` is for the config's root validator.) In `Line`, `agent: BackendConfig` and a new `entry: AgentEntry`. Replace `BackendRegistry`:

```python
class BackendRegistry:
    """The configured agents, each resolved against its backend (BCK-27).

    A backend is built on the first use of an agent of its kind, so a kind nobody
    configured is never built. A resolution that fails raises here, at load.
    """

    def __init__(
        self,
        backends: Sequence[BackendConfig],
        agents: Sequence[AgentEntry],
        kinds: Mapping[str, type[Backend]],
        build: Build,
    ) -> None:
        named = {backend.name: backend for backend in backends}
        self._entries = {(a.namespace, a.name): a for a in agents}
        self._resolved = {
            (a.namespace, a.name): resolve(a, named[a.backend], kinds) for a in agents
        }
        self._kinds = kinds
        self._build = build

    @property
    def agents(self) -> tuple[AgentEntry, ...]:
        """The cards, in the order configured."""
        return tuple(self._entries.values())

    def kind(self, name: str, namespace: str = "default") -> type[Backend]:
        """The backend class of the agent, unbuilt. ``KeyError``."""
        return self._kinds[self._resolved[namespace, name].kind]

    async def line(self, name: str, namespace: str = "default") -> Line:
        """The agent, resolved, and its backend, built. ``KeyError``."""
        agent = self._resolved[namespace, name]
        entry = self._entries[namespace, name]
        return Line(agent, entry, await self._build(self._kinds[agent.kind]))
```

`Line`'s methods are unchanged: they hand `self.agent` to the backend.

In `backends/__init__.py`: import and export `AgentEntry`, `BackendConfig`, `HttpBackendConfig` and `resolve`; drop `AgentConfig` and `HttpAgentConfig`.

- [ ] **Step 5: The root section in `kubed/hotline/config.py`, and the component**

Imports: `from typing import Annotated, Any, Literal, Self, Union`, `from pydantic import BaseModel, Field, model_validator`, and `from .backends import STRICT, AgentEntry, discover, resolve`.

Replace `_agent_entry` and `AgentEntry = …`:

```python
def _backend_entry() -> Any:
    """What one entry of ``backends`` is: the ``config`` of whichever installed
    backend its ``kind`` names, so each kind's own fields are validated and in the
    schema."""
    models = tuple(backend.config for backend in discover().values())
    if len(models) == 1:
        return models[0]
    return Annotated[Union[models], Field(discriminator="kind")]  # noqa: UP007


BackendEntry = _backend_entry()
```

In `HotlineConfig`, update the docstring (`The root section: the connections and the agents this hub fronts.`), add `backends` before `agents`, and type `agents` as `list[AgentEntry]`:

```python
    backends: list[BackendEntry] = Item(
        default_factory=list,
        doc="The named connections, as a YAML list or a JSON array. An entry's kind "
        "names an installed backend, which adds its own fields.",
        env="HOTLINE_BACKENDS",
        arg="--backends",
    )
    agents: list[AgentEntry] = Item(
        default_factory=list,
        doc="The configured agents, as a YAML list or a JSON array. Each names a "
        "backend, and its params fill that backend's {key} placeholders.",
        env="HOTLINE_AGENTS",
        arg="--agents",
    )
```

Replace the CFG-9 TODO comment with:

```python
    @model_validator(mode="after")
    def _entries_hold_together(self) -> Self:
        """CFG-9, the backend reference, and every agent's resolution (BCK-27)."""
        named: dict[str, Any] = {}
        for backend in self.backends:
            if backend.name in named:
                raise ValueError(f"two backends are named {backend.name}")
            named[backend.name] = backend
        seen: set[tuple[str, str]] = set()
        for agent in self.agents:
            if (agent.namespace, agent.name) in seen:
                raise ValueError(
                    f"two agents are named {agent.name} in namespace {agent.namespace}"
                )
            seen.add((agent.namespace, agent.name))
            backend = named.get(agent.backend)
            if backend is None:
                raise ValueError(
                    f"agent {agent.name} names backend {agent.backend}, "
                    "which is not configured"
                )
            resolve(agent, backend)
        return self
```

Leave the `default_agent` TODO for Task 3. A backend, an agent and a namespace are slugs, so no message quotes a secret.

In `kubed/hotline/components.py`, `BackendsComponent`: `agents = tuple(getattr(section, "agents", ()))`, `backends = tuple(getattr(section, "backends", ()))`, `BackendRegistry(backends, agents, kinds, lambda cls: resolve(mcp, cls))` (the lambda's `resolve` is `upstream.routes.resolve`: import it as `resolve_backend` to keep the two apart), and `health` reports each agent's backend kind:

```python
        kinds = {b.name: b.kind for b in getattr(section, "backends", ())}
        return {
            agent.name: {
                "kind": kinds.get(agent.backend),
                "status": "online" if agent.enabled else "offline",
            }
            for agent in getattr(section, "agents", ())
        }
```

- [ ] **Step 6: Update the skeleton-era tests that name the old classes**

Run: `grep -rnE "AgentConfig|HttpAgentConfig|OpenAIResponsesAgent|BackendRegistry\(" tests`. In `tests/test_backends.py` rename `AgentConfig` to `BackendConfig`, `HttpAgentConfig` to `HttpBackendConfig` (the `EchoAgent` stand-in becomes `EchoConfig`), build its config as a `backends` entry plus an `agents` entry that names it, and pass `(backends, agents, kinds, build)` to `BackendRegistry`. In `tests/test_main.py` the schema test asserts `"OpenAIResponsesConfig" in schema["$defs"]`. Change names and shape only: no new assertion.

- [ ] **Step 7: Run to verify they pass**

Run: `ruff check . && pytest tests/test_config.py tests/test_backends.py tests/test_main.py tests/test_skeleton.py -v`
Expected: PASS

- [ ] **Step 8: Commit**

```bash
git add kubed/hotline/backends kubed/hotline/config.py kubed/hotline/components.py tests/test_config.py tests/test_backends.py tests/test_main.py
git commit -m "feat: backends are named connections and agents choose one, resolved at load (CFG-15, CFG-16, BCK-27)"
```

---

### Task 3: The sections' checks (CFG-1, CFG-6, CFG-7)

**Files:**
- Modify: `kubed/hotline/config.py` (`HotlineServing`, `HubSettings`, `HotlineConfig`)
- Modify: `tests/test_config.py`

**Interfaces:**
- Consumes: Task 2's `BACKEND`, `AGENT`, `load` and `agents`; `kubed.hotline.config.SECTIONS`, `HubSettings`, `A2ASettings`, `HotlineConfig`.
- Produces:
  - `HotlineServing` sets `model_config = STRICT`. The skeleton left it with `kubed-mcp`'s `extra="forbid"` alone, and CFG-1 asks every Hotline section for `hide_input_in_errors` too.
  - `HubSettings` refuses `max_wait < default_wait`: `max_wait must be at least default_wait`.
  - `HotlineConfig`, on the composed config, refuses an `a2a.default_agent` that no agent has: `a2a.default_agent names no configured agent`.

- [ ] **Step 1: Write the tests**

In `tests/test_config.py`, add `from kubed.hotline.config import A2ASettings, HotlineConfig, HubSettings` (merge with the `SECTIONS` import), and this table after `N8N`:

```python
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
```

Append:

```python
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
Expected: five FAIL. `test_every_section_forbids_unknown_keys_and_hides_input` fails with `KeyError: 'hide_input_in_errors'` on `HotlineServing`. Four fail with `DID NOT RAISE`: the three `test_max_wait_below_default_wait_fails` cases and `test_default_agent_must_name_a_configured_agent`. The rest PASS: they pin what the skeleton's sections already do (CFG-6's and CFG-7's fields, each item's env var and flag).

- [ ] **Step 3: Fill the two blanks in `kubed/hotline/config.py`, and make `HotlineServing` strict**

In `HotlineServing`, after the docstring: `model_config = STRICT`.

In `HubSettings`, in place of the `# TODO(kubed-io/hotline#3): CFG-6, …` comment:

```python
    @model_validator(mode="after")
    def _max_wait_covers_default_wait(self) -> Self:
        if self.max_wait < self.default_wait:
            raise ValueError("max_wait must be at least default_wait")
        return self
```

In `HotlineConfig`, in place of the `default_agent` TODO comment:

```python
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

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest tests/test_config.py tests/test_main.py tests/test_skeleton.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/config.py tests/test_config.py
git commit -m "feat: the config refuses max_wait below default_wait and an unknown default agent"
```

---

### Task 4: A connection's checks (CFG-2, CFG-3, CFG-15's URL fields)

**Files:**
- Modify: `kubed/hotline/backends/base.py` (`AgentAuth`, `HttpBackendConfig`; new `AgentUrl`)
- Modify: `kubed/hotline/backends/__init__.py` (export `AgentUrl`)
- Modify: `kubed/hotline/backends/openai_responses.py` (the types of `OpenAIResponsesConfig.approvals_url` and `conversations_url`, and the import; nothing else)
- Test: `tests/test_config.py`

**Interfaces:**
- Consumes: Task 2's `BACKEND`, `N8N`, `AGENT`, `load` and `agents`; `kubed.hotline.backends`: `AgentAuth`, `EnvRef`, `HttpBackendConfig`.
- Produces:
  - `kubed.hotline.backends.AgentUrl = Annotated[str, AfterValidator(_http_url)]`: an `http` or `https` URL with a host and no userinfo, each `{key}` placeholder read as `x` (CFG-16: the filled URL is checked again when an agent resolves, because `resolve` validates the filled value as the same model). A backend's config model uses it for any endpoint field. Messages: `must not embed a credential: put it in auth` (checked first) and `must be an http or https URL`.
  - `HttpBackendConfig.url: AgentUrl`; `OpenAIResponsesConfig.approvals_url` and `conversations_url: AgentUrl | None`.
  - `AgentAuth.token` is a `SecretStr` or `None` once validated: an `EnvRef` is replaced by the variable's value from `os.environ`. Messages: `environment variable <NAME> is not set`, `environment variable <NAME> is empty`, and on the model `auth type <type> needs a token`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_config.py`, add `from pydantic import SecretStr` after the `kubed.mcp` import, and append:

```python
BEARER_REF = {"type": "bearer", "token": {"env": "ASSISTANT_TOKEN"}}


def with_auth(auth: dict[str, Any]) -> dict[str, Any]:
    return {**BACKEND, "auth": auth}


def test_an_env_reference_resolves_and_never_shows(monkeypatch) -> None:
    monkeypatch.setenv("ASSISTANT_TOKEN", "tok-123")
    config = agents(AGENT, backends=[with_auth(BEARER_REF)])
    token = config.backends[0].auth.token
    assert isinstance(token, SecretStr)
    assert token.get_secret_value() == "tok-123"
    assert "tok-123" not in repr(config)
    assert "tok-123" not in config.model_dump_json()


def test_an_env_reference_in_hotline_backends_resolves(monkeypatch) -> None:
    monkeypatch.setenv("ASSISTANT_TOKEN", "tok-123")
    entry = json.dumps([with_auth(BEARER_REF)])
    token = load(environ={"HOTLINE_BACKENDS": entry}).backends[0].auth.token
    assert token.get_secret_value() == "tok-123"


def test_a_resolved_agent_keeps_the_secret(monkeypatch) -> None:
    monkeypatch.setenv("ASSISTANT_TOKEN", "tok-123")
    config = agents(AGENT, backends=[with_auth(BEARER_REF)])
    resolved = resolve(config.agents[0], config.backends[0])
    assert resolved.auth.token.get_secret_value() == "tok-123"


def test_a_literal_token_is_a_secret() -> None:
    auth = {"type": "header", "header": "X-Api-Key", "token": "tok-456"}
    token = agents(AGENT, backends=[with_auth(auth)]).backends[0].auth.token
    assert isinstance(token, SecretStr)
    assert token.get_secret_value() == "tok-456"


def test_an_unset_env_reference_fails_naming_the_variable(monkeypatch) -> None:
    monkeypatch.delenv("ASSISTANT_TOKEN", raising=False)
    with pytest.raises(
        ValueError, match="environment variable ASSISTANT_TOKEN is not set"
    ):
        agents(AGENT, backends=[with_auth(BEARER_REF)])


@pytest.mark.parametrize("value", ["", "  "])
def test_an_empty_env_reference_fails(monkeypatch, value: str) -> None:
    monkeypatch.setenv("ASSISTANT_TOKEN", value)
    with pytest.raises(
        ValueError, match="environment variable ASSISTANT_TOKEN is empty"
    ):
        agents(AGENT, backends=[with_auth(BEARER_REF)])


@pytest.mark.parametrize(
    "auth", [{"type": "bearer"}, {"type": "header"}, {"type": "bearer", "token": ""}]
)
def test_bearer_and_header_need_a_token(auth: dict[str, str]) -> None:
    with pytest.raises(ValueError, match=r"backends\[0\]\.auth .*needs a token"):
        agents(AGENT, backends=[with_auth(auth)])


URL_FIELDS = ["url", "approvals_url", "conversations_url"]
CONVERSATIONS = "https://openai.example.com/v1/conversations"


@pytest.mark.parametrize("field", URL_FIELDS)
def test_a_url_with_userinfo_fails_without_echoing_it(field: str) -> None:
    bad = {**BACKEND, field: "https://bot:hunter2@agents.example.com/x"}
    with pytest.raises(ValueError, match="put it in auth") as raised:
        agents(AGENT, backends=[bad])
    assert f"backends[0].{field}" in str(raised.value)
    assert "hunter2" not in str(raised.value)


@pytest.mark.parametrize("field", URL_FIELDS)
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
        agents(AGENT, backends=[{**BACKEND, field: url}])
    assert f"backends[0].{field}" in str(raised.value)


def test_a_placeholder_is_fine_in_a_url_field_and_in_the_host() -> None:
    entry = {**BACKEND, "url": "https://{agent_id}.example.com/{agent_id}/r"}
    config = agents(backends=[entry])
    assert config.backends[0].url.startswith("https://{agent_id}")


def test_a_conversations_url_is_a_backend_setting_not_an_agents() -> None:
    config = agents(
        AGENT,
        backends=[{**BACKEND, "conversations_url": CONVERSATIONS}],
    )
    resolved = resolve(config.agents[0], config.backends[0])
    assert resolved.conversations_url == CONVERSATIONS
    with pytest.raises(ValueError, match="conversations_url is not a per-agent setting"):
        agents({**AGENT, "conversations_url": "https://x.example.com/c"})
```

An agent-less config with a placeholder backend loads: a placeholder is only filled for an agent.

- [ ] **Step 2: Run to verify which fail**

Run: `pytest tests/test_config.py -v`
Expected: FAIL for the two `test_an_env_reference_…` tests and `test_a_resolved_agent_keeps_the_secret` (the token is still an `EnvRef`), and with `DID NOT RAISE` for the unset and empty references, `test_bearer_and_header_need_a_token`, and the URL tests. The literal-token and the conversations-url tests PASS already.

- [ ] **Step 3: Fill the blanks in `kubed/hotline/backends/base.py`**

Imports: add `import os` and `from urllib.parse import urlsplit`; add `Annotated` to the `typing` import; add `AfterValidator` and `field_validator` to the `pydantic` import.

After `AuthType`:

```python
_PLACEHOLDER = re.compile(r"\{(\w+)\}")


def _http_url(value: str) -> str:
    """CFG-3. Neither message quotes the value: it may hold a credential.

    A ``{key}`` placeholder (CFG-16) is read as ``x``: an entry is checked as it is
    written, and each agent's filled URL is checked again when it resolves.
    """
    parts = urlsplit(_PLACEHOLDER.sub("x", value))
    if "@" in parts.netloc:
        raise ValueError("must not embed a credential: put it in auth")
    if parts.scheme not in ("http", "https") or not parts.hostname:
        raise ValueError("must be an http or https URL")
    return value


# A backend's endpoint: http or https, with a host and no userinfo.
AgentUrl = Annotated[str, AfterValidator(_http_url)]
```

(`import re` too. `registry.py` imports `_PLACEHOLDER` from `.base` instead of defining it.)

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

The message names the variable, never its content. `_resolve` returns a `SecretStr` unchanged, so validating a loaded entry a second time, as `resolve` does, changes nothing.

In `HttpBackendConfig`, delete the `# TODO(kubed-io/hotline#3): CFG-3, …` comment and change the field: `url: AgentUrl = Field(description="The agent's endpoint.")`.

In `backends/__init__.py`, add `AgentUrl` to the `.base` import and to `__all__`.

In `backends/openai_responses.py`, add `AgentUrl` to the `.base` import and change two types: `approvals_url: AgentUrl | None = Field(` and `conversations_url: AgentUrl | None = Field(`.

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest`
Expected: PASS. `grep -rn "hotline#3" kubed/` prints nothing.

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends tests/test_config.py
git commit -m "feat: backend entries resolve env-referenced tokens and refuse a URL with a credential or no HTTP scheme"
```

---

### Task 5: The committed schema, the example config, docs and spec marks (CFG-10, CFG-11, CFG-12, CFG-15)

**Files:**
- Create: `config.schema.json` (generated: `hotline schema > config.schema.json`)
- Create: `examples/config.yaml`
- Modify: `CHANGELOG.md` (`[Unreleased]`), `AGENTS.md` (two Layout rows, three Learned invariants)
- Modify (wiki submodule): `wiki/superpowers/specs/package.md`, `wiki/superpowers/specs/config.md`
- Test: `tests/test_main.py`, `tests/test_config.py`

**Interfaces:**
- Consumes: `kubed.hotline.main.cli(argv, environ) -> int`; Task 2's `load`; Task 4's env references.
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

In `tests/test_config.py`, add `import pathlib` after `import json` (`resolve` is already imported), add this constant after `pytestmark`, and append the test:

```python
EXAMPLE = pathlib.Path(__file__).resolve().parent.parent / "examples" / "config.yaml"
```

```python
def test_the_example_config_loads(monkeypatch) -> None:
    monkeypatch.setenv("ASSISTANT_TOKEN", "a")
    monkeypatch.setenv("OPENAI_API_KEY", "b")
    config = load(["--config-file", str(EXAMPLE)])
    n8n, openai = config.backends
    assert (n8n.name, openai.name) == ("n8n", "openai")
    assert n8n.continuity == "conversation"
    assert n8n.auth.token.get_secret_value() == "a"
    assert openai.conversations_url.endswith("/v1/conversations")
    names = [(a.namespace, a.name) for a in config.agents]
    assert names == [("default", "assistant"), ("default", "ops"), ("default", "researcher")]
    # One n8n backend serves two agents, by params.agent_id (CFG-15, CFG-16).
    assistant, ops, researcher = (
        resolve(agent, next(b for b in config.backends if b.name == agent.backend))
        for agent in config.agents
    )
    assert assistant.approvals_url.endswith("/abc123/approvals")
    assert ops.url.endswith("/def456/responses")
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

# Connections. One entry serves every agent that names it; a {key} in a URL is filled
# from the agent's params, then from its name and namespace.
backends:
# n8n standalone Agents behind their webhook channel, one per agent id.
- name: n8n
  kind: openai_responses
  url: https://agents.example.com/agent-webhook/{agent_id}/responses
  approvals_url: https://agents.example.com/agent-webhook/{agent_id}/approvals
  continuity: conversation    # n8n ignores previous_response_id (BCK-29)
  auth:
    type: bearer
    token:
      env: ASSISTANT_TOKEN    # read from the environment at load
  # n8n serves no stream, background or cancel: leave those unset.
# An OpenAI-style Responses endpoint. OpenAI never makes a conversation, so Hotline
# does, once per context, at conversations_url.
- name: openai
  kind: openai_responses
  url: https://openai.example.com/v1/responses
  conversations_url: https://openai.example.com/v1/conversations
  continuity: conversation
  auth:
    type: bearer
    token:
      env: OPENAI_API_KEY

# Agents. Each names a backend; model and body may also be set here, and win.
agents:
- name: assistant
  title: Assistant
  description: General-purpose assistant with the team's tools and workflows.
  backend: n8n
  params:
    agent_id: abc123
  skills:
  - id: general
    name: General assistant
    description: Answers questions and runs the configured tools and workflows.
- name: ops
  description: Reads the cluster's state and answers questions about it.
  backend: n8n
  params:
    agent_id: def456
- name: researcher
  description: Research agent that answers with sources.
  backend: openai
  model: gpt-5
  body:                       # merged into every request body; Hotline's own keys win
    instructions: Answer with sources.
    tools: []
```

Generate the schema, in an environment with no other backend installed: `hotline schema > config.schema.json`.

`CHANGELOG.md`, under `[Unreleased]`:

```markdown
### Added

- **Config file, env and flags** for `backends`, `agents`, `hub` and `a2a` (`examples/config.yaml`): a backend is a named connection, an agent names one and fills its `{key}` placeholders with `params`. Tokens are read from env references.
- **`hotline schema`** prints the config's JSON Schema (`config.schema.json`).

### Changed

- **The image sets no `TRANSPORT`, `HOST` or `PORT`**, so a mounted `config.yaml` decides how it serves.
```

`AGENTS.md`, Layout table, two rows after the `scripts/generate_wiki.py` row:

```markdown
| `config.schema.json` | The config's JSON Schema, generated: `hotline schema > config.schema.json`. A test fails when it is stale |
| `examples/config.yaml` | An example config that loads. A test holds it |
```

`AGENTS.md`, three bullets at the end of **Learned invariants**:

```markdown
- **A config check is a validator that quotes no value.** It goes on the model that owns the
  field and raises `ValueError`; `kubed-mcp` keeps its text as written. A check that reads two
  sections or two entries goes on the root section, which the composed config subclasses. An `{env: NAME}`
  reference reads `os.environ`, so a test sets it with `monkeypatch.setenv`.
- **A backend's methods get the resolved config, never an entry.** `resolve(entry, backend)`
  (BCK-27) fills the placeholders and applies the agent's `agent_fields`; the root validator
  runs it at load, so an unresolvable agent never boots.
- **A test never serves.** `cli([...])` with a config that loads runs the server and never
  returns. Load with `create_app({...})`, or with `load_config(...)` as `Cli` calls it.
```

Wiki: drop *(proposed)* from PKG-6, PKG-7, PKG-10, CFG-1 to CFG-3, CFG-6 to CFG-12, CFG-15, CFG-16, BCK-22 and BCK-27. CFG-4 (its `store` and `tasks` half, and `peers`), CFG-5, CFG-13 and CFG-14 keep it.

- [ ] **Step 4: Run the full check**

Run: `ruff check . && pytest && python scripts/generate_wiki.py --check && hotline --help`
Expected: PASS, and the help lists `--backends  (env HOTLINE_BACKENDS)` and `--agents  (env HOTLINE_AGENTS)`.

- [ ] **Step 5: Commit (wiki first, then the repo)**

```bash
git -C wiki add superpowers/specs/package.md superpowers/specs/config.md
git -C wiki commit -m "spec: the config's checks, schema and example shipped (PKG-6/7/10, CFG-1-3, CFG-6-12, CFG-15/16, BCK-22/27)"
git add config.schema.json examples/config.yaml CHANGELOG.md AGENTS.md tests/test_main.py tests/test_config.py wiki
git commit -m "feat: commit config.schema.json and examples/config.yaml"
```

---

## Spec coverage

| Requirement | Task |
|---|---|
| PKG-6, PKG-7, PKG-10 | 1 (done with the skeleton) |
| CFG-1 | The skeleton (`STRICT` on its own models); 3 (`HotlineServing`, and a test over every section); 2 (a test over the backend models; `AgentEntry` allows extras and the root checks them) |
| CFG-2 | 4 |
| CFG-3 | 4 (`url`, `approvals_url`, `conversations_url`, placeholders read as `x`; the filled URL is checked by 2's resolution) |
| CFG-4 | The skeleton (`serving`, `telemetry`, `delivery`, `hub`, `a2a`, `agents`); 2 (`backends`); `store`, `tasks` wait on quick-mcp#109; `peers` is a later epic and is not planned here |
| CFG-6 | The skeleton (fields); 3 (`max_wait >= default_wait`, each item's env var and flag) |
| CFG-7 | The skeleton (fields); 3 (`default_agent` check) |
| CFG-8 | 2 (`AgentEntry`, `backend` reference, `agent_fields`, `title` default); 4 (`auth.token`, URLs on the backend) |
| CFG-9 | 2 (two backends; two agents in one namespace) |
| CFG-10 | The skeleton (`upstream.cli.Cli`); pinned in 5 |
| CFG-11 | The skeleton (`hotline schema`); 5 (the committed file and its drift test) |
| CFG-12 | The skeleton (exit 2, each line prefixed `hotline: `, `tests/test_main.py`); 5 (the example loads) |
| CFG-14 | `namespace` on an agent entry: 2. `a2a.push_hosts` is a later epic (with `peers`) |
| CFG-15 | 2 (`backends`, per-kind models, `conversations_url`, JSON env and flag); 5 (the example: one `n8n` backend, two agents; an OpenAI backend) |
| CFG-16 | 2 (`resolve`: fill order, unfilled placeholder, unused `params` key); 4 (the filled URL checked) |
| BCK-22 | 2 (`Backend.config: type[BackendConfig]`, `Backend.agent_fields`; `url_fields` is this plan's addition) |
| BCK-27 | 2 (`resolve`, `BackendRegistry`, `Line.agent`) |
