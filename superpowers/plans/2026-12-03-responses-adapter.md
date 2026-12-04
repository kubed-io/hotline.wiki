> **History.** Planned 2026-12-03 from the spec. Revised the same day after the skeleton was built (see `2026-12-03-skeleton.md`): the domain types, the `Backend` interface, discovery and the registry exist, so this plan now fills the three `NotImplementedError` blanks of `OpenAIResponsesBackend` and adds what they need. Revised 2026-12-04 for the backends/agents split and the research corrections of OpenAI's API reference and n8n's source, citing `2026-12-04-mail-and-wake-design.md` §3.12: a backend method now receives the agent resolved against its backend entry (BCK-27), and the plan adds `conversations_url` (BCK-4), the extra stream events and keepalives (BCK-5), the approval `reason` field (BCK-10), and n8n's channel limits (BCK-29). **Replaced 2026-12-04** by the hotline repo's `docs/superpowers/plans/2026-12-04-responses-adapter.md` (PR #29). That plan carries Tasks 1–10 over with #5's patches and adds the `Group` port. Read it beside this one.

# OpenAI Responses Adapter Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** One brand-agnostic `openai_responses` backend that turns a message or an approval answer into a `TurnResult`, against n8n Agents and OpenAI alike, chosen by per-agent settings.

**Architecture:** The skeleton declares the interface. `kubed.hotline.backends.Backend` (`backends/base.py`) is an ABC with one instance per kind, built by the container, so `OpenAIResponsesBackend.__init__` takes the shared `httpx2.AsyncClient` and holds no agent. Every method is handed the agent's *resolved config* (BCK-27), an `OpenAIResponsesConfig`: the backend entry with the agent's `model` and `body` applied and its `{key}` placeholders filled, plus the agent's `name` and `title`. `2026-12-03-config-and-cli` builds it, so the adapter's logic still receives one object and mostly its types changed. This plan adds `backends/sanitize.py` (redaction), `backends/mapping.py` (a pure mapping from a Responses API body to a `TurnResult`) and the bodies of `send`, `answer` and `cancel`. The backend touches no store, bus, Docket or config section. The hub (kubed-io/hotline#6) reaches it through `BackendRegistry.line(name)` and stores what it returns.

**Tech Stack:** Python 3.11+, httpx2, anyio, pydantic 2, Starlette (mock servers), pytest with pytest-asyncio (`asyncio_mode = "auto"`).

**Build order.** `2026-12-03-config-and-cli` (sub-issue #3) builds first: this plan imports its `OpenAIResponsesConfig` (the skeleton's `OpenAIResponsesAgent`, renamed, with `conversations_url` added), `BackendConfig`, `AgentEntry`, `resolve` and the new `BackendRegistry(backends, agents, kinds, build)`. Start this plan's Task 2 only after that plan's Tasks 2 and 4 have merged.

**Spec:** `wiki/superpowers/specs/backends.md` (BCK-2 to BCK-19, BCK-27, BCK-29) and the adapter's part of `wiki/superpowers/specs/domain.md` (DOM-5 to DOM-7's helpers, and the three DOM-8 fields the adapter reads). Provider facts: `wiki/superpowers/plans/2026-12-03-hotline-design.md` §5, as corrected in `wiki/superpowers/specs/backends.md` (BCK-4, BCK-5, BCK-10, BCK-16, BCK-29); sub-issue 3 in §10. What the skeleton built: `wiki/superpowers/plans/2026-12-03-skeleton.md`.

**Not in this plan.** The interface, discovery and the registry (BCK-1, BCK-20 to BCK-23, BCK-27): built with the skeleton and `2026-12-03-config-and-cli`, held by `tests/test_backends.py` and `tests/test_config.py`. Resuming a stream from its `sequence_number` (BCK-5 names the cursor; the adapter records it, nothing reads it yet). Task and context records in the store (DOM-8, DOM-9, kubed-io/hotline#4). The A2A and MCP wire spellings of states and parts. Deleting the context record on BCK-17: the adapter returns `forget_context=True` and the hub deletes it. The hub's own redaction of every backend's `status_message` (BCK-15's other half, kubed-io/hotline#6).

## Global Constraints

- Run everything after `pip install -e ".[test]"`: a backend is an entry point, which exists only in an installed distribution (PKG-11).
- New modules: `kubed/hotline/domain/ids.py`, `kubed/hotline/backends/sanitize.py`, `kubed/hotline/backends/mapping.py`. No new subpackage, so `[tool.setuptools].packages` stays as it is.
- `kubed/hotline/backends/` imports nothing from `kubed.mcp`, `kubed.hotline.config`, the hub or a store. It imports `httpx2`, `anyio` and `pydantic`, which `pyproject.toml` already declares.
- The signatures are the skeleton's and stay: `send(agent, task, text, *, progress=None)`, `answer(agent, task, input_id, approve, reason, *, progress=None)`, `cancel(agent, task)`, where `agent` is the resolved `OpenAIResponsesConfig` (BCK-27). `progress` is `backends.Progress`, awaited with the agent's text so far. Don't change `backends/base.py`, `backends/registry.py` or `backends/discovery.py`: `2026-12-03-config-and-cli` owns them.
- One `OpenAIResponsesBackend` serves every agent of its kind, concurrently. `self` holds the client and nothing about an agent or a call.
- Filling a blank deletes its `raise NotImplementedError(...)`, and `_ISSUE` goes with the last one (Task 8). After Task 8, `grep -rn "hotline#5" kubed/` prints nothing. `tests/test_skeleton.py` and `tests/test_backends.py` assert no blank of this issue: leave both as they are.
- Provider differences are fields of the config (`continuity`, `approvals_url`, `conversations_url`, `body`, `stream`): nothing reads the host or path of `url` to choose a behaviour.
- An n8n item's `url` is never requested; only `approvals_url` joined with the part after `/approvals/` is.
- Every `status_message` passes `redact` before a `TurnResult` leaves the backend. The hub will also redact every backend's `status_message` before it stores one (BCK-15, kubed-io/hotline#6); the adapter doing it too is defence in depth.
- Tests touch no network: `httpx2.ASGITransport`, the test-only `StreamingASGITransport`, or `httpx2.MockTransport`. Every host is under `example.com`. A test's agent is a real `OpenAIResponsesConfig`, from `openai_agent()` or `n8n_agent()` in `tests/mock_backends.py`, built as the registry's `resolve` builds one (a backend's fields plus the agent's `name` and `title`); only the task is a fake.
- Python 3.11 floor, `ruff check .` clean. The PR takes the `no changelog` label: nothing a user can reach until the hub wires it in.
- Shared with `2026-12-03-config-and-cli`, which builds first: both plans edit `kubed/hotline/backends/openai_responses.py`. That plan owns the config class `OpenAIResponsesConfig` and its imports; this one changes the imports it needs and everything below the class. The adapter does not rely on that plan's checks: it names an agent by `agent.title or agent.name`, takes `auth.token` only when it is a `SecretStr`, and its test agents carry a literal `SecretStr`.
- **n8n's webhook channel (BCK-29) serves only `POST …/responses` and `POST …/approvals/…`.** It ignores `previous_response_id` and `background`, always answers `status: completed`, and mints response ids nothing can fetch. So no code path of this plan sends an n8n entry a cancel (BCK-16) or a poll (BCK-18); both keyed on `body.background` and on an unfinished status, which an n8n entry never has. Tasks 8 and 9 hold this with `N8nMock`. The adapter reads no host or brand to decide it.

## Review Focus

1. An n8n approval `url` with no `/approvals/` segment, an empty path after it, or a `..` segment (percent-encoded too): the turn fails naming the item, and nothing is requested. (Task 4)
2. A gateway's non-JSON error (`502` with an HTML body): the turn fails with `the agent answered HTTP 502`, not a parse crash. (Task 3)
3. An SSE stream that closes before `response.completed`: the turn fails with `the agent's stream ended before the response finished`. (Task 7)
4. An answer for an `input_id` that is not pending (typo or already answered): `UnknownInputError`, and the agent is not called. (Task 6)
5. OpenAI's `arguments` arriving as a JSON string: the prompt shows `{"env": "prod"}`, not an escaped string. (Task 4)
6. Two agents of one kind in flight at once: one backend instance serves both, so the response id a cancel needs lives in the exchange's own `_Seen`, never on `self`. (Tasks 5 and 8)
7. A first turn on `continuity: conversation` with `conversations_url` set: one `POST <conversations_url>`, then the turn with `conversation` and never `previous_response_id`; the next turn makes no conversation. A failed turn after the conversation was made keeps its id as the cursor. (Task 5)
8. An OpenAI approval answer under `continuity: conversation` sends `conversation`, not `previous_response_id`: BCK-10 words the answer with `previous_response_id`, BCK-4 says never both. (Task 6)

---

### Task 1: Domain helpers: ids, timestamps and an agent's message (DOM-5, DOM-6)

The domain's types exist (`kubed/hotline/domain/`). What is missing is the three helpers that make one.

**Files:**
- Create: `kubed/hotline/domain/ids.py`
- Modify: `kubed/hotline/domain/content.py` (`agent_message`), `kubed/hotline/domain/__init__.py` (exports)
- Test: `tests/test_domain.py`

**Interfaces:**
- Consumes: `kubed.hotline.domain.Message` and `TextPart`.
- Produces, all exported from `kubed.hotline.domain`:
  - `utc_now() -> str`: now, as ISO-8601 UTC ending in `Z`.
  - `new_id(prefix: str) -> str`: `f"{prefix}_{uuid4().hex}"`.
  - `agent_message(text: str) -> Message`: role `agent`, one `TextPart`, a new `msg_` id, timestamped now.

- [ ] **Step 1: Write the failing tests**

`tests/test_domain.py`:

```python
"""The domain's helpers: ids, timestamps and an agent's message."""

from __future__ import annotations

import re

import pytest

from kubed.hotline.domain import TextPart, agent_message, new_id, utc_now

pytestmark = pytest.mark.unit

TIMESTAMP = r"\d{4}-\d\d-\d\dT\d\d:\d\d:\d\d(\.\d+)?Z"


def test_utc_now_is_iso_8601_ending_in_z() -> None:
    assert re.fullmatch(TIMESTAMP, utc_now())


def test_new_id_is_prefixed_and_unique() -> None:
    first, second = new_id("tsk"), new_id("tsk")
    assert re.fullmatch(r"tsk_[0-9a-f]{32}", first)
    assert first != second


def test_agent_message() -> None:
    message = agent_message("Hello")
    assert message.role == "agent"
    assert message.parts == [TextPart(text="Hello")]
    assert message.message_id.startswith("msg_")
    assert agent_message("x").message_id != agent_message("x").message_id
    assert re.fullmatch(TIMESTAMP, message.created_at)
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_domain.py -v`
Expected: FAIL with `ImportError: cannot import name 'agent_message' from 'kubed.hotline.domain'`.

- [ ] **Step 3: Implement**

`kubed/hotline/domain/ids.py`:

```python
"""Ids and timestamps, as every record and message writes them."""

from __future__ import annotations

from datetime import UTC, datetime
from uuid import uuid4


def utc_now() -> str:
    """Now, as ISO-8601 UTC ending in ``Z``."""
    return datetime.now(UTC).isoformat().replace("+00:00", "Z")


def new_id(prefix: str) -> str:
    """A fresh id: ``<prefix>_<32 hex digits>``."""
    return f"{prefix}_{uuid4().hex}"
```

In `kubed/hotline/domain/content.py`, add `from .ids import new_id, utc_now` after the pydantic import, and after `Message`:

```python
def agent_message(text: str) -> Message:
    """A message from the agent holding ``text``, with a new id, timestamped now."""
    return Message(
        message_id=new_id("msg"),
        role="agent",
        parts=[TextPart(text=text)],
        created_at=utc_now(),
    )
```

In `kubed/hotline/domain/__init__.py`, import `agent_message` from `.content` and `new_id`, `utc_now` from `.ids`, and add the three names at the end of `__all__`.

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest tests/test_domain.py tests/test_skeleton.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/domain/ids.py kubed/hotline/domain/content.py kubed/hotline/domain/__init__.py tests/test_domain.py
git commit -m "feat: domain helpers for ids, timestamps and an agent's message"
```

---

### Task 2: Redaction, and the fakes the backend tests share (BCK-15)

**Files:**
- Create: `kubed/hotline/backends/sanitize.py`
- Create: `tests/mock_backends.py` (fakes only; Task 5 adds the mock servers)
- Test: `tests/test_backend_sanitize.py`

**Interfaces:**
- Consumes: `kubed.hotline.backends`: `AgentAuth`, `BackendTask`, `TurnResult`; `kubed.hotline.backends.openai_responses.OpenAIResponsesConfig`; `kubed.hotline.domain`: `PendingInput`, `TextPart`.
- Produces, in `sanitize.py`: `redact(text: str, secrets: Iterable[str] = ()) -> str`. URL userinfo becomes `***@`, then each non-empty secret, longest first, becomes `***`.
- Produces, in `tests/mock_backends.py`:
  - `FakeTask(task_id="tsk_1", backend_state={}, pending_inputs=[])`: a dataclass that satisfies `backends.BackendTask`.
  - `openai_agent(**overrides) -> OpenAIResponsesConfig`, the resolved config of an agent (BCK-27), not an entry: `url="http://openai.example.com/v1/responses"`, bearer `sk-test`, `title="Assistant"`.
  - `n8n_agent(**overrides) -> OpenAIResponsesConfig`: `url="http://n8n.example.com/agent-webhook/assistant/responses"`, `continuity="conversation"`, `approvals_url="http://n8n.example.com/agent-webhook/assistant/approvals"`, bearer `n8n-token`, `title="Assistant"`.
  - `bearer(token) -> AgentAuth` and `text(result: TurnResult) -> str | None` (the agent message's text, or `None`).

- [ ] **Step 1: Write the fakes and the failing tests**

`tests/mock_backends.py`:

```python
"""Fakes for the backend tests. No network: every host is under example.com."""

from __future__ import annotations

from dataclasses import dataclass, field
from typing import Any

from pydantic import SecretStr

from kubed.hotline.backends import AgentAuth, TurnResult
from kubed.hotline.backends.openai_responses import OpenAIResponsesConfig
from kubed.hotline.domain import PendingInput, TextPart


@dataclass
class FakeTask:
    """The part of a task a backend reads (``backends.BackendTask``)."""

    task_id: str = "tsk_1"
    backend_state: dict[str, Any] = field(default_factory=dict)
    pending_inputs: list[PendingInput] = field(default_factory=list)


def bearer(token: str) -> AgentAuth:
    return AgentAuth(type="bearer", token=SecretStr(token))


def openai_agent(**overrides: Any) -> OpenAIResponsesConfig:
    """An agent resolved against an OpenAI-style backend, as ``OpenAIMock`` serves it.

    A resolved config (BCK-27) has a backend's fields and the agent's ``name`` and
    ``title``: no description, which is a card field the backend never sees.
    """
    entry: dict[str, Any] = {
        "name": "assistant",
        "title": "Assistant",
        "kind": "openai_responses",
        "url": "http://openai.example.com/v1/responses",
        "auth": bearer("sk-test"),
    }
    return OpenAIResponsesConfig(**{**entry, **overrides})


def n8n_agent(**overrides: Any) -> OpenAIResponsesConfig:
    """An n8n standalone Agent behind its webhook channel, as ``N8nMock`` serves it."""
    entry: dict[str, Any] = {
        "name": "assistant",
        "title": "Assistant",
        "kind": "openai_responses",
        "url": "http://n8n.example.com/agent-webhook/assistant/responses",
        "continuity": "conversation",
        "approvals_url": "http://n8n.example.com/agent-webhook/assistant/approvals",
        "auth": bearer("n8n-token"),
    }
    return OpenAIResponsesConfig(**{**entry, **overrides})


def text(result: TurnResult) -> str | None:
    """The text of a result's agent message, or None when it has none."""
    if result.message is None:
        return None
    return "".join(p.text for p in result.message.parts if isinstance(p, TextPart))
```

`tests/test_backend_sanitize.py`:

```python
"""Redaction, and the fakes the backend tests share."""

from __future__ import annotations

import pytest
from mock_backends import FakeTask, n8n_agent, openai_agent

from kubed.hotline.backends import BackendTask
from kubed.hotline.backends.openai_responses import OpenAIResponsesConfig
from kubed.hotline.backends.sanitize import redact

pytestmark = pytest.mark.unit


def test_redact_strips_userinfo_and_secrets() -> None:
    text = "POST https://bot:hunter2@agents.example.com/r failed: tok-123 (tok-123)"
    assert redact(text, ["tok-123"]) == (
        "POST https://***@agents.example.com/r failed: *** (***)"
    )


def test_redact_takes_the_longest_secret_first() -> None:
    assert redact("key abc-123", ["abc", "abc-123"]) == "key ***"


def test_redact_leaves_other_text_and_ignores_an_empty_secret() -> None:
    assert redact("nothing here") == "nothing here"
    assert redact("x", [""]) == "x"


def test_the_fakes_are_what_a_backend_is_handed() -> None:
    assert isinstance(FakeTask(), BackendTask)
    for agent in (openai_agent(), n8n_agent(stream=True)):
        assert type(agent) is OpenAIResponsesConfig
        assert agent.auth.token.get_secret_value()
    assert n8n_agent().continuity == "conversation"
    assert openai_agent(model="gpt-5").model == "gpt-5"
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_sanitize.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.hotline.backends.sanitize'`.

- [ ] **Step 3: Implement `kubed/hotline/backends/sanitize.py`**

```python
"""Taking credentials out of text a caller may read (BCK-15)."""

from __future__ import annotations

import re
from collections.abc import Iterable

# The userinfo of a URL: everything between ``://`` and the ``@`` before the host.
USERINFO = re.compile(r"(?<=://)[^/\s'\"]+@")


def redact(text: str, secrets: Iterable[str] = ()) -> str:
    """``text`` with URL userinfo as ``***@`` and each secret as ``***``."""
    text = USERINFO.sub("***@", text)
    for secret in sorted({s for s in secrets if s}, key=len, reverse=True):
        text = text.replace(secret, "***")
    return text
```

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest tests/test_backend_sanitize.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/sanitize.py tests/mock_backends.py tests/test_backend_sanitize.py
git commit -m "feat: redact URL userinfo and secrets from a backend's messages"
```

---

### Task 3: Mapping a response to a turn (BCK-6, BCK-17's mapping)

**Files:**
- Create: `kubed/hotline/backends/mapping.py`
- Test: `tests/test_backend_mapping.py`

**Interfaces:**
- Consumes: `kubed.hotline.domain`: `TaskState`, `Artifact`, `DataPart`, Task 1's `agent_message` and `new_id`; `kubed.hotline.backends.base.TurnResult`; Task 2's fakes. `OpenAIResponsesConfig` is imported under `TYPE_CHECKING` only: `openai_responses.py` imports this module.
- Produces:
  - `failed(prior: Mapping[str, Any], message: str) -> TurnResult`: state `failed`, `status_message=message`, `backend_state=dict(prior)`, `cursor=prior.get("cursor")`. A failed turn loses neither the state nor the cursor.
  - `map_response(agent: OpenAIResponsesConfig, data: Mapping[str, Any], prior: Mapping[str, Any]) -> TurnResult`: BCK-6's table, with these choices:
    - The new `backend_state` is `prior` with `response_id` and `conversation_id` replaced when the body has them, `cursor` set from whichever `agent.continuity` names (kept from `prior` when the body has none), and `approvals` rebuilt for this result's pending inputs (`{}` when it has none). `conversation` may be `{"id": …}` or a string. Every result carries this state and this cursor.
    - `queued`, `in_progress` and `cancelled` map to `submitted`, `working` and `cancelled`, with no message.
    - `failed` maps to `failed` with `error.message`, or `the agent's response failed` without one. Any status outside BCK-6's table maps to `failed` with `the agent's response has no known status`.
    - `completed`: `output_text` chunks within a `message` item concatenate, items join with `"\n\n"`, and the result has no message when no item has text. Each item that is not `message`, `reasoning`, `mcp_list_tools` or an approval becomes `Artifact(artifact_id=item["id"] or new_id("art"), name=item["type"], parts=[DataPart(data=item, mime_type="application/json")], metadata={"type": item["type"]})`.
    - `incomplete` maps to `failed` with `f"incomplete: {reason}"`.
  - `map_error(status_code: int, body: bytes, prior: Mapping[str, Any]) -> TurnResult`: the error shape gives `failed(prior, f"{code}: {message}")`, or the message alone without a code. A `404` with code `conversation_not_found` gives `forget_context=True`, an empty `backend_state`, no cursor, and `the agent no longer has this conversation (conversation_not_found): start a new conversation`. A body that is not the error shape gives `failed(prior, f"the agent answered HTTP {status_code}")`.

- [ ] **Step 1: Write the failing tests**

`tests/test_backend_mapping.py`:

```python
"""A Responses API body, and its error, as a turn."""

from __future__ import annotations

import json

import pytest
from mock_backends import n8n_agent, openai_agent

from kubed.hotline.backends.mapping import map_error, map_response
from kubed.hotline.domain import TaskState, TextPart

pytestmark = pytest.mark.unit

MSG = {
    "type": "message",
    "id": "msg_a",
    "role": "assistant",
    "content": [
        {"type": "output_text", "text": "Hel"},
        {"type": "output_text", "text": "lo"},
    ],
}


def resp(status: str = "completed", output: tuple | list = (), **extra) -> dict:
    return {
        "id": "resp_1",
        "object": "response",
        "status": status,
        "output": list(output),
        **extra,
    }


def test_completed_joins_message_text_and_keeps_tool_items_as_artifacts() -> None:
    bye = {**MSG, "id": "msg_b", "content": [{"type": "output_text", "text": "Bye"}]}
    call = {"type": "mcp_call", "id": "mcp_1", "name": "deploy", "output": "ok"}
    tools = {"type": "mcp_list_tools", "id": "mcpl_1", "server_label": "docs"}
    reasoning = {"type": "reasoning", "id": "rs_1"}
    result = map_response(
        openai_agent(), resp(output=[reasoning, tools, MSG, call, bye]), {}
    )
    assert result.state is TaskState.COMPLETED
    assert result.message.parts == [TextPart(text="Hello\n\nBye")]
    (artifact,) = result.artifacts
    assert (artifact.artifact_id, artifact.name) == ("mcp_1", "mcp_call")
    assert artifact.metadata == {"type": "mcp_call"}
    assert (artifact.parts[0].data, artifact.parts[0].mime_type) == (
        call,
        "application/json",
    )


def test_completed_with_no_message_has_none() -> None:
    result = map_response(openai_agent(), resp(), {})
    assert result.state is TaskState.COMPLETED
    assert result.message is None


@pytest.mark.parametrize(
    ("status", "state"),
    [
        ("queued", TaskState.SUBMITTED),
        ("in_progress", TaskState.WORKING),
        ("cancelled", TaskState.CANCELLED),
    ],
)
def test_status_maps_to_state(status: str, state: TaskState) -> None:
    result = map_response(openai_agent(), resp(status), {})
    assert result.state is state
    assert result.backend_state["response_id"] == "resp_1"


def test_incomplete_and_failed_carry_their_reason() -> None:
    details = {"reason": "max_output_tokens"}
    incomplete = map_response(
        openai_agent(), resp("incomplete", incomplete_details=details), {}
    )
    assert (incomplete.state, incomplete.status_message) == (
        TaskState.FAILED,
        "incomplete: max_output_tokens",
    )
    error = {"code": "server_error", "message": "boom"}
    failed = map_response(openai_agent(), resp("failed", error=error), {})
    assert (failed.state, failed.status_message) == (TaskState.FAILED, "boom")


def test_an_unknown_status_fails() -> None:
    result = map_response(openai_agent(), resp("paused"), {})
    assert (result.state, result.status_message) == (
        TaskState.FAILED,
        "the agent's response has no known status",
    )


def test_the_cursor_follows_continuity() -> None:
    data = resp(output=[MSG], conversation={"id": "conv_1"})
    stale = {"approvals": {"old": {"kind": "openai", "path": None}}}
    by_id = map_response(openai_agent(), data, stale)
    assert by_id.cursor == "resp_1"
    assert by_id.backend_state == {
        "cursor": "resp_1",
        "response_id": "resp_1",
        "conversation_id": "conv_1",
        "approvals": {},
    }
    assert map_response(n8n_agent(), data, {}).cursor == "conv_1"
    as_string = resp(output=[MSG], conversation="conv_2")
    assert map_response(n8n_agent(), as_string, {}).cursor == "conv_2"
    kept = map_response(n8n_agent(), resp(output=[MSG]), {"cursor": "conv_0"})
    assert kept.cursor == "conv_0"
    assert kept.backend_state["cursor"] == "conv_0"


def test_an_error_body_fails_with_its_code_and_message_and_keeps_the_state() -> None:
    error = {
        "type": "invalid_request_error",
        "code": "unsupported_parameter",
        "param": "stream",
        "message": "Unsupported parameter: stream",
    }
    body = json.dumps({"error": error}).encode()
    result = map_error(400, body, {"cursor": "conv_1"})
    assert result.state is TaskState.FAILED
    assert not result.forget_context
    assert result.status_message == (
        "unsupported_parameter: Unsupported parameter: stream"
    )
    assert (result.backend_state, result.cursor) == ({"cursor": "conv_1"}, "conv_1")


def test_a_lost_conversation_tells_the_caller_to_start_over() -> None:
    error = {"code": "conversation_not_found", "message": "Conversation not found"}
    body = json.dumps({"error": error}).encode()
    result = map_error(404, body, {"cursor": "conv_gone"})
    assert result.state is TaskState.FAILED
    assert result.forget_context
    assert (result.backend_state, result.cursor) == ({}, None)
    assert "start a new conversation" in result.status_message


def test_a_non_json_error_names_the_status() -> None:
    result = map_error(502, b"<html>Bad Gateway</html>", {})
    assert (result.state, result.status_message) == (
        TaskState.FAILED,
        "the agent answered HTTP 502",
    )
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_mapping.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.hotline.backends.mapping'`.

- [ ] **Step 3: Implement `failed`, `map_response` and `map_error`** as specified above. Approval items are Task 4's: here they are left out of the artifacts and otherwise ignored.

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest tests/test_backend_mapping.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/mapping.py tests/test_backend_mapping.py
git commit -m "feat: map Responses API bodies and errors to a TurnResult"
```

---

### Task 4: Approval items become pending inputs (BCK-7, BCK-8, BCK-9)

**Files:**
- Modify: `kubed/hotline/backends/mapping.py`
- Test: `tests/test_backend_mapping.py`

**Interfaces:**
- Consumes: Task 3's `map_response`; `kubed.hotline.domain.PendingInput`.
- Produces:
  - `approval_path(url: str) -> str | None`: the rest of `url` after its first `/approvals/` (query included), or `None` when there is no such segment, no path follows it, or a path segment is `..` once percent-decoded.
  - `map_response` collects approval items before it settles `completed` or `incomplete`: the state is `input_required`, the message is kept and no artifact is made. Each item gives `PendingInput(input_id=item["id"], kind="approval", options=["approve", "reject"], …)` and `backend_state["approvals"][input_id] = {"kind": "openai" | "n8n", "path": str | None}`: `mcp_approval_request` is `openai` with no path, `approval_request` is `n8n` with `approval_path(item["url"])`.
  - Prompt: `` f"{agent.title or agent.name} asks to run `{display_name or name}` with {args}" ``, where `args` is `arguments` as written when it is a string, else `json.dumps(arguments)`; with no arguments it ends after the closing backtick.
  - Metadata: `{"tool": name}`, plus `"session_scope": supports_session_approval` for n8n.
  - Failures, each `failed` with no pending input and `approvals` empty: `f"agent {agent.name} sent an approval request but has no approvals_url to answer it on"`, and `f"approval request {item_id} has no usable /approvals/ path"`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_backend_mapping.py`, change two imports:

```python
from mock_backends import n8n_agent, openai_agent, text

from kubed.hotline.backends.mapping import approval_path, map_error, map_response
```

Append:

```python
OPENAI_ITEM = {
    "type": "mcp_approval_request",
    "id": "mcpr_1",
    "name": "deploy",
    "arguments": '{"env": "prod"}',
    "server_label": "ops",
}
PUBLIC = "https://n8n-public.example.com/agent-webhook/assistant/approvals"


def n8n_item(i: int, url: str | None = None) -> dict:
    return {
        "type": "approval_request",
        "id": f"call-{i}",
        "name": "send_email",
        "display_name": "Send email",
        "arguments": {"to": "ana@example.com"},
        "supports_session_approval": True,
        "url": url or f"{PUBLIC}/run-7/call-{i}",
    }


def test_each_n8n_approval_is_a_pending_input_and_the_message_is_kept() -> None:
    data = resp(output=[MSG, n8n_item(1), n8n_item(2)], conversation={"id": "conv_1"})
    result = map_response(n8n_agent(), data, {})
    assert result.state is TaskState.INPUT_REQUIRED
    assert text(result) == "Hello"
    assert result.artifacts == []
    first, second = result.pending_inputs
    assert (first.input_id, second.input_id) == ("call-1", "call-2")
    assert (first.kind, first.options) == ("approval", ["approve", "reject"])
    assert first.prompt == (
        'Assistant asks to run `Send email` with {"to": "ana@example.com"}'
    )
    assert first.metadata == {"tool": "send_email", "session_scope": True}
    assert result.backend_state["approvals"] == {
        "call-1": {"kind": "n8n", "path": "run-7/call-1"},
        "call-2": {"kind": "n8n", "path": "run-7/call-2"},
    }


def test_an_openai_approval_shows_its_json_arguments_as_written() -> None:
    result = map_response(openai_agent(), resp(output=[OPENAI_ITEM]), {})
    (pending,) = result.pending_inputs
    assert pending.prompt == 'Assistant asks to run `deploy` with {"env": "prod"}'
    assert pending.metadata == {"tool": "deploy"}
    assert result.backend_state["approvals"] == {
        "mcpr_1": {"kind": "openai", "path": None}
    }
    bare = resp(output=[{**OPENAI_ITEM, "arguments": ""}])
    (pending,) = map_response(openai_agent(), bare, {}).pending_inputs
    assert pending.prompt == "Assistant asks to run `deploy`"


def test_a_prompt_names_the_agent_by_its_name_without_a_title() -> None:
    untitled = openai_agent(name="ops-bot", title=None)
    (pending,) = map_response(untitled, resp(output=[OPENAI_ITEM]), {}).pending_inputs
    assert pending.prompt.startswith("ops-bot asks to run `deploy`")


def test_approvals_come_before_incomplete() -> None:
    data = resp("incomplete", output=[OPENAI_ITEM], incomplete_details={"reason": "x"})
    assert map_response(openai_agent(), data, {}).state is TaskState.INPUT_REQUIRED


def test_an_n8n_approval_without_approvals_url_fails_naming_the_setting() -> None:
    result = map_response(openai_agent(), resp(output=[n8n_item(1)]), {})
    assert result.state is TaskState.FAILED
    assert "approvals_url" in result.status_message
    assert result.pending_inputs == []
    assert result.backend_state["approvals"] == {}


@pytest.mark.parametrize(
    "url",
    [
        "https://n8n-public.example.com/agent-webhook/assistant/run-7/call-1",
        "https://n8n.example.com/approvals/",
        "https://n8n.example.com/approvals/run-7/../../admin",
        "https://n8n.example.com/approvals/run-7/%2e%2e/admin",
    ],
)
def test_an_approval_url_without_a_usable_path_fails(url: str) -> None:
    result = map_response(n8n_agent(), resp(output=[n8n_item(1, url)]), {})
    assert result.state is TaskState.FAILED
    assert "call-1" in result.status_message
    assert result.pending_inputs == []


def test_approval_path() -> None:
    base = "https://x.example.com"
    assert approval_path(f"{base}/agent-webhook/a/approvals/run-7/call-1") == (
        "run-7/call-1"
    )
    assert approval_path(f"{base}/approvals/run/c?sig=1") == "run/c?sig=1"
    assert approval_path(f"{base}/a/run") is None
    assert approval_path(f"{base}/approvals/?sig=1") is None
    assert approval_path(f"{base}/approvals/run/../../x") is None
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_mapping.py -v`
Expected: FAIL with `ImportError: cannot import name 'approval_path'`.

- [ ] **Step 3: Implement `approval_path` and the approval collection in `map_response`.**

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest tests/test_backend_mapping.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/mapping.py tests/test_backend_mapping.py
git commit -m "feat: n8n and OpenAI approval items become pending inputs"
```

---

### Task 5: Sending a turn (BCK-2, BCK-3, BCK-4, BCK-14, BCK-15, BCK-17 end to end)

**Files:**
- Modify: `kubed/hotline/backends/openai_responses.py` (the imports, three helpers, `send`, `_exchange`, `_request`)
- Create: `tests/streaming_asgi.py`
- Modify: `tests/mock_backends.py` (the two mock agents and `client_for`)
- Test: `tests/test_backend_send.py`

**Interfaces:**
- Consumes: the skeleton's `OpenAIResponsesBackend(client: httpx2.AsyncClient)`, `OpenAIResponsesConfig`, `BackendTask`, `Progress`, `TurnResult`; Task 2's `redact`; Tasks 3 and 4's `failed`, `map_response`, `map_error`.
- Produces, in `openai_responses.py`:
  - `auth_headers(agent: OpenAIResponsesConfig) -> dict[str, str]`: BCK-2. Empty for `auth.type == "none"` or a token that is not a `SecretStr`.
  - `request_body(agent: OpenAIResponsesConfig, input: str | list[dict[str, Any]], cursor: str | None) -> dict[str, Any]`: BCK-3 and BCK-4.
  - `OpenAIResponsesBackend.send(agent, task, text, *, progress=None)`: posts `request_body(agent, text, cursor)` to `agent.url`, where `cursor` is `task.backend_state.get("cursor")`. BCK-4: under `continuity: conversation` with `agent.conversations_url` set and no cursor yet, it first makes a conversation with `POST <conversations_url>` (the agent's auth, body `{}`), reads its `id`, and sends that as `conversation` from this first turn on; the id is also the cursor and `conversation_id` of the exchange's `prior` state, so a turn that fails after it keeps it. A failure of that `POST` is a failed turn, mapped like any other (`map_error`, a timeout, a transport error). The key is never `previous_response_id` alongside `conversation`: `request_body` sets one key, the continuity's name.
  - `_exchange(agent, task, url, body, progress, *, prior=None) -> TurnResult`: every request of this and later tasks goes through it. `prior` is the state a failed result keeps: `task.backend_state` unless `send` passes one that already holds a new conversation. It never raises for what the agent or the network did, and its result's `status_message` is redacted.
- Produces, in `tests/`:
  - `tests/streaming_asgi.py`: `StreamingASGITransport(app)`. `httpx2.ASGITransport` buffers the whole body until the app returns, so no SSE event would reach the adapter before the end; this one hands each chunk over as it is sent. Task 7 needs it, and `client_for` imports it now.
  - `client_for(app, streaming=False) -> httpx2.AsyncClient`. Use it as `async with client_for(mock.app) as client:` inside the test, never in a fixture: the streaming transport must be entered and left in the test's own task.
  - `N8nMock()` and `OpenAIMock(require_auth=True, stuck=False)`, each with `.app` and `.requests: list[Seen]` (`Seen` holds `method`, `host`, `path`, `headers` with lower-cased names, `json`). `OpenAIMock` also has `.arrived` (an event set when a request hangs), `.closed` and `.cancelled: list[str]`. Build each inside the test, where a loop runs. They reproduce what the design's §5 found: n8n drops `previous_response_id`, refuses `stream: true`, answers an unknown `conversation` with `404 conversation_not_found`, and asks approval twice for `email`; the OpenAI mock requires `model`, chains `previous_response_id`, makes a conversation at `POST /v1/conversations` (n8n has no such route) and refuses a request that sends both `conversation` and `previous_response_id`, asks approval for `deploy` when `tools` is sent, and streams, hangs, polls and cancels for the later tasks. The n8n mock serves only `/responses` and `/approvals/…` (BCK-29): no retrieve, cancel or conversations route, and every response `completed`.

- [ ] **Step 1: Add the transport and the mock agents**

`tests/streaming_asgi.py`:

```python
"""An ASGI transport that hands over each body chunk as the app sends it.

``httpx2.ASGITransport`` buffers the whole body until the app returns, so no SSE
event would reach the adapter before the stream's end. Test only.
"""

from __future__ import annotations

from typing import Any

import anyio
import httpx2


def asgi_scope(request: httpx2.Request) -> dict[str, Any]:
    """The ``http`` scope of ``request``, as ``httpx2.ASGITransport`` builds it."""
    return {
        "type": "http",
        "asgi": {"version": "3.0"},
        "http_version": "1.1",
        "method": request.method,
        "headers": [(k.lower(), v) for k, v in request.headers.raw],
        "scheme": request.url.scheme,
        "path": request.url.path,
        "raw_path": request.url.raw_path.split(b"?")[0],
        "query_string": request.url.query,
        "server": (request.url.host, request.url.port),
        "client": ("127.0.0.1", 123),
        "root_path": "",
    }


class StreamingASGITransport(httpx2.AsyncBaseTransport):
    """Enter and leave it in the test's own task: ``async with client_for(...)``
    inside the test, never in a fixture."""

    def __init__(self, app: Any) -> None:
        self.app = app

    async def __aenter__(self) -> StreamingASGITransport:
        self._group = anyio.create_task_group()
        await self._group.__aenter__()
        return self

    async def __aexit__(self, *exc: Any) -> bool | None:
        self._group.cancel_scope.cancel()
        return await self._group.__aexit__(*exc)

    async def handle_async_request(self, request: httpx2.Request) -> httpx2.Response:
        body = await request.aread()
        chunks_in, chunks_out = anyio.create_memory_object_stream[bytes](16)
        head: dict[str, Any] = {}
        started, scope = anyio.Event(), anyio.CancelScope()
        delivered = False

        async def receive() -> dict[str, Any]:
            nonlocal delivered
            if not delivered:
                delivered = True
                return {"type": "http.request", "body": body, "more_body": False}
            await anyio.sleep_forever()
            raise AssertionError("unreachable")

        async def send(message: dict[str, Any]) -> None:
            if message["type"] == "http.response.start":
                head.update(message)
                started.set()
            elif message["type"] == "http.response.body":
                await chunks_in.send(message.get("body", b""))
                if not message.get("more_body"):
                    chunks_in.close()

        async def run() -> None:
            with scope:
                try:
                    await self.app(asgi_scope(request), receive, send)
                finally:
                    chunks_in.close()
                    started.set()

        self._group.start_soon(run)
        await started.wait()

        class Body(httpx2.AsyncByteStream):
            async def __aiter__(self):
                async for chunk in chunks_out:
                    yield chunk

            async def aclose(self) -> None:
                scope.cancel()

        return httpx2.Response(
            head.get("status", 500), headers=head.get("headers", []), stream=Body()
        )
```

In `tests/mock_backends.py`, replace the imports with:

```python
import json
from dataclasses import dataclass, field
from typing import Any

import anyio
import httpx2
from pydantic import SecretStr
from starlette.applications import Starlette
from starlette.requests import Request
from starlette.responses import (
    JSONResponse,
    PlainTextResponse,
    Response,
    StreamingResponse,
)
from starlette.routing import Route
from streaming_asgi import StreamingASGITransport

from kubed.hotline.backends import AgentAuth, TurnResult
from kubed.hotline.backends.openai_responses import OpenAIResponsesConfig
from kubed.hotline.domain import PendingInput, TextPart
```

Append:

```python
@dataclass
class Seen:
    """One request a mock received."""

    method: str
    host: str
    path: str
    headers: dict[str, str]
    json: Any


def client_for(app: Any, streaming: bool = False) -> httpx2.AsyncClient:
    """A client whose every request reaches ``app``. Use it as ``async with``."""
    transport = StreamingASGITransport(app) if streaming else httpx2.ASGITransport(app)
    return httpx2.AsyncClient(transport=transport)


def _error(status: int, code: str, message: str | None = None, **more: Any) -> Response:
    error = {"type": "invalid_request_error", "code": code, **more}
    return JSONResponse({"error": {**error, "message": message or code}}, status)


def _message(text: str) -> dict[str, Any]:
    return {
        "type": "message",
        "role": "assistant",
        "content": [{"type": "output_text", "text": text}],
    }


def _response(response_id: str, output: list, status: str = "completed", **more: Any):
    return {
        "id": response_id,
        "object": "response",
        "status": status,
        "output": output,
        **more,
    }


class _Mock:
    def __init__(self) -> None:
        self.requests: list[Seen] = []
        self._count = 0

    async def _seen(self, request: Request) -> Any:
        raw = await request.body()
        try:
            body = json.loads(raw) if raw else None
        except ValueError:
            body = None
        self.requests.append(
            Seen(
                method=request.method,
                host=request.url.hostname or "",
                path=request.url.path,
                headers={k.lower(): v for k, v in request.headers.items()},
                json=body,
            )
        )
        return body

    def _next_id(self) -> str:
        self._count += 1
        return f"resp_{self._count}"


class N8nMock(_Mock):
    """An n8n standalone Agent's webhook channel."""

    PUBLIC = "https://n8n-public.example.com/agent-webhook/assistant/approvals"

    def __init__(self) -> None:
        super().__init__()
        self._turns: dict[str, int] = {}
        self._pending: dict[str, str] = {}
        base = "/agent-webhook/assistant"
        self.app = Starlette(
            routes=[
                Route(f"{base}/responses", self._responses, methods=["POST"]),
                Route(
                    f"{base}/approvals/{{run}}/{{call}}",
                    self._approval,
                    methods=["POST"],
                ),
            ]
        )

    def _refused(self, request: Request) -> Response | None:
        if request.headers.get("authorization") != "Bearer n8n-token":
            return _error(401, "unauthorized")
        return None

    async def _responses(self, request: Request) -> Response:
        body = await self._seen(request)
        if refused := self._refused(request):
            return refused
        if body.get("stream") is True:
            return _error(
                400,
                "unsupported_parameter",
                "Unsupported parameter: stream",
                param="stream",
            )
        conversation = body.get("conversation")
        if conversation is None:
            conversation = f"conv_{len(self._turns) + 1}"
            self._turns[conversation] = 0
        elif conversation not in self._turns:
            return _error(404, "conversation_not_found", "Conversation not found")
        self._turns[conversation] += 1
        if "email" in str(body.get("input")):
            output = [_message("I need approval.")]
            for call in ("call-1", "call-2"):
                self._pending[call] = conversation
                output.append(
                    {
                        "type": "approval_request",
                        "id": call,
                        "name": "send_email",
                        "display_name": "Send email",
                        "arguments": {"to": "ana@example.com"},
                        "supports_session_approval": True,
                        "url": f"{self.PUBLIC}/run-1/{call}",
                    }
                )
        else:
            turn = self._turns[conversation]
            output = [_message(f"turn {turn} of {conversation}")]
        return JSONResponse(
            _response(self._next_id(), output, conversation={"id": conversation})
        )

    async def _approval(self, request: Request) -> Response:
        body = await self._seen(request)
        if refused := self._refused(request):
            return refused
        call = request.path_params["call"]
        if request.path_params["run"] != "run-1" or call not in self._pending:
            return _error(404, "approval_not_found", "Approval not found")
        conversation = self._pending.pop(call)
        if body.get("approved"):
            said = f"{call} approved"
        else:
            said = f"{call} rejected: {body.get('reason')}"
        return JSONResponse(
            _response(
                self._next_id(), [_message(said)], conversation={"id": conversation}
            )
        )


class OpenAIMock(_Mock):
    """An OpenAI-style Responses endpoint. Build it inside a test: it holds an
    event, which needs a running loop."""

    def __init__(self, require_auth: bool = True, stuck: bool = False) -> None:
        super().__init__()
        self.require_auth = require_auth
        self.stuck = stuck
        self.arrived = anyio.Event()
        self.closed = False
        self.cancelled: list[str] = []
        self._chain: dict[str, int] = {}
        self._polls: dict[str, int] = {}
        self._conversations: dict[str, int] = {}
        self.app = Starlette(
            routes=[
                Route("/v1/conversations", self._conversation, methods=["POST"]),
                Route("/v1/responses", self._responses, methods=["POST"]),
                Route("/v1/responses/{id}", self._poll, methods=["GET"]),
                Route("/v1/responses/{id}/cancel", self._cancel, methods=["POST"]),
            ]
        )

    def _refused(self, request: Request) -> Response | None:
        if self.require_auth and request.headers.get("authorization") != (
            "Bearer sk-test"
        ):
            return _error(401, "invalid_api_key")
        return None

    async def _hang(self) -> None:
        self.arrived.set()
        try:
            await anyio.sleep_forever()
        finally:
            self.closed = True

    async def _responses(self, request: Request) -> Response:
        body = await self._seen(request)
        given = body.get("input")
        if given == "leak":
            return _error(
                401,
                "invalid_api_key",
                "bad key sk-test for https://bot:pw@openai.example.com",
            )
        if refused := self._refused(request):
            return refused
        if "model" not in body:
            return _error(400, "missing_required_parameter", param="model")
        previous = body.get("previous_response_id")
        if previous is not None and previous not in self._chain:
            return _error(400, "previous_response_not_found")
        conversation = body.get("conversation")
        if conversation is not None and previous is not None:
            return _error(400, "conversation_and_previous_response_id")
        if conversation is not None and conversation not in self._conversations:
            return _error(404, "conversation_not_found")
        response_id = self._next_id()
        self._chain[response_id] = self._chain.get(previous, 0) + 1
        if body.get("stream") is True:
            return StreamingResponse(
                self._stream(response_id, given), media_type="text/event-stream"
            )
        if given == "hang":
            await self._hang()
        if given == "garbage":
            return PlainTextResponse("not json")
        if body.get("background") is True:
            self._polls[response_id] = 0
            return JSONResponse(_response(response_id, [], "queued"))
        if isinstance(given, list):
            answer = next(
                (i for i in given if i.get("type") == "mcp_approval_response"), None
            )
            if answer is not None and "tools" not in body:
                return _error(400, "missing_tools")
            if answer is not None and answer["approve"]:
                call = {"type": "mcp_call", "id": "mcp_1", "name": "deploy"}
                output = [call, _message("deployed")]
            else:
                why = (answer or {}).get("reason", "")
                output = [_message(f"not deployed: {why}")]
            return JSONResponse(_response(response_id, output))
        if given == "deploy" and "tools" in body:
            item = {
                "type": "mcp_approval_request",
                "id": f"mcpr_{self._count}",
                "name": "deploy",
                "arguments": '{"env": "prod"}',
                "server_label": "ops",
            }
            return JSONResponse(_response(response_id, [item]))
        turn = self._chain[response_id]
        inside = {"conversation": {"id": conversation}} if conversation else {}
        output = [_message(f"turn {turn}")]
        return JSONResponse(_response(response_id, output, **inside))

    async def _conversation(self, request: Request) -> Response:
        await self._seen(request)
        if refused := self._refused(request):
            return refused
        conversation = f"conv_{len(self._conversations) + 1}"
        self._conversations[conversation] = 0
        return JSONResponse({"id": conversation, "object": "conversation"})

    async def _stream(self, response_id: str, given: Any):
        sequence = 0

        def event(kind: str, **fields: Any) -> bytes:
            nonlocal sequence
            data = json.dumps({"type": kind, "sequence_number": sequence, **fields})
            sequence += 1
            return f"event: {kind}\ndata: {data}\n\n".encode()

        started = _response(response_id, [], "in_progress")
        yield event("response.created", response=started)
        if given == "error":
            yield event("error", code="server_error", message="the model is down")
            return
        if given == "noisy":
            yield b": keepalive\n\n"
            yield event("response.queued", response=_response(response_id, [], "queued"))
            yield event("response.in_progress", response=started)
            yield event("response.web_search_call.in_progress", item_id="ws_1")
            yield b": keepalive\n\n"
        if given == "fail":
            failed = _response(response_id, [], "failed", error={"message": "boom"})
            yield event("response.failed", response=failed)
            return
        if given == "hang":
            yield event("response.output_text.delta", delta="…")
            await self._hang()
        yield event("response.output_text.delta", delta="Hel")
        if given == "cut":
            return
        yield event("response.output_text.delta", delta="lo")
        item = _message("Hello")
        yield event("response.output_item.done", item=item)
        yield event("response.completed", response=_response(response_id, [item]))

    async def _poll(self, request: Request) -> Response:
        await self._seen(request)
        if refused := self._refused(request):
            return refused
        response_id = request.path_params["id"]
        if response_id not in self._polls:
            return _error(404, "response_not_found")
        self._polls[response_id] += 1
        if self.stuck or self._polls[response_id] == 1:
            return JSONResponse(_response(response_id, [], "in_progress"))
        return JSONResponse(_response(response_id, [_message("done")]))

    async def _cancel(self, request: Request) -> Response:
        await self._seen(request)
        response_id = request.path_params["id"]
        self.cancelled.append(response_id)
        if response_id == "resp_gone":
            return _error(404, "response_not_found")
        if response_id == "resp_405":
            return PlainTextResponse("Method Not Allowed", 405)
        if response_id == "resp_slow":
            await anyio.sleep_forever()
        return JSONResponse(_response(response_id, [], "cancelled"))
```

- [ ] **Step 2: Write the failing tests**

`tests/test_backend_send.py`:

```python
"""Sending a turn to an OpenAI-style endpoint and to an n8n Agent."""

from __future__ import annotations

import httpx2
import pytest
from mock_backends import (
    FakeTask,
    N8nMock,
    OpenAIMock,
    client_for,
    bearer,
    n8n_agent,
    openai_agent,
    text,
)
from pydantic import SecretStr

from kubed.hotline.backends import AgentAuth
from kubed.hotline.backends.openai_responses import (
    OpenAIResponsesBackend,
    auth_headers,
    request_body,
)
from kubed.hotline.domain import TaskState

pytestmark = pytest.mark.unit


def test_auth_headers() -> None:
    header = AgentAuth(type="header", header="X-Api-Key", token=SecretStr("k-1"))
    assert auth_headers(openai_agent()) == {"Authorization": "Bearer sk-test"}
    assert auth_headers(openai_agent(auth=header)) == {"X-Api-Key": "k-1"}
    assert auth_headers(openai_agent(auth=AgentAuth())) == {}


def test_request_body_puts_hotlines_keys_over_the_agents_body() -> None:
    agent = openai_agent(model="gpt-5", body={"input": "x", "model": "y", "top_p": 1})
    assert request_body(agent, "hello", None) == {
        "input": "hello",
        "model": "gpt-5",
        "top_p": 1,
        "stream": False,
    }
    assert request_body(agent, "hello", "resp_1")["previous_response_id"] == "resp_1"
    assert request_body(n8n_agent(), "hello", "conv_1")["conversation"] == "conv_1"


async def test_the_first_turn_sends_body_then_hotlines_keys_and_no_cursor() -> None:
    mock = OpenAIMock()
    body = {"instructions": "Be brief.", "input": "x", "stream": True, "model": "y"}
    agent = openai_agent(model="gpt-5", body=body)
    async with client_for(mock.app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "hello")
    (sent,) = mock.requests
    assert (sent.method, sent.path) == ("POST", "/v1/responses")
    assert sent.json == {
        "instructions": "Be brief.",
        "input": "hello",
        "model": "gpt-5",
        "stream": False,
    }
    assert sent.headers["authorization"] == "Bearer sk-test"
    assert sent.headers["content-type"] == "application/json"
    assert result.state is TaskState.COMPLETED
    assert result.cursor == "resp_1"


async def test_header_auth_sends_the_bare_token_and_none_sends_nothing() -> None:
    mock = OpenAIMock(require_auth=False)
    header = AgentAuth(type="header", header="X-Api-Key", token=SecretStr("k-1"))
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        await backend.send(openai_agent(model="gpt-5", auth=header), FakeTask(), "a")
        await backend.send(
            openai_agent(model="gpt-5", auth=AgentAuth()), FakeTask(), "b"
        )
    first, second = mock.requests
    assert first.headers["x-api-key"] == "k-1"
    assert "authorization" not in first.headers
    assert "authorization" not in second.headers
    assert "x-api-key" not in second.headers


async def test_one_backend_serves_every_agent_of_its_kind() -> None:
    openai, n8n = OpenAIMock(), N8nMock()
    mounts = {
        "all://openai.example.com": httpx2.ASGITransport(openai.app),
        "all://n8n.example.com": httpx2.ASGITransport(n8n.app),
    }
    async with httpx2.AsyncClient(mounts=mounts) as client:
        backend = OpenAIResponsesBackend(client)
        first = await backend.send(openai_agent(model="gpt-5"), FakeTask(), "hello")
        second = await backend.send(n8n_agent(), FakeTask(), "hello")
    assert (first.cursor, second.cursor) == ("resp_1", "conv_1")
    assert openai.requests[0].headers["authorization"] == "Bearer sk-test"
    assert n8n.requests[0].headers["authorization"] == "Bearer n8n-token"


async def test_previous_response_id_continues_an_openai_conversation() -> None:
    mock, agent = OpenAIMock(), openai_agent(model="gpt-5")
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        first = await backend.send(agent, FakeTask(), "hello")
        again = FakeTask(backend_state={"cursor": first.cursor})
        second = await backend.send(agent, again, "again")
    assert mock.requests[1].json["previous_response_id"] == "resp_1"
    assert "conversation" not in mock.requests[1].json
    assert text(second) == "turn 2"


async def test_conversation_continues_an_n8n_agent() -> None:
    mock, agent = N8nMock(), n8n_agent()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        first = await backend.send(agent, FakeTask(), "hello")
        again = FakeTask(backend_state={"cursor": first.cursor})
        second = await backend.send(agent, again, "again")
    assert "conversation" not in mock.requests[0].json
    assert mock.requests[1].json["conversation"] == "conv_1"
    assert "previous_response_id" not in mock.requests[1].json
    assert text(second) == "turn 2 of conv_1"


async def test_a_first_turn_makes_a_conversation_when_conversations_url_is_set() -> None:
    mock = OpenAIMock()
    agent = openai_agent(
        model="gpt-5",
        continuity="conversation",
        conversations_url="http://openai.example.com/v1/conversations",
    )
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        first = await backend.send(agent, FakeTask(), "hello")
        again = FakeTask(backend_state={"cursor": first.cursor})
        await backend.send(agent, again, "again")
    made, turn, next_turn = mock.requests
    assert (made.method, made.path) == ("POST", "/v1/conversations")
    assert made.headers["authorization"] == "Bearer sk-test"
    assert turn.json["conversation"] == "conv_1"
    assert "previous_response_id" not in turn.json
    assert first.state is TaskState.COMPLETED
    assert (first.cursor, first.backend_state["conversation_id"]) == ("conv_1", "conv_1")
    assert next_turn.path == "/v1/responses", "a later turn makes no conversation"
    assert next_turn.json["conversation"] == "conv_1"


async def test_without_conversations_url_a_first_turn_sends_no_conversation() -> None:
    mock = OpenAIMock()
    agent = openai_agent(model="gpt-5", continuity="conversation")
    async with client_for(mock.app) as client:
        await OpenAIResponsesBackend(client).send(agent, FakeTask(), "hello")
    (turn,) = mock.requests
    assert "conversation" not in turn.json
    assert "previous_response_id" not in turn.json


async def test_a_turn_that_fails_after_the_conversation_keeps_its_id() -> None:
    agent = openai_agent(
        continuity="conversation",
        conversations_url="http://openai.example.com/v1/conversations",
    )  # no model: the mock refuses the turn, after the conversation was made
    async with client_for(OpenAIMock().app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "hi")
    assert result.state is TaskState.FAILED
    assert result.cursor == "conv_1"


async def test_a_conversation_that_cannot_be_made_fails_the_turn() -> None:
    agent = openai_agent(
        model="gpt-5",
        auth=bearer("wrong"),
        continuity="conversation",
        conversations_url="http://openai.example.com/v1/conversations",
    )
    mock = OpenAIMock()
    async with client_for(mock.app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "hi")
    assert result.state is TaskState.FAILED
    assert result.status_message.startswith("invalid_api_key")
    assert [r.path for r in mock.requests] == ["/v1/conversations"]


async def test_n8n_drops_previous_response_id_so_the_conversation_restarts() -> None:
    mock, agent = N8nMock(), n8n_agent(continuity="previous_response_id")
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        first = await backend.send(agent, FakeTask(), "hello")
        again = FakeTask(backend_state={"cursor": first.cursor})
        second = await backend.send(agent, again, "again")
    assert text(second) == "turn 1 of conv_2"


async def test_a_lost_n8n_conversation_fails_and_forgets_the_context() -> None:
    lost = FakeTask(backend_state={"cursor": "conv_gone"})
    async with client_for(N8nMock().app) as client:
        result = await OpenAIResponsesBackend(client).send(n8n_agent(), lost, "hi")
    assert result.state is TaskState.FAILED
    assert result.forget_context
    assert "start a new conversation" in result.status_message


async def test_n8n_refuses_stream() -> None:
    agent = n8n_agent(stream=True)
    async with client_for(N8nMock().app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "hi")
    assert result.state is TaskState.FAILED
    assert result.status_message.startswith("unsupported_parameter: ")


async def test_an_unparseable_body_fails() -> None:
    agent = openai_agent(model="gpt-5")
    async with client_for(OpenAIMock().app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "garbage")
    assert (result.state, result.status_message) == (
        TaskState.FAILED,
        "the agent's response is not JSON",
    )


async def test_a_slow_agent_times_out() -> None:
    agent = openai_agent(model="gpt-5", timeout=0.05)
    async with client_for(OpenAIMock().app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "hang")
    assert (result.state, result.status_message) == (
        TaskState.FAILED,
        "the agent did not answer within 0.05 s",
    )


async def test_an_unreachable_agent_fails_without_leaking_userinfo() -> None:
    def refuse(request: httpx2.Request) -> httpx2.Response:
        raise httpx2.ConnectError(
            "connect to https://bot:hunter2@openai.example.com failed", request=request
        )

    agent = openai_agent(model="gpt-5")
    async with httpx2.AsyncClient(transport=httpx2.MockTransport(refuse)) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "hi")
    assert result.state is TaskState.FAILED
    assert result.status_message.startswith("could not reach the agent: ")
    assert "hunter2" not in result.status_message


async def test_an_error_echoing_the_token_is_redacted() -> None:
    agent = openai_agent(model="gpt-5")
    async with client_for(OpenAIMock().app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "leak")
    assert result.state is TaskState.FAILED
    assert "sk-test" not in result.status_message
    assert "pw@" not in result.status_message


async def test_a_failed_turn_keeps_the_tasks_state_and_cursor() -> None:
    agent = openai_agent(model="gpt-5")
    task = FakeTask(backend_state={"cursor": "resp_0", "response_id": "resp_0"})
    async with client_for(OpenAIMock().app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, task, "hi")
    assert result.status_message.startswith("previous_response_not_found")
    assert result.backend_state == {"cursor": "resp_0", "response_id": "resp_0"}
    assert result.cursor == "resp_0"
```

- [ ] **Step 3: Run to verify they fail**

Run: `pytest tests/test_backend_send.py -v`
Expected: FAIL with `ImportError: cannot import name 'auth_headers' from 'kubed.hotline.backends.openai_responses'`.

- [ ] **Step 4: Implement in `kubed/hotline/backends/openai_responses.py`**

Add to the imports, and keep whatever else is there (`2026-12-03-config-and-cli` adds `AgentUrl` to the `.base` import): `import json` and `from collections.abc import Mapping` before the `typing` import, `import anyio` before `import httpx2`, `SecretStr` to the pydantic import, and after the `.base` import:

```python
from .mapping import failed, map_error, map_response
from .sanitize import redact
```

After the `OpenAIResponsesConfig` class:

```python
def _token(agent: OpenAIResponsesConfig) -> str | None:
    """The agent's token. An ``EnvRef`` is resolved at load (CFG-2), so a token that
    isn't a ``SecretStr`` is no token."""
    token = agent.auth.token
    return token.get_secret_value() if isinstance(token, SecretStr) else None


def auth_headers(agent: OpenAIResponsesConfig) -> dict[str, str]:
    """BCK-2: ``bearer`` sends ``Bearer <token>``, ``header`` the bare token."""
    token = _token(agent)
    if agent.auth.type == "none" or token is None:
        return {}
    value = f"Bearer {token}" if agent.auth.type == "bearer" else token
    return {agent.auth.header: value}


def request_body(
    agent: OpenAIResponsesConfig,
    input: str | list[dict[str, Any]],
    cursor: str | None,
) -> dict[str, Any]:
    """BCK-3: the agent's ``body``, then Hotline's keys over it."""
    body: dict[str, Any] = dict(agent.body)
    body["input"] = input
    if cursor is not None:
        body[agent.continuity] = cursor  # BCK-4: the setting is the key's name
    if agent.model is not None:
        body["model"] = agent.model
    body["stream"] = agent.stream
    return body


def _scrub(agent: OpenAIResponsesConfig, result: TurnResult) -> TurnResult:
    """BCK-15: ``result`` with the agent's token and URL userinfo taken out."""
    if result.status_message is None:
        return result
    secrets = [secret for secret in (_token(agent),) if secret]
    clean = redact(result.status_message, secrets)
    return result.model_copy(update={"status_message": clean})
```

In `OpenAIResponsesBackend`, `send` loses its `raise NotImplementedError(...)` and makes the conversation BCK-4 asks for:

```python
    async def send(
        self,
        agent: OpenAIResponsesConfig,
        task: BackendTask,
        text: str,
        *,
        progress: Progress | None = None,
    ) -> TurnResult:
        state = task.backend_state
        cursor = state.get("cursor")
        if (
            cursor is None
            and agent.continuity == "conversation"
            and agent.conversations_url
        ):
            # BCK-4: OpenAI never makes a conversation, so the first turn does.
            made = await self._create_conversation(agent, state)
            if isinstance(made, TurnResult):
                return made
            cursor = made
            state = {**state, "cursor": made, "conversation_id": made}
        body = request_body(agent, text, cursor)
        return await self._exchange(
            agent, task, agent.url, body, progress, prior=state
        )
```

And three private methods, after `cancel`:

```python
    async def _exchange(
        self,
        agent: OpenAIResponsesConfig,
        task: BackendTask,
        url: str,
        body: dict[str, Any],
        progress: Progress | None,
        *,
        prior: Mapping[str, Any] | None = None,
    ) -> TurnResult:
        """One request and what follows it, as a result with no secret in it.

        ``agent.timeout`` covers the whole exchange. httpx2's own timeouts don't
        apply on an ASGI transport, so ``fail_after`` is the limit, and httpx2 is
        given the same number for real sockets.
        """
        if prior is None:
            prior = task.backend_state
        try:
            with anyio.fail_after(agent.timeout):
                result = await self._request(agent, "POST", url, body, prior, progress)
        except TimeoutError:
            result = failed(
                prior, f"the agent did not answer within {agent.timeout:g} s"
            )
        except httpx2.TransportError as exc:
            result = failed(prior, f"could not reach the agent: {exc}")
        if result.status_message is None:
            return result
        secrets = [secret for secret in (_token(agent),) if secret]
        clean = redact(result.status_message, secrets)
        return result.model_copy(update={"status_message": clean})

    async def _create_conversation(
        self, agent: OpenAIResponsesConfig, prior: Mapping[str, Any]
    ) -> str | TurnResult:
        """BCK-4: ``POST <conversations_url>``. The new id, or the failed turn."""
        assert agent.conversations_url is not None
        try:
            with anyio.fail_after(agent.timeout):
                response = await self._client.post(
                    agent.conversations_url,
                    json={},
                    headers=auth_headers(agent),
                    timeout=agent.timeout,
                )
        except TimeoutError:
            wait = f"the agent did not answer within {agent.timeout:g} s"
            return _scrub(agent, failed(prior, wait))
        except httpx2.TransportError as exc:
            return _scrub(agent, failed(prior, f"could not reach the agent: {exc}"))
        if response.status_code >= 400:
            return _scrub(
                agent, map_error(response.status_code, response.content, prior)
            )
        try:
            made = response.json().get("id")
        except (ValueError, AttributeError):
            made = None
        if not isinstance(made, str) or not made:
            return failed(prior, "the agent's conversation has no id")
        return made

    async def _request(
        self,
        agent: OpenAIResponsesConfig,
        method: str,
        url: str,
        body: dict[str, Any] | None,
        prior: Mapping[str, Any],
        progress: Progress | None,
    ) -> TurnResult:
        headers = auth_headers(agent)
        request = self._client.build_request(
            method, url, json=body, headers=headers, timeout=agent.timeout
        )
        response = await self._client.send(request, stream=True)
        try:
            if response.status_code >= 400:
                return map_error(response.status_code, await response.aread(), prior)
            try:
                data = json.loads(await response.aread())
            except ValueError:
                data = None
            if not isinstance(data, dict):
                return failed(prior, "the agent's response is not JSON")
            return map_response(agent, data, prior)
        finally:
            # BCK-16: the request is closed even when this task is being cancelled.
            with anyio.CancelScope(shield=True):
                await response.aclose()
```

`answer` and `cancel` keep their `NotImplementedError` until Tasks 6 and 8.

- [ ] **Step 5: Run to verify they pass**

Run: `ruff check . && pytest tests/test_backend_send.py tests/test_backend_mapping.py tests/test_backends.py tests/test_skeleton.py -v`
Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add kubed/hotline/backends/openai_responses.py tests/streaming_asgi.py tests/mock_backends.py tests/test_backend_send.py
git commit -m "feat: openai_responses send with both continuity modes, against n8n and OpenAI mocks"
```

---

### Task 6: Answering approvals (BCK-10, BCK-11, BCK-12, BCK-13)

**Files:**
- Modify: `kubed/hotline/backends/openai_responses.py` (`answer`)
- Test: `tests/test_backend_answer.py`

**Interfaces:**
- Consumes: Task 5's `_exchange`, `request_body` and mocks; `backends.UnknownInputError`; Task 4's `backend_state["approvals"]`.
- Produces: `answer(agent, task, input_id, approve, reason, *, progress=None) -> TurnResult`.
  - An `input_id` with no entry in `backend_state["approvals"]`, or not among `task.pending_inputs`, raises `UnknownInputError` before any request.
  - `openai`: `POST agent.url` with `request_body(agent, items, None)` plus the cursor: `previous_response_id = backend_state["response_id"]` under `continuity: previous_response_id`, and `conversation = backend_state["cursor"]` under `conversation`, never both (BCK-4; BCK-10 names only `previous_response_id`, so this is the plan's reading). `items` is one `mcp_approval_response` item, with `reason` as the item's own field when a reason is given (BCK-10), and no second item.
  - `n8n`: `POST f"{approvals_url.rstrip('/')}/{path}"` with the agent's auth and `{"approved": approve}`, plus `"reason"` only when rejecting with one. No `scope`, ever (BCK-13).
  - While other inputs stay pending, the result is `input_required` with the answered one removed and any new approvals added (BCK-12).

- [ ] **Step 1: Write the failing tests**

`tests/test_backend_answer.py`:

```python
"""Answering an agent's approval requests, one input at a time."""

from __future__ import annotations

import pytest
from mock_backends import (
    FakeTask,
    N8nMock,
    OpenAIMock,
    client_for,
    n8n_agent,
    openai_agent,
    text,
)

from kubed.hotline.backends import TurnResult, UnknownInputError
from kubed.hotline.backends.openai_responses import OpenAIResponsesBackend
from kubed.hotline.domain import TaskState

pytestmark = pytest.mark.unit

TOOL = {
    "type": "mcp",
    "server_label": "ops",
    "server_url": "https://ops.example.com/mcp",
    "require_approval": "always",
}


def waiting(result: TurnResult) -> FakeTask:
    """The task as the hub would store it after ``result``."""
    return FakeTask(
        backend_state=result.backend_state, pending_inputs=result.pending_inputs
    )


async def test_n8n_answers_go_to_approvals_url_never_the_item_url() -> None:
    mock, agent = N8nMock(), n8n_agent()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        asked = await backend.send(agent, FakeTask(), "send an email")
        await backend.answer(agent, waiting(asked), "call-1", True, None)
    sent = mock.requests[-1]
    assert (sent.host, sent.path) == (
        "n8n.example.com",
        "/agent-webhook/assistant/approvals/run-1/call-1",
    )
    assert sent.json == {"approved": True}
    assert sent.headers["authorization"] == "Bearer n8n-token"
    assert all(r.host != "n8n-public.example.com" for r in mock.requests)


async def test_one_of_two_answered_stays_input_required_until_the_last() -> None:
    mock, agent = N8nMock(), n8n_agent()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        asked = await backend.send(agent, FakeTask(), "send an email")
        one = await backend.answer(agent, waiting(asked), "call-1", True, None)
        last = await backend.answer(agent, waiting(one), "call-2", False, "not today")
    assert one.state is TaskState.INPUT_REQUIRED
    assert text(one) == "call-1 approved"
    assert [p.input_id for p in one.pending_inputs] == ["call-2"]
    assert set(one.backend_state["approvals"]) == {"call-2"}
    assert last.state is TaskState.COMPLETED
    assert text(last) == "call-2 rejected: not today"
    assert last.pending_inputs == []
    assert mock.requests[-1].json == {"approved": False, "reason": "not today"}


async def test_a_reason_goes_only_with_a_rejection() -> None:
    mock, agent = N8nMock(), n8n_agent()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        asked = await backend.send(agent, FakeTask(), "send an email")
        await backend.answer(agent, waiting(asked), "call-1", True, "looks fine")
    assert mock.requests[-1].json == {"approved": True}


async def test_openai_answers_resend_tools_and_continue_the_response() -> None:
    mock, agent = OpenAIMock(), openai_agent(model="gpt-5", body={"tools": [TOOL]})
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        asked = await backend.send(agent, FakeTask(), "deploy")
        done = await backend.answer(agent, waiting(asked), "mcpr_1", True, None)
    assert asked.state is TaskState.INPUT_REQUIRED
    sent = mock.requests[-1].json
    assert sent["previous_response_id"] == asked.backend_state["response_id"]
    assert (sent["tools"], sent["model"]) == ([TOOL], "gpt-5")
    assert sent["input"] == [
        {
            "type": "mcp_approval_response",
            "approval_request_id": "mcpr_1",
            "approve": True,
        }
    ], "no reason key when none was given"
    assert done.state is TaskState.COMPLETED
    assert text(done) == "deployed"
    assert done.artifacts[0].name == "mcp_call"


async def test_an_openai_rejection_carries_the_reason_on_the_response_item() -> None:
    mock, agent = OpenAIMock(), openai_agent(model="gpt-5", body={"tools": [TOOL]})
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        asked = await backend.send(agent, FakeTask(), "deploy")
        done = await backend.answer(agent, waiting(asked), "mcpr_1", False, "too risky")
    assert mock.requests[-1].json["input"] == [
        {
            "type": "mcp_approval_response",
            "approval_request_id": "mcpr_1",
            "approve": False,
            "reason": "too risky",
        }
    ], "BCK-10: reason is the item's own field, not a second item"
    assert text(done) == "not deployed: too risky"


async def test_an_openai_answer_under_conversation_never_sends_both_cursors() -> None:
    mock = OpenAIMock()
    agent = openai_agent(
        model="gpt-5",
        body={"tools": [TOOL]},
        continuity="conversation",
        conversations_url="http://openai.example.com/v1/conversations",
    )
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        asked = await backend.send(agent, FakeTask(), "deploy")
        done = await backend.answer(agent, waiting(asked), "mcpr_1", True, None)
    sent = mock.requests[-1].json
    assert sent["conversation"] == "conv_1"
    assert "previous_response_id" not in sent
    assert done.state is TaskState.COMPLETED


async def test_an_input_that_is_not_pending_raises_without_calling_the_agent() -> None:
    mock, agent = N8nMock(), n8n_agent()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        asked = await backend.send(agent, FakeTask(), "send an email")
        with pytest.raises(UnknownInputError):
            await backend.answer(agent, waiting(asked), "call-9", True, None)
    assert len(mock.requests) == 1


async def test_answering_an_answered_approval_again_fails() -> None:
    mock, agent = N8nMock(), n8n_agent()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        stale = waiting(await backend.send(agent, FakeTask(), "send an email"))
        await backend.answer(agent, stale, "call-1", True, None)
        again = await backend.answer(agent, stale, "call-1", True, None)
    assert again.state is TaskState.FAILED
    assert again.status_message.startswith("approval_not_found: ")
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_answer.py -v`
Expected: all eight FAIL with `NotImplementedError: BCK-7 to BCK-13: kubed-io/hotline#5`.

- [ ] **Step 3: Implement `answer`**

Add `from ..domain import TaskState` before the `.base` import, and `UnknownInputError` to the `.base` import. `answer` loses its `raise NotImplementedError(...)`:

```python
    async def answer(
        self,
        agent: OpenAIResponsesConfig,
        task: BackendTask,
        input_id: str,
        approve: bool,
        reason: str | None,
        *,
        progress: Progress | None = None,
    ) -> TurnResult:
        entry = task.backend_state.get("approvals", {}).get(input_id)
        if entry is None or input_id not in {p.input_id for p in task.pending_inputs}:
            raise UnknownInputError(input_id)  # before any request
        if entry["kind"] == "n8n":
            if agent.approvals_url is None:
                return failed(
                    task.backend_state,
                    f"agent {agent.name} has no approvals_url to answer on",
                )
            url = f"{agent.approvals_url.rstrip('/')}/{entry['path']}"
            body: dict[str, Any] = {"approved": approve}
            if not approve and reason:
                body["reason"] = reason
        else:
            item: dict[str, Any] = {
                "type": "mcp_approval_response",
                "approval_request_id": input_id,
                "approve": approve,
            }
            if reason:
                item["reason"] = reason  # BCK-10: the item's own field
            url = agent.url
            body = request_body(agent, [item], None)
            state = task.backend_state
            if agent.continuity == "conversation":
                body["conversation"] = state.get("cursor")  # BCK-4: never both
            else:
                body["previous_response_id"] = state["response_id"]
        result = await self._exchange(agent, task, url, body, progress)

        remaining = [p for p in task.pending_inputs if p.input_id != input_id]
        if remaining and result.state in (
            TaskState.COMPLETED,
            TaskState.INPUT_REQUIRED,
        ):
            kept = {p.input_id for p in remaining}
            fresh = [p for p in result.pending_inputs if p.input_id not in kept]
            approvals = {
                key: value
                for key, value in task.backend_state["approvals"].items()
                if key in kept
            }
            result = result.model_copy(
                update={
                    "state": TaskState.INPUT_REQUIRED,
                    "pending_inputs": remaining + fresh,
                    "backend_state": {
                        **result.backend_state,
                        "approvals": approvals | result.backend_state["approvals"],
                    },
                }
            )
        return result
```

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest tests/test_backend_answer.py tests/test_backend_send.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/openai_responses.py tests/test_backend_answer.py
git commit -m "feat: answer n8n and OpenAI approvals one input at a time"
```

---

### Task 7: Streaming (BCK-5)

**Files:**
- Modify: `kubed/hotline/backends/openai_responses.py` (`_events`, `_read_stream`, `_request`)
- Test: `tests/test_backend_stream.py`

**Interfaces:**
- Consumes: Task 5's `_exchange`, `_request`, `client_for(app, streaming=True)` and `OpenAIMock`'s stream (`hello` streams `Hel`, `lo` and completes; `cut` ends after one delta; `fail` sends `response.failed` with `boom`; `noisy` adds `response.queued`, `response.in_progress`, an event type nobody reads and `: keepalive` comment lines; `error` sends a bare `error` event). Every event carries a `sequence_number`, counting from 0.
- Produces: when the body sent has `"stream": true`, `_request` sends `Accept: text/event-stream` and reads the reply as SSE. `data:` lines dispatch on a blank line, the event's type is the JSON's `type` (an `event:` line is ignored), `[DONE]` ends. `response.output_text.delta` appends to the text so far and awaits `progress(text_so_far)` when one was given; `response.output_item.done` collects the item; `response.created`, `response.queued` and `response.in_progress` only start or continue the stream; any other event type and any keepalive or comment line is skipped (BCK-5); a bare `error` event (`{"type": "error", code, message}`) ends the stream as `failed` with `f"{code}: {message}"`, or the message alone; `response.completed`, `response.incomplete` and `response.failed` end the stream and their `response` goes to `map_response`, with the collected items as its `output` when that is empty. A status `>= 400` is read whole and goes to `map_error`. A stream that ends without one of the three, or an `error`, fails with `the agent's stream ended before the response finished`. The last `sequence_number` seen is the cursor for resuming a stream (BCK-5): the result's `backend_state` carries it as `sequence_number`, kept on a failed turn too. Nothing resumes from it yet.

- [ ] **Step 1: Write the failing tests**

`tests/test_backend_stream.py`:

```python
"""Consuming a Responses SSE stream."""

from __future__ import annotations

import pytest
from mock_backends import FakeTask, OpenAIMock, client_for, openai_agent, text

from kubed.hotline.backends.openai_responses import OpenAIResponsesBackend
from kubed.hotline.domain import TaskState

pytestmark = pytest.mark.unit


async def test_a_stream_reports_progress_and_maps_the_completed_response() -> None:
    mock, agent = OpenAIMock(), openai_agent(model="gpt-5", stream=True)
    seen: list[str] = []

    async def progress(so_far: str) -> None:
        seen.append(so_far)

    async with client_for(mock.app, streaming=True) as client:
        backend = OpenAIResponsesBackend(client)
        result = await backend.send(agent, FakeTask(), "hello", progress=progress)
    (sent,) = mock.requests
    assert sent.json["stream"] is True
    assert sent.headers["accept"] == "text/event-stream"
    assert seen == ["Hel", "Hello"]
    assert result.state is TaskState.COMPLETED
    assert text(result) == "Hello"
    assert result.cursor == "resp_1"


async def test_a_stream_is_read_without_a_progress_callback() -> None:
    agent = openai_agent(model="gpt-5", stream=True)
    async with client_for(OpenAIMock().app, streaming=True) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "hello")
    assert text(result) == "Hello"


async def test_a_stream_that_ends_early_fails() -> None:
    agent = openai_agent(model="gpt-5", stream=True)
    async with client_for(OpenAIMock().app, streaming=True) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "cut")
    assert (result.state, result.status_message) == (
        TaskState.FAILED,
        "the agent's stream ended before the response finished",
    )


async def test_queued_in_progress_unknown_events_and_keepalives_are_skipped() -> None:
    agent = openai_agent(model="gpt-5", stream=True)
    async with client_for(OpenAIMock().app, streaming=True) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "noisy")
    assert result.state is TaskState.COMPLETED
    assert text(result) == "Hello"
    # created, queued, in_progress, the unknown event, two deltas, the item, completed
    assert result.backend_state["sequence_number"] == 7


async def test_a_bare_error_event_fails_the_turn_and_keeps_the_sequence() -> None:
    agent = openai_agent(model="gpt-5", stream=True)
    async with client_for(OpenAIMock().app, streaming=True) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "error")
    assert (result.state, result.status_message) == (
        TaskState.FAILED,
        "server_error: the model is down",
    )
    assert result.backend_state["sequence_number"] == 1


async def test_a_failed_event_fails_the_turn() -> None:
    agent = openai_agent(model="gpt-5", stream=True)
    async with client_for(OpenAIMock().app, streaming=True) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "fail")
    assert (result.state, result.status_message) == (TaskState.FAILED, "boom")
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_stream.py -v`
Expected: all six FAIL: the event stream is read as one JSON body, so each turn fails with `the agent's response is not JSON`.

- [ ] **Step 3: Implement the SSE path**

Change the `collections.abc` import to `from collections.abc import AsyncIterator, Mapping`. After `Continuity`:

```python
# The stream events that carry the finished response (BCK-5).
_FINAL = frozenset({"response.completed", "response.incomplete", "response.failed"})
# The events that carry the response while it starts and runs (BCK-5). Every other
# type, and any keepalive line, is skipped.
_STARTED = frozenset({"response.created", "response.queued", "response.in_progress"})
```

Before the `OpenAIResponsesBackend` class:

```python
async def _events(response: httpx2.Response) -> AsyncIterator[dict[str, Any]]:
    """Each SSE event's JSON. The type is the JSON's own ``type``: an ``event:``
    line is ignored. ``[DONE]`` ends the stream."""
    data: list[str] = []
    async for line in response.aiter_lines():
        if line.startswith("data:"):
            data.append(line[5:].strip())
            continue
        if line.strip() or not data:
            continue
        payload, data = "\n".join(data), []
        if payload == "[DONE]":
            return
        try:
            event = json.loads(payload)
        except ValueError:
            continue
        if isinstance(event, dict):
            yield event
```

`_request` becomes:

```python
    async def _request(
        self,
        agent: OpenAIResponsesConfig,
        method: str,
        url: str,
        body: dict[str, Any] | None,
        prior: Mapping[str, Any],
        progress: Progress | None,
    ) -> TurnResult:
        stream = body is not None and body.get("stream") is True
        headers = auth_headers(agent)
        if stream:
            headers["Accept"] = "text/event-stream"
        request = self._client.build_request(
            method, url, json=body, headers=headers, timeout=agent.timeout
        )
        response = await self._client.send(request, stream=True)
        try:
            if response.status_code >= 400:
                return map_error(response.status_code, await response.aread(), prior)
            if stream:
                return await self._read_stream(agent, response, prior, progress)
            try:
                data = json.loads(await response.aread())
            except ValueError:
                data = None
            if not isinstance(data, dict):
                return failed(prior, "the agent's response is not JSON")
            return map_response(agent, data, prior)
        finally:
            # BCK-16: the request is closed even when this task is being cancelled.
            with anyio.CancelScope(shield=True):
                await response.aclose()
```

And after it:

```python
    async def _read_stream(
        self,
        agent: OpenAIResponsesConfig,
        response: httpx2.Response,
        prior: Mapping[str, Any],
        progress: Progress | None,
    ) -> TurnResult:
        """BCK-5: the stream's events as one result."""
        so_far = ""
        items: list[Any] = []
        async for event in _events(response):
            kind = event.get("type")
            sequence = event.get("sequence_number")
            if isinstance(sequence, int):
                # The cursor for resuming a stream (BCK-5): kept on every result.
                prior = {**prior, "sequence_number": sequence}
            if kind == "response.output_text.delta":
                so_far += event.get("delta") or ""
                if progress is not None:
                    await progress(so_far)
            elif kind == "response.output_item.done":
                items.append(event.get("item"))
            elif kind == "error":
                code, message = event.get("code"), event.get("message")
                why = message or "the agent's stream reported an error"
                return failed(prior, f"{code}: {why}" if code else why)
            elif kind in _FINAL:
                final = dict(event.get("response") or {})
                if not final.get("output"):
                    final["output"] = items
                return map_response(agent, final, prior)
            # _STARTED and any other event: nothing to keep but the sequence.
        return failed(prior, "the agent's stream ended before the response finished")
```

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest tests/test_backend_stream.py tests/test_backend_send.py tests/test_backend_answer.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/openai_responses.py tests/test_backend_stream.py
git commit -m "feat: consume Responses SSE with progress callbacks"
```

---

### Task 8: Cancellation (BCK-16)

**Files:**
- Modify: `kubed/hotline/backends/openai_responses.py` (`cancel`, `_post_cancel`, `_Seen`, `_exchange`, and two lines each in `_request` and `_read_stream`)
- Test: `tests/test_backend_cancel.py`

**Interfaces:**
- Consumes: Tasks 5 and 7's `_exchange`, `_request`, `_read_stream`, `_STARTED`; `N8nMock` (BCK-29: it has no cancel route); `OpenAIMock`'s `POST /v1/responses/{id}/cancel` (it appends the id to `mock.cancelled`; `resp_gone` answers `404`, `resp_405` answers `405`, `resp_slow` never answers).
- Produces:
  - `CANCEL_TIMEOUT: float = 2.0`, a module constant so a test can shorten it.
  - `cancel(agent, task) -> None`: when `agent.body.get("background") is True` and `task.backend_state` has a `response_id`, a best-effort `POST f"{agent.url.rstrip('/')}/{response_id}/cancel"` with the agent's auth; else nothing. It never raises. OpenAI cancels only background responses, so an agent without `background: true` posts nothing; a second cancel of the same response is harmless (BCK-16). An n8n entry sets no `background` and its channel has no cancel (BCK-29), so the same rule posts nothing for it.
  - A turn cancelled mid-exchange closes its request (Task 5's shielded `finally` already does) and, for a background agent whose response id is known, makes the same best-effort post inside a shielded scope, then re-raises. The id is what `response.created`, `response.queued` or `response.in_progress` gave on a stream, or what the last mapped body carried.

- [ ] **Step 1: Write the failing tests**

`tests/test_backend_cancel.py`:

```python
"""Cancelling a turn, and the best-effort cancel of a background response."""

from __future__ import annotations

from functools import partial

import anyio
import pytest
from mock_backends import (
    FakeTask,
    N8nMock,
    OpenAIMock,
    client_for,
    n8n_agent,
    openai_agent,
)

from kubed.hotline.backends import openai_responses
from kubed.hotline.backends.openai_responses import OpenAIResponsesBackend

pytestmark = pytest.mark.unit

BACKGROUND = {"background": True}


async def test_cancelling_a_turn_closes_the_request_and_posts_nothing() -> None:
    mock, agent = OpenAIMock(), openai_agent(model="gpt-5")
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        async with anyio.create_task_group() as group:
            group.start_soon(backend.send, agent, FakeTask(), "hang")
            await mock.arrived.wait()
            group.cancel_scope.cancel()
    assert mock.closed
    assert mock.cancelled == []


async def test_cancelling_a_background_stream_cancels_the_response() -> None:
    mock, ready = OpenAIMock(), anyio.Event()
    agent = openai_agent(model="gpt-5", stream=True, body=BACKGROUND)

    async def progress(so_far: str) -> None:
        ready.set()  # the delta comes after response.created, so the id is known

    async with client_for(mock.app, streaming=True) as client:
        backend = OpenAIResponsesBackend(client)
        send = partial(backend.send, agent, FakeTask(), "hang", progress=progress)
        async with anyio.create_task_group() as group:
            group.start_soon(send)
            await ready.wait()
            group.cancel_scope.cancel()
    assert mock.closed
    assert mock.cancelled == ["resp_1"]
    assert mock.requests[-1].headers["authorization"] == "Bearer sk-test"


@pytest.mark.parametrize("response_id", ["resp_gone", "resp_405"])
async def test_cancel_ignores_404_and_405(response_id: str) -> None:
    mock, agent = OpenAIMock(), openai_agent(model="gpt-5", body=BACKGROUND)
    task = FakeTask(backend_state={"response_id": response_id})
    async with client_for(mock.app) as client:
        await OpenAIResponsesBackend(client).cancel(agent, task)
    assert mock.cancelled == [response_id]
    assert mock.requests[-1].path == f"/v1/responses/{response_id}/cancel"


async def test_cancel_gives_up_after_its_cap(monkeypatch) -> None:
    monkeypatch.setattr(openai_responses, "CANCEL_TIMEOUT", 0.05)
    agent = openai_agent(model="gpt-5", body=BACKGROUND)
    task = FakeTask(backend_state={"response_id": "resp_slow"})
    async with client_for(OpenAIMock().app) as client:
        with anyio.fail_after(1):
            await OpenAIResponsesBackend(client).cancel(agent, task)


async def test_a_second_cancel_is_harmless() -> None:
    mock, agent = OpenAIMock(), openai_agent(model="gpt-5", body=BACKGROUND)
    task = FakeTask(backend_state={"response_id": "resp_1"})
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        await backend.cancel(agent, task)
        await backend.cancel(agent, task)
    assert mock.cancelled == ["resp_1", "resp_1"]


async def test_an_n8n_entry_never_posts_a_cancel() -> None:
    """BCK-29: n8n's webhook channel has no cancel, and its ids can't be fetched."""
    mock, agent = N8nMock(), n8n_agent()
    task = FakeTask(backend_state={"response_id": "resp_9", "cursor": "conv_1"})
    async with client_for(mock.app) as client:
        await OpenAIResponsesBackend(client).cancel(agent, task)
    assert mock.requests == []


async def test_cancel_without_background_sends_nothing() -> None:
    mock, agent = OpenAIMock(), openai_agent(model="gpt-5")
    task = FakeTask(backend_state={"response_id": "resp_1"})
    async with client_for(mock.app) as client:
        await OpenAIResponsesBackend(client).cancel(agent, task)
    assert mock.requests == []
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_cancel.py -v`
Expected: seven FAIL: the `cancel` calls with `NotImplementedError: BCK-16: kubed-io/hotline#5`, `test_cancel_gives_up_after_its_cap` with `AttributeError` (no `CANCEL_TIMEOUT`), and the background stream with `mock.cancelled == []`. `test_cancelling_a_turn_closes_the_request_and_posts_nothing` PASSES already.

- [ ] **Step 3: Implement**

Add `import logging` and `from dataclasses import dataclass`. Replace `_ISSUE = "kubed-io/hotline#5"` with:

```python
# Seconds a best-effort cancel of a background response may take (BCK-16). A
# module constant, so a test can shorten it.
CANCEL_TIMEOUT: float = 2.0
```

After `_FINAL`, add `log = logging.getLogger(__name__)`. Before `_events`:

```python
@dataclass
class _Seen:
    """The response id an exchange has learned, for a cancel that comes mid-way."""

    response_id: str | None = None
```

`cancel` loses its `raise NotImplementedError(...)`:

```python
    async def cancel(self, agent: OpenAIResponsesConfig, task: BackendTask) -> None:
        response_id = task.backend_state.get("response_id")
        if agent.body.get("background") is True and response_id:
            await self._post_cancel(agent, response_id)
```

`_exchange` becomes:

```python
    async def _exchange(
        self,
        agent: OpenAIResponsesConfig,
        task: BackendTask,
        url: str,
        body: dict[str, Any],
        progress: Progress | None,
        *,
        prior: Mapping[str, Any] | None = None,
    ) -> TurnResult:
        """One request and what follows it, as a result with no secret in it.

        ``agent.timeout`` covers the whole exchange. httpx2's own timeouts don't
        apply on an ASGI transport, so ``fail_after`` is the limit, and httpx2 is
        given the same number for real sockets.
        """
        if prior is None:
            prior = task.backend_state
        seen = _Seen()
        try:
            with anyio.fail_after(agent.timeout):
                result = await self._request(
                    agent, "POST", url, body, prior, progress, seen
                )
        except TimeoutError:
            result = failed(
                prior, f"the agent did not answer within {agent.timeout:g} s"
            )
        except httpx2.TransportError as exc:
            result = failed(prior, f"could not reach the agent: {exc}")
        except anyio.get_cancelled_exc_class():
            # BCK-16. _request's finally has already closed the request.
            if agent.body.get("background") is True and seen.response_id:
                with anyio.CancelScope(shield=True):
                    await self._post_cancel(agent, seen.response_id)
            raise
        if result.status_message is None:
            return result
        secrets = [secret for secret in (_token(agent),) if secret]
        clean = redact(result.status_message, secrets)
        return result.model_copy(update={"status_message": clean})
```

`_request` takes `seen: _Seen` as its last parameter, hands it on (`self._read_stream(agent, response, prior, progress, seen)`), and records the id of a JSON body: its `return map_response(agent, data, prior)` becomes

```python
            result = map_response(agent, data, prior)
            seen.response_id = result.backend_state.get("response_id")
            return result
```

`_read_stream` takes `seen: _Seen` as its last parameter, and its event chain starts with the id (the first branch of Task 7's chain moves to `elif`):

```python
            if kind in _STARTED:
                seen.response_id = (event.get("response") or {}).get("id")
            elif kind == "response.output_text.delta":
```

And at the end of the class:

```python
    async def _post_cancel(self, agent: OpenAIResponsesConfig, response_id: str) -> None:
        """Best effort: any status, a transport error and a timeout are swallowed."""
        url = f"{agent.url.rstrip('/')}/{response_id}/cancel"
        try:
            with anyio.fail_after(CANCEL_TIMEOUT):
                response = await self._client.post(
                    url, headers=auth_headers(agent), timeout=CANCEL_TIMEOUT
                )
            log.debug("cancel of %s answered %s", response_id, response.status_code)
        except (httpx2.HTTPError, TimeoutError) as exc:
            log.debug("cancel of %s failed: %s", response_id, type(exc).__name__)
```

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest tests/test_backend_cancel.py tests/test_backend_stream.py tests/test_backend_send.py tests/test_backend_answer.py -v`
Expected: PASS. `grep -rn "hotline#5" kubed/` prints nothing.

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/openai_responses.py tests/test_backend_cancel.py
git commit -m "feat: shielded cancellation and best-effort background cancel"
```

---

### Task 9: Polling a background response (BCK-18)

**Files:**
- Modify: `kubed/hotline/backends/openai_responses.py` (`_exchange`)
- Test: `tests/test_backend_background.py`

**Interfaces:**
- Consumes: Task 8's `_exchange`, `_Seen` and `_post_cancel`; `N8nMock`, which always answers `completed` (BCK-29); `OpenAIMock`: a `background: true` request answers `queued`, then `GET /v1/responses/{id}` answers `in_progress` once and `completed` with the message `done` after; `OpenAIMock(stuck=True)` answers `in_progress` for ever.
- Produces: `POLL_INTERVAL: float = 2.0`, a module constant so a test can shorten it. A non-streaming exchange whose result is `submitted` or `working` polls `GET f"{agent.url.rstrip('/')}/{response_id}"` with the agent's auth every `POLL_INTERVAL` seconds, mapping each body over the last state, until it is neither. The loop sits inside the exchange's `anyio.fail_after(agent.timeout)`, and a cancel during it reaches Task 8's post. It covers `answer` too. An n8n entry always answers `completed`, so the loop never starts for it, whatever its `body` says (BCK-29).

- [ ] **Step 1: Write the failing tests**

`tests/test_backend_background.py`:

```python
"""Polling a background response until it finishes."""

from __future__ import annotations

from functools import partial

import anyio
import pytest
from mock_backends import (
    FakeTask,
    N8nMock,
    OpenAIMock,
    client_for,
    n8n_agent,
    openai_agent,
    text,
)

from kubed.hotline.backends import openai_responses
from kubed.hotline.backends.openai_responses import OpenAIResponsesBackend
from kubed.hotline.domain import TaskState

pytestmark = pytest.mark.unit

BACKGROUND = {"background": True}


async def test_a_background_response_is_polled_to_completion(monkeypatch) -> None:
    monkeypatch.setattr(openai_responses, "POLL_INTERVAL", 0)
    mock, agent = OpenAIMock(), openai_agent(model="gpt-5", body=BACKGROUND)
    async with client_for(mock.app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "Hi")
    assert result.state is TaskState.COMPLETED
    assert text(result) == "done"
    assert result.cursor == "resp_1"
    assert [(r.method, r.path) for r in mock.requests] == [
        ("POST", "/v1/responses"),
        ("GET", "/v1/responses/resp_1"),
        ("GET", "/v1/responses/resp_1"),
    ]
    assert all(r.headers["authorization"] == "Bearer sk-test" for r in mock.requests)


async def test_an_n8n_response_is_never_polled_whatever_background_says() -> None:
    """BCK-29: n8n answers completed, and a poll of its ids has no route."""
    mock = N8nMock()
    agent = n8n_agent(body={"background": True})
    async with client_for(mock.app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "Hi")
    assert result.state is TaskState.COMPLETED
    assert [(r.method, r.path) for r in mock.requests] == [
        ("POST", "/agent-webhook/assistant/responses")
    ]


async def test_a_poll_stops_at_the_agents_timeout(monkeypatch) -> None:
    monkeypatch.setattr(openai_responses, "POLL_INTERVAL", 0.01)
    agent = openai_agent(model="gpt-5", body=BACKGROUND, timeout=0.2)
    async with client_for(OpenAIMock(stuck=True).app) as client:
        result = await OpenAIResponsesBackend(client).send(agent, FakeTask(), "Hi")
    assert result.state is TaskState.FAILED
    assert result.status_message == "the agent did not answer within 0.2 s"


async def test_cancelling_during_a_poll_cancels_the_response(monkeypatch) -> None:
    monkeypatch.setattr(openai_responses, "POLL_INTERVAL", 0.01)
    mock, agent = OpenAIMock(stuck=True), openai_agent(model="gpt-5", body=BACKGROUND)
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(client)
        async with anyio.create_task_group() as group:
            group.start_soon(partial(backend.send, agent, FakeTask(), "Hi"))
            while len(mock.requests) < 2:  # the POST, then at least one poll
                await anyio.sleep(0.01)
            group.cancel_scope.cancel()
    assert mock.cancelled == ["resp_1"]
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_background.py -v`
Expected: the three `OpenAIMock` tests FAIL with `AttributeError`: the module has no `POLL_INTERVAL`. The n8n test PASSES already: it pins BCK-29.

- [ ] **Step 3: Implement the poll**

After `CANCEL_TIMEOUT`:

```python
# Seconds between two polls of a background response (BCK-18).
POLL_INTERVAL: float = 2.0
```

After `_FINAL`, add `_UNFINISHED = frozenset({TaskState.SUBMITTED, TaskState.WORKING})`. `_exchange` becomes:

```python
    async def _exchange(
        self,
        agent: OpenAIResponsesConfig,
        task: BackendTask,
        url: str,
        body: dict[str, Any],
        progress: Progress | None,
        *,
        prior: Mapping[str, Any] | None = None,
    ) -> TurnResult:
        """One request and what follows it, as a result with no secret in it.

        ``agent.timeout`` covers the whole exchange. httpx2's own timeouts don't
        apply on an ASGI transport, so ``fail_after`` is the limit, and httpx2 is
        given the same number for real sockets.
        """
        if prior is None:
            prior = task.backend_state
        seen = _Seen()
        try:
            with anyio.fail_after(agent.timeout):
                result = await self._request(
                    agent, "POST", url, body, prior, progress, seen
                )
                # BCK-18: a response still running is polled until it finishes.
                polled = body.get("stream") is not True and seen.response_id
                while polled and result.state in _UNFINISHED:
                    await anyio.sleep(POLL_INTERVAL)
                    poll = f"{agent.url.rstrip('/')}/{seen.response_id}"
                    result = await self._request(
                        agent, "GET", poll, None, result.backend_state, None, seen
                    )
        except TimeoutError:
            result = failed(
                prior, f"the agent did not answer within {agent.timeout:g} s"
            )
        except httpx2.TransportError as exc:
            result = failed(prior, f"could not reach the agent: {exc}")
        except anyio.get_cancelled_exc_class():
            # BCK-16. _request's finally has already closed the request.
            if agent.body.get("background") is True and seen.response_id:
                with anyio.CancelScope(shield=True):
                    await self._post_cancel(agent, seen.response_id)
            raise
        if result.status_message is None:
            return result
        secrets = [secret for secret in (_token(agent),) if secret]
        clean = redact(result.status_message, secrets)
        return result.model_copy(update={"status_message": clean})
```

- [ ] **Step 4: Run to verify they pass**

Run: `ruff check . && pytest tests/test_backend_background.py tests/test_backend_cancel.py tests/test_backend_send.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/openai_responses.py tests/test_backend_background.py
git commit -m "feat: poll background responses until they finish (BCK-18)"
```

---

### Task 10: A configured agent end to end, and the spec marks

The registry is the skeleton's as `2026-12-03-config-and-cli` rebuilt it (`BackendRegistry(backends, agents, kinds, build)`, `await registry.line(name)`, which hands a backend the agent resolved against its backend entry), and the backend is found by its entry point, so there is nothing to register. What is left is one test that holds the config (a backend and two agents that share it), the container, the registry, the resolution and the adapter together, and the spec's marks.

**Files:**
- Test: `tests/test_backend_configured.py`
- Modify (wiki submodule): `wiki/superpowers/specs/backends.md`

**Interfaces:**
- Consumes: `kubed.hotline.main.create_app(config)` with `backends` and `agents`; `mcp.override(httpx2.AsyncClient, client)`; `kubed.hotline.upstream.routes.resolve(mcp, BackendRegistry)`; `Line.send(task, text, *, progress=None)` and `Line.answer(task, input_id, approve, reason, *, progress=None)`; Task 5's `N8nMock` and `client_for`.
- Produces: nothing new.

- [ ] **Step 1: Write the test**

`tests/test_backend_configured.py`:

```python
"""An agent from the config, reached through the registry the hub uses."""

from __future__ import annotations

import httpx2
import pytest
from mock_backends import FakeTask, N8nMock, client_for, text

from kubed.hotline.backends import BackendRegistry
from kubed.hotline.domain import TaskState
from kubed.hotline.main import create_app
from kubed.hotline.upstream.routes import resolve

pytestmark = pytest.mark.unit

# One n8n connection, serving each agent by its id (CFG-15, CFG-16). N8nMock serves
# the agent called "assistant", so the second agent is only here to share the backend.
N8N = {
    "name": "n8n",
    "kind": "openai_responses",
    "url": "http://n8n.example.com/agent-webhook/{agent_id}/responses",
    "approvals_url": "http://n8n.example.com/agent-webhook/{agent_id}/approvals",
    "continuity": "conversation",
    "auth": {"type": "bearer", "token": "n8n-token"},
}
ASSISTANT = {
    "name": "assistant",
    "description": "An n8n agent.",
    "backend": "n8n",
    "params": {"agent_id": "assistant"},
}
OPS = {**ASSISTANT, "name": "ops", "params": {"agent_id": "ops"}}


async def test_a_configured_agent_takes_a_turn_and_an_answer() -> None:
    mock = N8nMock()
    mcp = create_app({"backends": [N8N], "agents": [ASSISTANT, OPS]})
    async with client_for(mock.app) as client:
        mcp.override(httpx2.AsyncClient, client)
        line = await (await resolve(mcp, BackendRegistry)).line("assistant")
        asked = await line.send(FakeTask(), "send an email")
        waiting = FakeTask(
            backend_state=asked.backend_state, pending_inputs=asked.pending_inputs
        )
        one = await line.answer(waiting, "call-1", True, None)
    assert [r.path for r in mock.requests][0] == (
        "/agent-webhook/assistant/responses"
    ), "the placeholder was filled from params, per agent"
    assert asked.state is TaskState.INPUT_REQUIRED
    assert asked.cursor == "conv_1"
    assert asked.pending_inputs[0].prompt.startswith("assistant asks to run")
    assert (one.state, text(one)) == (TaskState.INPUT_REQUIRED, "call-1 approved")
    assert all(r.headers["authorization"] == "Bearer n8n-token" for r in mock.requests)
```

The backend's token is a literal, so the test needs no environment variable.

- [ ] **Step 2: Run it**

Run: `pytest tests/test_backend_configured.py -v`
Expected: PASS. Nothing is built here: the test pins the wiring.

- [ ] **Step 3: Update the spec's marks**

In `wiki/superpowers/specs/backends.md`, drop *(proposed)* from BCK-1 to BCK-14, BCK-16, BCK-18 and BCK-29 (BCK-27 is `2026-12-03-config-and-cli`'s). BCK-15, BCK-17 and BCK-19 keep it until the hub does its half (kubed-io/hotline#6): redacting every backend's result, deleting the context record, storing the cursor. BCK-20 to BCK-23 are the skeleton's to mark. DOM-4 to DOM-7 keep theirs until their wire forms land.

- [ ] **Step 4: Run the full check**

Run: `ruff check . && pytest && python scripts/generate_wiki.py --check`
Expected: PASS

Run: `grep -rn "hotline#5" kubed/`
Expected: no output. Every blank of this issue is filled.

- [ ] **Step 5: Commit (wiki first, then the repo)**

```bash
git -C wiki add superpowers/specs/backends.md
git -C wiki commit -m "spec: the openai_responses adapter shipped (BCK-1 to BCK-14, BCK-16, BCK-18, BCK-29)"
git add tests/test_backend_configured.py wiki
git commit -m "test: a configured agent takes a turn and an answer through the registry"
```

---

## Spec coverage

| Requirement | Task |
|---|---|
| DOM-4 to DOM-7 (the types) | The skeleton (`kubed/hotline/domain/`) |
| DOM-5, DOM-6 (making a message: ids, timestamps) | 1 |
| DOM-8 (`task_id`, `backend_state`, `pending_inputs` as `BackendTask`) | The skeleton; `FakeTask` in 2 |
| BCK-1, BCK-20 to BCK-23 | The skeleton (`Backend`, discovery, `BackendRegistry`, `tests/test_backends.py`); 10 holds a configured agent end to end |
| BCK-2, BCK-3, BCK-14 | 5 |
| BCK-4 | 5 (`request_body` sets one cursor key; `conversations_url` makes a first turn's conversation); 6 (an OpenAI answer sends one cursor) |
| BCK-5 | 7 (`queued`, `in_progress`, a bare `error`, skipped events and keepalives; `sequence_number` recorded) |
| BCK-6 | 3 |
| BCK-7, BCK-8, BCK-9 | 4 (mapping), 6 (the join on answer) |
| BCK-10 | 6 (`reason` is the `mcp_approval_response` item's own field) |
| BCK-11 to BCK-13 | 6 |
| BCK-15 | 2 (`redact`), 5 (applied to every result); the hub's own redaction is kubed-io/hotline#6 |
| BCK-16 | 5 (the request is closed, shielded), 8 (`cancel`, the best-effort post, background responses only, a second cancel harmless) |
| BCK-17 | 3 (`forget_context`), 5 (n8n end to end); the record is deleted by the hub (BCK-19) |
| BCK-18 | 9 |
| BCK-27 | `2026-12-03-config-and-cli` builds the resolution; every test here hands the backend a resolved `OpenAIResponsesConfig`; 10 holds it end to end |
| BCK-29 | 8 (no cancel), 9 (no poll), and the n8n mock (only `/responses` and `/approvals/…`, always `completed`); n8n ignoring `previous_response_id` is 5's existing test |
| BCK-19 | The skeleton (`cursor`, `forget_context` on `TurnResult`); 3 and 5 (the cursor sent and returned); the hub's half is kubed-io/hotline#6 |
