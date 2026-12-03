> **History.** Planned 2026-12-03 from the spec; nothing built yet.

# OpenAI Responses Adapter Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** One brand-agnostic `openai_responses` backend that turns a message or an approval answer into a `TurnResult`, against n8n Agents and OpenAI alike, chosen by per-agent settings.

**Architecture:** `kubed/hotline/domain/` holds the value types every backend speaks (task states, parts, messages, artifacts, pending inputs). `kubed/hotline/backends/` holds the `AgentBackend` protocol and `TurnResult`, a pure mapping from a Responses API body to a `TurnResult`, and `OpenAIResponsesBackend` over an injected `httpx2.AsyncClient`. The adapter reads its agent and task through protocols and touches no store, bus, Docket or config module; the hub (sub-issue 4) persists what it returns.

**Tech Stack:** Python 3.11+, httpx2, anyio, pydantic 2, Starlette (mock servers), pytest with pytest-asyncio (`asyncio_mode = "auto"`).

**Spec:** `wiki/superpowers/specs/backends.md` (BCK-1 to BCK-19) and the adapter's part of `wiki/superpowers/specs/domain.md` (DOM-4 to DOM-7 domain-side, and the three DOM-8 fields the adapter reads). Provider facts: `wiki/superpowers/plans/2026-12-03-hotline-design.md` §5; sub-issue 3 in §10.

**Not in this plan.** Task and context records in the store (DOM-8, DOM-9, sub-issue 2); the A2A and MCP wire spellings of states and parts (DOM-4's other columns, DOM-5's wire shape, sub-issues 4 and 5); deleting the context record on BCK-17 (the adapter returns `forget_context=True`; the hub deletes it).

## Global Constraints

- New code lives in `kubed/hotline/domain/` and `kubed/hotline/backends/`, both regular packages listed in `[tool.setuptools].packages`. `kubed/` keeps no `__init__.py`.
- The adapter imports neither `kubed.mcp` nor `kubed.hotline.config`, and nothing from a store, bus or Docket. It imports `httpx2`, `anyio` and `pydantic`, which `2026-12-03-config-and-cli` declares (PKG-7); this plan edits only `[tool.setuptools].packages` in `pyproject.toml`, and `httpx2` already arrives with `kubed-mcp` (the MCP SDK requires it), so it runs before that plan merges.
- Provider differences are agent settings (`continuity`, `approvals_url`, `body`, `stream`): nothing reads the host or path of `url` to choose a behaviour.
- An n8n item's `url` is never requested; only `approvals_url` joined with the part after `/approvals/` is.
- Every `status_message` passes `redact` before a `TurnResult` leaves the backend.
- Tests touch no network: `httpx2.ASGITransport`, the test-only `StreamingASGITransport`, or `httpx2.MockTransport`. Every host is under `example.com`.
- Python 3.11 floor, `ruff check .` clean. The PR takes the `no changelog` label: nothing a user can reach until the hub wires it in.
- Names shared with `2026-12-03-config-and-cli`, which must match: the agent attributes `name`, `title`, `kind`, `url`, `continuity` (`"previous_response_id" | "conversation"`), `approvals_url`, `auth.type` (`"none" | "bearer" | "header"`), `auth.header`, `auth.token` (`SecretStr | None`), `model`, `body`, `stream`, `timeout`, and the kind string `"openai_responses"`. That plan's `AgentConfig` and `AgentAuth` satisfy this plan's `BackendAgent` and `BackendAuth`; Task 9 holds them to it once both have merged.

## Review Focus

1. An n8n approval `url` with no `/approvals/` segment, an empty path after it, or a `..` segment: the turn fails naming the item, and nothing is requested. (Task 4)
2. A gateway's non-JSON error (`502` with an HTML body): the turn fails with `the agent answered HTTP 502`, not a parse crash. (Task 3)
3. An SSE stream that closes before `response.completed`: the turn fails with `the agent's stream ended before the response finished`. (Task 7)
4. An answer for an `input_id` that is not pending (typo or already answered): `UnknownInputError`, and the agent is not called. (Task 6)
5. OpenAI's `arguments` arriving as a JSON string: the prompt shows `{"env": "prod"}`, not an escaped string. (Task 4)

---

### Task 1: Domain types (DOM-4 to DOM-7, domain side)

**Files:**
- Create: `kubed/hotline/domain/__init__.py` (re-exports), `kubed/hotline/domain/states.py`, `kubed/hotline/domain/content.py`
- Modify: `pyproject.toml` (`[tool.setuptools].packages` gains `kubed.hotline.domain`), `AGENTS.md` (Layout: one row for `kubed/hotline/domain/` right after the table's `|---|---|` line)
- Test: `tests/test_domain.py`

**Interfaces:**
- Consumes: nothing.
- Produces (every model `ConfigDict(extra="forbid")`):
  - `class TaskState(StrEnum)`: `SUBMITTED = "submitted"`, `WORKING`, `INPUT_REQUIRED`, `COMPLETED`, `FAILED`, `CANCELLED`, values as DOM-4's first column; `TERMINAL_STATES: frozenset[TaskState]`
  - `TextPart(kind: Literal["text"] = "text", text: str)`; `DataPart(kind: Literal["data"] = "data", data: Any, mime_type: str | None = None)`; `Part = Annotated[TextPart | DataPart, Field(discriminator="kind")]`
  - `Message(message_id: str, role: Literal["user", "agent"], parts: list[Part], created_at: str)`
  - `Artifact(artifact_id: str, name: str | None = None, parts: list[Part], metadata: dict[str, Any] = {})`
  - `PendingInput(input_id: str, kind: Literal["approval", "question"], prompt: str, options: list[str], metadata: dict[str, Any] = {})`
  - `utc_now() -> str` (ISO-8601 UTC ending `Z`), `new_id(prefix: str) -> str` (`f"{prefix}_{uuid4().hex}"`), `agent_message(text: str) -> Message`

- [ ] **Step 1: Write the failing tests**

```python
import re

import pytest
from pydantic import ValidationError

from kubed.hotline.domain import (
    TERMINAL_STATES, DataPart, Message, PendingInput, TaskState, TextPart, agent_message,
)


def test_task_states_and_terminals() -> None:
    assert [s.value for s in TaskState] == [
        "submitted", "working", "input_required", "completed", "failed", "cancelled",
    ]
    assert TERMINAL_STATES == {TaskState.COMPLETED, TaskState.FAILED, TaskState.CANCELLED}
    assert TaskState("input_required") is TaskState.INPUT_REQUIRED and TaskState.CANCELLED == "cancelled"


def test_parts_validate_by_kind_and_round_trip() -> None:
    message = Message.model_validate({
        "message_id": "msg_1", "role": "agent", "created_at": "2026-12-03T00:00:00Z",
        "parts": [{"kind": "text", "text": "hi"}, {"kind": "data", "data": {"a": 1}, "mime_type": "application/json"}],
    })
    assert isinstance(message.parts[0], TextPart) and isinstance(message.parts[1], DataPart)
    assert Message.model_validate(message.model_dump()) == message


def test_unknown_roles_and_keys_are_refused() -> None:
    with pytest.raises(ValidationError):
        Message(message_id="m", role="system", parts=[], created_at="2026-12-03T00:00:00Z")
    with pytest.raises(ValidationError):
        PendingInput(input_id="i", kind="approval", prompt="p", options=[], url="x")


def test_agent_message() -> None:
    message = agent_message("Hello")
    assert message.role == "agent" and message.parts == [TextPart(text="Hello")]
    assert message.message_id.startswith("msg_") and agent_message("x").message_id != agent_message("x").message_id
    assert re.fullmatch(r"\d{4}-\d\d-\d\dT\d\d:\d\d:\d\d(\.\d+)?Z", message.created_at)


def test_a_pending_input_defaults_to_no_metadata() -> None:
    assert PendingInput(input_id="call-1", kind="approval", prompt="p", options=["approve", "reject"]).metadata == {}
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_domain.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.hotline.domain'`.

- [ ] **Step 3: Implement `kubed/hotline/domain/`** with the signatures above. Sub-issue 2 adds `TaskRecord` and `ContextRecord` beside them.

- [ ] **Step 4: Run to verify they pass**

Run: `pytest tests/test_domain.py tests/test_packaging.py -v`
Expected: PASS (`test_every_subpackage_is_declared` included).

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/domain pyproject.toml AGENTS.md tests/test_domain.py
git commit -m "feat: domain types for task states, parts, messages, artifacts and pending inputs"
```

---

### Task 2: The backend contract and redaction (BCK-1 types, BCK-15)

**Files:**
- Create: `kubed/hotline/backends/__init__.py`, `kubed/hotline/backends/base.py`, `kubed/hotline/backends/sanitize.py`
- Create: `tests/mock_backends.py` (fakes only; Task 5 adds the mock servers)
- Modify: `pyproject.toml` (`kubed.hotline.backends`), `AGENTS.md` (a `kubed/hotline/backends/` row after the `domain/` row)
- Test: `tests/test_backend_contract.py`

**Interfaces:**
- Consumes: Task 1's `TaskState`, `Message`, `Artifact`, `PendingInput`.
- Produces, in `base.py`:
  - `Continuity = Literal["previous_response_id", "conversation"]`; `AuthType = Literal["none", "bearer", "header"]`
  - `@runtime_checkable` protocols (attributes): `BackendAuth` (`type: AuthType`, `header: str`, `token: SecretStr | None`); `BackendAgent` (`name: str`, `title: str`, `kind: str`, `url: str`, `continuity: Continuity`, `approvals_url: str | None`, `auth: BackendAuth`, `model: str | None`, `body: dict[str, Any]`, `stream: bool`, `timeout: float`); `BackendTask` (`task_id: str`, `backend_state: Mapping[str, Any]`, `pending_inputs: Sequence[PendingInput]`). `BackendTask` is the part of DOM-8 the adapter reads; sub-issue 2's `TaskRecord` satisfies it.
  - `class TurnResult(BaseModel)`: `state: TaskState`, `message: Message | None = None`, `artifacts: list[Artifact] = []`, `pending_inputs: list[PendingInput] = []`, `status_message: str | None = None`, `backend_state: dict[str, Any] = {}`, `cursor: str | None = None`, `forget_context: bool = False`
  - `ProgressCallback = Callable[[str, str], Awaitable[None]]`: `(task_id, the text so far)`
  - `class AgentBackend(Protocol)`: `async send(task: BackendTask, text: str) -> TurnResult`; `async answer(task: BackendTask, input_id: str, approve: bool, reason: str | None) -> TurnResult`; `async cancel(task: BackendTask) -> None`
  - `class UnknownInputError(LookupError)`
  - `backend_state` keys, and the hub's side of them: `cursor` (what the context record stores as `backend_cursor`; a new task in an existing context starts with `{"cursor": <backend_cursor>}`), `response_id`, `conversation_id`, `approvals` (`{input_id: {"kind": "openai" | "n8n", "path": str | None}}`). A returned `backend_state` is the whole new state.
- Produces, in `sanitize.py`: `redact(text: str, secrets: Iterable[str]) -> str`: URL userinfo becomes `***@` (mcp-kb's `USERINFO` regex `(?<=://)[^/\s'"]+@`), then each non-empty secret, longest first, becomes `***`.
- Produces, in `tests/mock_backends.py`: dataclasses `FakeAuth(type="none", header="Authorization", token=None)`, `FakeAgent` (CFG-8's defaults; `name="assistant"`, `title="Assistant"`, `kind="openai_responses"`, `url="http://openai.example.com/v1/responses"`, `timeout=300.0`), `FakeTask(task_id="tsk_1", backend_state={}, pending_inputs=[])`, and `text(result: TurnResult) -> str | None` (the agent message's text parts joined, or `None`).

- [ ] **Step 1: Write the failing tests**

```python
from mock_backends import FakeAgent, FakeTask

from kubed.hotline.backends.base import BackendAgent, BackendTask, TurnResult
from kubed.hotline.backends.sanitize import redact
from kubed.hotline.domain import TaskState


def test_redact_strips_userinfo_and_secrets() -> None:
    text = "POST https://bot:hunter2@agents.example.com/r failed: bad token tok-123 (tok-123)"
    assert redact(text, ["tok-123"]) == "POST https://***@agents.example.com/r failed: bad token *** (***)"
    assert redact("nothing here", []) == "nothing here"
    assert redact("x", [""]) == "x"


def test_a_turn_result_defaults_to_nothing_but_its_state() -> None:
    result = TurnResult(state=TaskState.COMPLETED)
    assert (result.message, result.artifacts, result.pending_inputs, result.status_message) == (None, [], [], None)
    assert (result.backend_state, result.cursor, result.forget_context) == ({}, None, False)


def test_the_fakes_satisfy_the_protocols() -> None:
    assert isinstance(FakeAgent(), BackendAgent) and isinstance(FakeTask(), BackendTask)
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_contract.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.hotline.backends'`.

- [ ] **Step 3: Implement `base.py`, `sanitize.py` and the fakes** with the signatures above.

- [ ] **Step 4: Run to verify they pass**

Run: `pytest tests/test_backend_contract.py tests/test_packaging.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends pyproject.toml AGENTS.md tests/mock_backends.py tests/test_backend_contract.py
git commit -m "feat: AgentBackend protocol, TurnResult and redaction"
```

---

### Task 3: Mapping a response to a turn (BCK-6, BCK-17's mapping)

**Files:**
- Create: `kubed/hotline/backends/mapping.py`
- Test: `tests/test_backend_mapping.py`

**Interfaces:**
- Consumes: Task 1's types and `agent_message`, `new_id`; Task 2's `BackendAgent`, `TurnResult`.
- Produces:
  - `map_response(agent: BackendAgent, data: Mapping[str, Any], prior: Mapping[str, Any]) -> TurnResult`: BCK-6's table, plus these choices: `output_text` chunks within a `message` item concatenate, items join with `"\n\n"`; each item that is not `message`, `reasoning`, `mcp_list_tools` or an approval becomes `Artifact(artifact_id=item["id"] or new_id("art"), name=item["type"], parts=[DataPart(data=item, mime_type="application/json")], metadata={"type": item["type"]})`; `incomplete` reads `f"incomplete: {reason}"`; `conversation` may be `{"id": …}` or a string. The new `backend_state` is `prior` with `response_id` and `conversation_id` replaced when the body has them, `cursor` set from whichever the agent's `continuity` names (kept from `prior` when the body has none), and `approvals` rebuilt for this result's pending inputs.
  - `map_error(agent: BackendAgent, status_code: int, body: bytes, prior: Mapping[str, Any]) -> TurnResult`: `failed`, keeping `prior` as the `backend_state`. The error shape gives `f"{code}: {message}"`. A `404` with code `conversation_not_found` gives `forget_context=True`, an empty `backend_state` and the message `the agent no longer has this conversation (conversation_not_found): start a new conversation`. A body that is not the error shape gives `f"the agent answered HTTP {status_code}"`.

- [ ] **Step 1: Write the failing tests**

```python
import json

import pytest
from mock_backends import FakeAgent, text

from kubed.hotline.backends.mapping import map_error, map_response
from kubed.hotline.domain import TaskState, TextPart

MSG = {"type": "message", "id": "msg_a", "role": "assistant",
       "content": [{"type": "output_text", "text": "Hel"}, {"type": "output_text", "text": "lo"}]}


def resp(status="completed", output=(), **extra) -> dict:
    return {"id": "resp_1", "object": "response", "status": status, "output": list(output), **extra}


def test_completed_joins_message_text_and_keeps_tool_items_as_artifacts() -> None:
    bye = {**MSG, "id": "msg_b", "content": [{"type": "output_text", "text": "Bye"}]}
    call = {"type": "mcp_call", "id": "mcp_1", "name": "deploy", "output": "ok"}
    tools = {"type": "mcp_list_tools", "id": "mcpl_1", "server_label": "docs", "tools": []}
    result = map_response(FakeAgent(), resp(output=[{"type": "reasoning", "id": "rs_1"}, tools, MSG, call, bye]), {})
    assert result.state is TaskState.COMPLETED and result.message.parts == [TextPart(text="Hello\n\nBye")]
    assert [(a.artifact_id, a.name, a.parts[0].data, a.parts[0].mime_type) for a in result.artifacts] == [
        ("mcp_1", "mcp_call", call, "application/json"),
    ]


def test_completed_with_no_message_has_none() -> None:
    result = map_response(FakeAgent(), resp(), {})
    assert result.state is TaskState.COMPLETED and result.message is None


@pytest.mark.parametrize(("status", "state"), [
    ("queued", TaskState.SUBMITTED), ("in_progress", TaskState.WORKING), ("cancelled", TaskState.CANCELLED),
])
def test_status_maps_to_state(status, state) -> None:
    assert map_response(FakeAgent(), resp(status), {}).state is state


def test_incomplete_and_failed_carry_their_reason() -> None:
    incomplete = map_response(FakeAgent(), resp("incomplete", incomplete_details={"reason": "max_output_tokens"}), {})
    assert (incomplete.state, incomplete.status_message) == (TaskState.FAILED, "incomplete: max_output_tokens")
    failed = map_response(FakeAgent(), resp("failed", error={"code": "server_error", "message": "boom"}), {})
    assert (failed.state, failed.status_message) == (TaskState.FAILED, "boom")


def test_the_cursor_follows_continuity() -> None:
    data = resp(output=[MSG], conversation={"id": "conv_1"})
    by_id = map_response(FakeAgent(), data, {"approvals": {"old": {"kind": "openai", "path": None}}})
    assert by_id.cursor == "resp_1" and by_id.backend_state == {
        "cursor": "resp_1", "response_id": "resp_1", "conversation_id": "conv_1", "approvals": {},
    }
    assert map_response(FakeAgent(continuity="conversation"), data, {}).cursor == "conv_1"
    kept = map_response(FakeAgent(continuity="conversation"), resp(output=[MSG]), {"cursor": "conv_0"})
    assert kept.cursor == "conv_0"


def test_an_error_body_fails_with_its_code_and_message_and_keeps_the_state() -> None:
    body = json.dumps({"error": {"type": "invalid_request_error", "code": "unsupported_parameter",
                                 "param": "stream", "message": "Unsupported parameter: stream"}}).encode()
    result = map_error(FakeAgent(), 400, body, {"cursor": "conv_1"})
    assert result.state is TaskState.FAILED and not result.forget_context
    assert result.status_message == "unsupported_parameter: Unsupported parameter: stream"
    assert result.backend_state == {"cursor": "conv_1"}


def test_a_lost_conversation_tells_the_caller_to_start_over() -> None:
    body = json.dumps({"error": {"code": "conversation_not_found", "message": "Conversation not found"}}).encode()
    result = map_error(FakeAgent(continuity="conversation"), 404, body, {"cursor": "conv_gone"})
    assert result.forget_context and result.backend_state == {} and result.cursor is None
    assert "start a new conversation" in result.status_message


def test_a_non_json_error_names_the_status() -> None:
    result = map_error(FakeAgent(), 502, b"<html>Bad Gateway</html>", {})
    assert (result.state, result.status_message) == (TaskState.FAILED, "the agent answered HTTP 502")
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_mapping.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.hotline.backends.mapping'`.

- [ ] **Step 3: Implement `map_response` and `map_error`** as specified above (approval items are Task 4's; here they are left out of the artifacts and otherwise ignored).

- [ ] **Step 4: Run to verify they pass**

Run: `pytest tests/test_backend_mapping.py -v`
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
- Consumes: Task 3's `map_response`.
- Produces:
  - `approval_path(url: str) -> str | None`: the rest of `url` after its first `/approvals/` (query included), or `None` when there is no such segment, nothing follows it, or a path segment is `..`.
  - `map_response` collects approval items before it settles `completed` or `incomplete`. Prompt: `` f"{agent.title} asks to run `{display_name or name}` with {args}" ``, where `args` is `arguments` as written when it is a string, else `json.dumps(arguments)`; with no arguments it ends after the closing backtick. Metadata: `{"tool": name}`, plus `"session_scope": supports_session_approval` for n8n. Failures: `f"agent {agent.name} sent an approval request but has no approvals_url to answer it on"`, and `f"approval request {item_id} has no usable /approvals/ path"`.

- [ ] **Step 1: Write the failing tests**

```python
from kubed.hotline.backends.mapping import approval_path

N8N = FakeAgent(continuity="conversation", approvals_url="http://n8n.example.com/agent-webhook/assistant/approvals")
OPENAI_ITEM = {"type": "mcp_approval_request", "id": "mcpr_1", "name": "deploy",
               "arguments": '{"env": "prod"}', "server_label": "ops"}


def n8n_item(i: int, url: str | None = None) -> dict:
    return {"type": "approval_request", "id": f"call-{i}", "name": "send_email", "display_name": "Send email",
            "arguments": {"to": "ana@example.com"}, "supports_session_approval": True,
            "url": url or f"https://n8n-public.example.com/agent-webhook/assistant/approvals/run-7/call-{i}"}


def test_each_n8n_approval_is_a_pending_input_and_the_message_is_kept() -> None:
    result = map_response(N8N, resp(output=[MSG, n8n_item(1), n8n_item(2)], conversation={"id": "conv_1"}), {})
    assert result.state is TaskState.INPUT_REQUIRED and text(result) == "Hello" and result.artifacts == []
    assert [p.input_id for p in result.pending_inputs] == ["call-1", "call-2"]
    first = result.pending_inputs[0]
    assert (first.kind, first.options) == ("approval", ["approve", "reject"])
    assert first.prompt == 'Assistant asks to run `Send email` with {"to": "ana@example.com"}'
    assert first.metadata == {"tool": "send_email", "session_scope": True}
    assert result.backend_state["approvals"] == {
        "call-1": {"kind": "n8n", "path": "run-7/call-1"}, "call-2": {"kind": "n8n", "path": "run-7/call-2"},
    }


def test_an_openai_approval_shows_its_json_arguments_as_written() -> None:
    result = map_response(FakeAgent(), resp(output=[OPENAI_ITEM]), {})
    (pending,) = result.pending_inputs
    assert pending.prompt == 'Assistant asks to run `deploy` with {"env": "prod"}'
    assert pending.metadata == {"tool": "deploy"}
    assert result.backend_state["approvals"] == {"mcpr_1": {"kind": "openai", "path": None}}
    bare = map_response(FakeAgent(), resp(output=[{**OPENAI_ITEM, "arguments": ""}]), {})
    assert bare.pending_inputs[0].prompt == "Assistant asks to run `deploy`"


def test_approvals_come_before_incomplete() -> None:
    result = map_response(FakeAgent(), resp("incomplete", output=[OPENAI_ITEM], incomplete_details={"reason": "x"}), {})
    assert result.state is TaskState.INPUT_REQUIRED


def test_an_n8n_approval_without_approvals_url_fails_naming_the_setting() -> None:
    result = map_response(FakeAgent(), resp(output=[n8n_item(1)]), {})
    assert result.state is TaskState.FAILED and "approvals_url" in result.status_message
    assert result.pending_inputs == []


@pytest.mark.parametrize("url", [
    "https://n8n-public.example.com/agent-webhook/assistant/run-7/call-1",
    "https://n8n.example.com/approvals/",
    "https://n8n.example.com/approvals/run-7/../../admin",
])
def test_an_approval_url_without_a_usable_path_fails(url) -> None:
    result = map_response(N8N, resp(output=[n8n_item(1, url)]), {})
    assert result.state is TaskState.FAILED and "call-1" in result.status_message


def test_approval_path() -> None:
    assert approval_path("https://x.example.com/agent-webhook/a/approvals/run-7/call-1") == "run-7/call-1"
    assert approval_path("https://x.example.com/approvals/run/c?sig=1") == "run/c?sig=1"
    assert approval_path("https://x.example.com/a/run") is None
    assert approval_path("https://x.example.com/approvals/run/../../x") is None
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_mapping.py -v`
Expected: the new tests FAIL with `ImportError: cannot import name 'approval_path'`.

- [ ] **Step 3: Implement `approval_path` and the approval collection in `map_response`.**

- [ ] **Step 4: Run to verify they pass**

Run: `pytest tests/test_backend_mapping.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/mapping.py tests/test_backend_mapping.py
git commit -m "feat: n8n and OpenAI approval items become pending inputs"
```

---

### Task 5: Sending a turn (BCK-2, BCK-3, BCK-4, BCK-14, BCK-15, BCK-17 end to end)

**Files:**
- Create: `kubed/hotline/backends/openai_responses.py`
- Modify: `tests/mock_backends.py` (the two mock servers, `client_for`, `n8n_agent`, `openai_agent`, `text`)
- Test: `tests/test_backend_send.py`

**Interfaces:**
- Consumes: Task 2's protocols, `TurnResult`, `redact`; Tasks 3 and 4's `map_response`, `map_error`.
- Produces:
  - `auth_headers(agent: BackendAgent) -> dict[str, str]`: BCK-2.
  - `request_body(agent: BackendAgent, input: str | list[dict[str, Any]], cursor: str | None) -> dict[str, Any]`: `dict(agent.body)`, then `input`; the cursor under `previous_response_id` or `conversation` (per `continuity`) when not `None`; `model` when set; `stream: agent.stream`.
  - `class OpenAIResponsesBackend`: `__init__(self, agent: BackendAgent, client: httpx2.AsyncClient, on_progress: ProgressCallback | None = None)`, attribute `agent`; `async send(self, task: BackendTask, text: str) -> TurnResult` posts `request_body(agent, text, task.backend_state.get("cursor"))` to `agent.url`.
  - One private exchange method carries every request in this and later tasks: `anyio.fail_after(agent.timeout)` around the whole exchange (httpx2's own timeouts do not apply on an ASGI transport), and also `timeout=agent.timeout` to httpx2 for real sockets; HTTP status `>= 400` goes to `map_error`; a body that is not JSON fails with `the agent's response is not JSON`; `TimeoutError` fails with `f"the agent did not answer within {agent.timeout:g} s"`; `httpx2.TransportError` fails with `f"could not reach the agent: {exc}"`; every `status_message` goes through `redact(…, [token])`.
  - In `tests/mock_backends.py`: `N8nMock()` and `OpenAIMock(require_auth: bool = True)`, each with `.app` (Starlette), `.requests: list[Seen]` (every request, cancel posts included; `Seen` holds `host`, `path`, `headers` with lower-cased names, `json`), and for `OpenAIMock` `.arrived: anyio.Event`, `.closed: bool`, `.cancelled: list[str]`; `client_for(app, streaming=False) -> httpx2.AsyncClient` (an `async with` client over `httpx2.ASGITransport`; Task 7 adds `streaming=True`); `n8n_agent(**overrides)` (`url="http://n8n.example.com/agent-webhook/assistant/responses"`, `continuity="conversation"`, `approvals_url="http://n8n.example.com/agent-webhook/assistant/approvals"`, bearer `n8n-token`) and `openai_agent(**overrides)` (`url="http://openai.example.com/v1/responses"`, bearer `sk-test`). Build each mock inside the test, where an event loop runs.

The mocks, which reproduce the design's §5 table. Every `200` body is a full Response with `id` `resp_<n>`, counting from 1 per mock:

| `N8nMock` request | Answer |
|---|---|
| `POST /agent-webhook/assistant/responses` without `Authorization: Bearer n8n-token` | `401`, error code `unauthorized` |
| … with `"stream": true` | `400 {"error": {"type": "invalid_request_error", "code": "unsupported_parameter", "param": "stream", "message": "Unsupported parameter: stream"}}` |
| … with an unknown `conversation` | `404`, code `conversation_not_found` |
| … otherwise; `previous_response_id` and `model` are dropped | `200 completed`, a new `conv_<n>` when no `conversation` was sent, message `turn <k> of <conv>`; when `input` contains `email`, message `I need approval.` then `approval_request` items `call-1` and `call-2` (Task 4's shape, `url` `https://n8n-public.example.com/agent-webhook/assistant/approvals/run-1/call-<i>`), pending in `run-1` |
| `POST /agent-webhook/assistant/approvals/run-1/<call>` | unknown or answered: `404`, code `approval_not_found`; else `200 completed` in the same conversation, message `<call> approved` or `<call> rejected: <reason>` |

| `OpenAIMock` request | Answer |
|---|---|
| `POST /v1/responses`, input `leak` | `401`, message `bad key sk-test for https://bot:pw@openai.example.com` |
| … without `Authorization: Bearer sk-test`, or without `model` | `401` / `400` code `missing_required_parameter` |
| … with an unknown `previous_response_id` | `400`, code `previous_response_not_found` |
| … input `hang` | sets `mock.arrived`, waits forever; a `finally` sets `mock.closed = True` |
| … input `garbage` | `200 text/plain` `not json` |
| … input `deploy` with `tools` in the body | `200 completed`, one `mcp_approval_request` (`mcpr_<n>`, `deploy`, `'{"env": "prod"}'`, `ops`) |
| … input a list holding an `mcp_approval_response` | no `tools`: `400` code `missing_tools`; approve: `mcp_call` item and message `deployed`; reject: message `not deployed: <text of the user message item>` |
| … otherwise | `200 completed`, `resp_<n>`, message `turn <length of the previous_response_id chain>` |

- [ ] **Step 1: Write the failing tests**

```python
import httpx2
from mock_backends import (
    FakeAuth, FakeTask, N8nMock, OpenAIMock, client_for, n8n_agent, openai_agent, text,
)
from pydantic import SecretStr

from kubed.hotline.backends.openai_responses import OpenAIResponsesBackend
from kubed.hotline.domain import TaskState


async def test_the_first_turn_sends_body_then_hotlines_keys_and_no_cursor() -> None:
    mock = OpenAIMock()
    agent = openai_agent(model="gpt-5", body={"instructions": "Be brief.", "input": "x", "stream": True, "model": "y"})
    async with client_for(mock.app) as client:
        result = await OpenAIResponsesBackend(agent, client).send(FakeTask(), "hello")
    (sent,) = mock.requests
    assert sent.json == {"instructions": "Be brief.", "input": "hello", "model": "gpt-5", "stream": False}
    assert sent.headers["authorization"] == "Bearer sk-test" and sent.headers["content-type"] == "application/json"
    assert result.state is TaskState.COMPLETED and result.cursor == "resp_1"


async def test_header_auth_sends_the_bare_token_and_none_sends_nothing() -> None:
    mock = OpenAIMock(require_auth=False)
    header = FakeAuth(type="header", header="X-Api-Key", token=SecretStr("k-1"))
    async with client_for(mock.app) as client:
        await OpenAIResponsesBackend(openai_agent(model="gpt-5", auth=header), client).send(FakeTask(), "a")
        await OpenAIResponsesBackend(openai_agent(model="gpt-5", auth=FakeAuth()), client).send(FakeTask(), "b")
    assert mock.requests[0].headers["x-api-key"] == "k-1" and "authorization" not in mock.requests[0].headers
    assert "authorization" not in mock.requests[1].headers and "x-api-key" not in mock.requests[1].headers


async def test_previous_response_id_continues_an_openai_conversation() -> None:
    mock = OpenAIMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(openai_agent(model="gpt-5"), client)
        first = await backend.send(FakeTask(), "hello")
        second = await backend.send(FakeTask(backend_state={"cursor": first.cursor}), "again")
    assert mock.requests[1].json["previous_response_id"] == "resp_1" and "conversation" not in mock.requests[1].json
    assert text(second) == "turn 2"


async def test_conversation_continues_an_n8n_agent() -> None:
    mock = N8nMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(n8n_agent(), client)
        first = await backend.send(FakeTask(), "hello")
        second = await backend.send(FakeTask(backend_state={"cursor": first.cursor}), "again")
    assert "conversation" not in mock.requests[0].json
    assert mock.requests[1].json["conversation"] == "conv_1" and "previous_response_id" not in mock.requests[1].json
    assert text(second) == "turn 2 of conv_1"


async def test_n8n_drops_previous_response_id_so_the_conversation_restarts() -> None:
    mock = N8nMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(n8n_agent(continuity="previous_response_id"), client)
        first = await backend.send(FakeTask(), "hello")
        second = await backend.send(FakeTask(backend_state={"cursor": first.cursor}), "again")
    assert text(second) == "turn 1 of conv_2"


async def test_a_lost_n8n_conversation_fails_and_forgets_the_context() -> None:
    async with client_for(N8nMock().app) as client:
        result = await OpenAIResponsesBackend(n8n_agent(), client).send(FakeTask(backend_state={"cursor": "conv_gone"}), "hi")
    assert result.state is TaskState.FAILED and result.forget_context
    assert "start a new conversation" in result.status_message


async def test_n8n_refuses_stream() -> None:
    async with client_for(N8nMock().app) as client:
        result = await OpenAIResponsesBackend(n8n_agent(stream=True), client).send(FakeTask(), "hi")
    assert result.state is TaskState.FAILED and result.status_message.startswith("unsupported_parameter: ")


async def test_an_unparseable_body_fails() -> None:
    async with client_for(OpenAIMock().app) as client:
        result = await OpenAIResponsesBackend(openai_agent(model="gpt-5"), client).send(FakeTask(), "garbage")
    assert (result.state, result.status_message) == (TaskState.FAILED, "the agent's response is not JSON")


async def test_a_slow_agent_times_out() -> None:
    async with client_for(OpenAIMock().app) as client:
        result = await OpenAIResponsesBackend(openai_agent(model="gpt-5", timeout=0.05), client).send(FakeTask(), "hang")
    assert (result.state, result.status_message) == (TaskState.FAILED, "the agent did not answer within 0.05 s")


async def test_an_unreachable_agent_fails_without_leaking_userinfo() -> None:
    def refuse(request: httpx2.Request) -> httpx2.Response:
        raise httpx2.ConnectError("connect to https://bot:hunter2@openai.example.com failed", request=request)

    async with httpx2.AsyncClient(transport=httpx2.MockTransport(refuse)) as client:
        result = await OpenAIResponsesBackend(openai_agent(model="gpt-5"), client).send(FakeTask(), "hi")
    assert result.state is TaskState.FAILED and result.status_message.startswith("could not reach the agent: ")
    assert "hunter2" not in result.status_message


async def test_an_error_echoing_the_token_is_redacted() -> None:
    async with client_for(OpenAIMock().app) as client:
        result = await OpenAIResponsesBackend(openai_agent(model="gpt-5"), client).send(FakeTask(), "leak")
    assert result.state is TaskState.FAILED
    assert "sk-test" not in result.status_message and "pw@" not in result.status_message
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_send.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.hotline.backends.openai_responses'`.

- [ ] **Step 3: Implement the mocks per the tables, then `auth_headers`, `request_body`, `OpenAIResponsesBackend.send` and the exchange.**

- [ ] **Step 4: Run to verify they pass**

Run: `pytest tests/test_backend_send.py tests/test_backend_mapping.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/openai_responses.py tests/mock_backends.py tests/test_backend_send.py
git commit -m "feat: openai_responses send with both continuity modes, against n8n and OpenAI mocks"
```

---

### Task 6: Answering approvals (BCK-10, BCK-11, BCK-12, BCK-13)

**Files:**
- Modify: `kubed/hotline/backends/openai_responses.py`
- Test: `tests/test_backend_answer.py`

**Interfaces:**
- Consumes: Task 5's backend, exchange, `request_body`, mocks.
- Produces: `async answer(self, task: BackendTask, input_id: str, approve: bool, reason: str | None) -> TurnResult`.
  - `openai`: `POST agent.url` with `request_body(agent, items, None)` plus `previous_response_id = backend_state["response_id"]`, where `items` is `[{"type": "mcp_approval_response", "approval_request_id": input_id, "approve": approve}]`, followed by `{"type": "message", "role": "user", "content": reason}` when a reason is given.
  - `n8n`: `POST f"{approvals_url.rstrip('/')}/{path}"` with `auth_headers(agent)` and `{"approved": approve}`, plus `"reason"` only when rejecting with one. No `scope`, ever (BCK-13).
  - Then the merge, which the signature does not determine:

```python
entry = task.backend_state.get("approvals", {}).get(input_id)
if entry is None or input_id not in {p.input_id for p in task.pending_inputs}:
    raise UnknownInputError(input_id)          # before any request
result = ...                                    # the exchange for entry["kind"]
remaining = [p for p in task.pending_inputs if p.input_id != input_id]
if remaining and result.state in (TaskState.COMPLETED, TaskState.INPUT_REQUIRED):
    kept = {p.input_id for p in remaining}
    fresh = [p for p in result.pending_inputs if p.input_id not in kept]
    approvals = {k: v for k, v in task.backend_state["approvals"].items() if k in kept}
    result = result.model_copy(update={
        "state": TaskState.INPUT_REQUIRED,
        "pending_inputs": remaining + fresh,
        "backend_state": {**result.backend_state, "approvals": approvals | result.backend_state["approvals"]},
    })
```

- [ ] **Step 1: Write the failing tests**

```python
import pytest
from mock_backends import FakeTask, N8nMock, OpenAIMock, client_for, n8n_agent, openai_agent, text

from kubed.hotline.backends.base import UnknownInputError
from kubed.hotline.backends.openai_responses import OpenAIResponsesBackend
from kubed.hotline.domain import TaskState

TOOL = {"type": "mcp", "server_label": "ops", "server_url": "https://ops.example.com/mcp", "require_approval": "always"}


def waiting(result) -> FakeTask:
    return FakeTask(backend_state=result.backend_state, pending_inputs=result.pending_inputs)


async def test_n8n_answers_go_to_approvals_url_never_the_item_url() -> None:
    mock = N8nMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(n8n_agent(), client)
        asked = await backend.send(FakeTask(), "send an email")
        await backend.answer(waiting(asked), "call-1", True, None)
    sent = mock.requests[-1]
    assert (sent.host, sent.path) == ("n8n.example.com", "/agent-webhook/assistant/approvals/run-1/call-1")
    assert sent.json == {"approved": True} and sent.headers["authorization"] == "Bearer n8n-token"
    assert all(r.host != "n8n-public.example.com" for r in mock.requests)


async def test_one_of_two_answered_stays_input_required_until_the_last() -> None:
    mock = N8nMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(n8n_agent(), client)
        asked = await backend.send(FakeTask(), "send an email")
        one = await backend.answer(waiting(asked), "call-1", True, None)
        assert one.state is TaskState.INPUT_REQUIRED and text(one) == "call-1 approved"
        assert [p.input_id for p in one.pending_inputs] == ["call-2"] and set(one.backend_state["approvals"]) == {"call-2"}
        last = await backend.answer(waiting(one), "call-2", False, "not today")
    assert last.state is TaskState.COMPLETED and text(last) == "call-2 rejected: not today"
    assert mock.requests[-1].json == {"approved": False, "reason": "not today"}


async def test_a_reason_goes_only_with_a_rejection() -> None:
    mock = N8nMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(n8n_agent(), client)
        asked = await backend.send(FakeTask(), "send an email")
        await backend.answer(waiting(asked), "call-1", True, "looks fine")
    assert mock.requests[-1].json == {"approved": True}


async def test_openai_answers_resend_tools_and_continue_the_response() -> None:
    mock = OpenAIMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(openai_agent(model="gpt-5", body={"tools": [TOOL]}), client)
        asked = await backend.send(FakeTask(), "deploy")
        assert asked.state is TaskState.INPUT_REQUIRED
        done = await backend.answer(waiting(asked), "mcpr_1", True, None)
    sent = mock.requests[-1].json
    assert sent["previous_response_id"] == asked.backend_state["response_id"]
    assert sent["tools"] == [TOOL] and sent["model"] == "gpt-5"
    assert sent["input"] == [{"type": "mcp_approval_response", "approval_request_id": "mcpr_1", "approve": True}]
    assert done.state is TaskState.COMPLETED and text(done) == "deployed" and done.artifacts[0].name == "mcp_call"


async def test_an_openai_rejection_carries_the_reason_as_a_message_item() -> None:
    mock = OpenAIMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(openai_agent(model="gpt-5", body={"tools": [TOOL]}), client)
        asked = await backend.send(FakeTask(), "deploy")
        done = await backend.answer(waiting(asked), "mcpr_1", False, "too risky")
    assert mock.requests[-1].json["input"][1] == {"type": "message", "role": "user", "content": "too risky"}
    assert text(done) == "not deployed: too risky"


async def test_an_input_that_is_not_pending_raises_without_calling_the_agent() -> None:
    mock = N8nMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(n8n_agent(), client)
        asked = await backend.send(FakeTask(), "send an email")
        with pytest.raises(UnknownInputError):
            await backend.answer(waiting(asked), "call-9", True, None)
    assert len(mock.requests) == 1


async def test_answering_an_answered_approval_again_fails() -> None:
    mock = N8nMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(n8n_agent(), client)
        stale = waiting(await backend.send(FakeTask(), "send an email"))
        await backend.answer(stale, "call-1", True, None)
        again = await backend.answer(stale, "call-1", True, None)
    assert again.state is TaskState.FAILED and again.status_message.startswith("approval_not_found: ")
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_answer.py -v`
Expected: FAIL with `AttributeError: 'OpenAIResponsesBackend' object has no attribute 'answer'`.

- [ ] **Step 3: Implement `answer`** as specified above.

- [ ] **Step 4: Run to verify they pass**

Run: `pytest tests/test_backend_answer.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/openai_responses.py tests/test_backend_answer.py
git commit -m "feat: answer n8n and OpenAI approvals one input at a time"
```

---

### Task 7: Streaming (BCK-5)

**Files:**
- Modify: `kubed/hotline/backends/openai_responses.py`
- Create: `tests/streaming_asgi.py`
- Modify: `tests/mock_backends.py` (`OpenAIMock`'s stream rows; `client_for(app, streaming=True)` uses `StreamingASGITransport`)
- Test: `tests/test_backend_stream.py`

**Interfaces:**
- Consumes: Task 5's exchange and `OpenAIMock`.
- Produces:
  - With `agent.stream`, the exchange sends `Accept: text/event-stream` and reads the body as SSE: `data:` lines dispatch on a blank line, the event's type is the JSON's `type` (an `event:` line is ignored), `[DONE]` ends. `response.created` records `response.id`; `response.output_text.delta` appends to the text so far and awaits `on_progress(task.task_id, text_so_far)`; `response.output_item.done` collects the item; `response.completed`, `response.incomplete` and `response.failed` end the stream and their `response` goes to `map_response`, with the collected items as its `output` when that is empty. A status `>= 400` is read whole and goes to `map_error`. A stream that ends without one of the three fails with `the agent's stream ended before the response finished`.
  - `tests/streaming_asgi.py`: `StreamingASGITransport(app)`, an `httpx2.AsyncBaseTransport`. `httpx2.ASGITransport` buffers the whole body until the app returns, so no event reaches the adapter before the end; this one hands each body chunk over as it is sent. It must be entered and left in the test's own task (`async with client_for(...)` inside the test, never a fixture).

```python
class StreamingASGITransport(httpx2.AsyncBaseTransport):
    def __init__(self, app) -> None:
        self.app = app

    async def __aenter__(self):
        self._group = anyio.create_task_group()
        await self._group.__aenter__()
        return self

    async def __aexit__(self, *exc):
        self._group.cancel_scope.cancel()
        return await self._group.__aexit__(*exc)

    async def handle_async_request(self, request: httpx2.Request) -> httpx2.Response:
        body = await request.aread()
        chunks_in, chunks_out = anyio.create_memory_object_stream[bytes](16)
        head: dict = {}
        started, scope = anyio.Event(), anyio.CancelScope()
        delivered = False

        async def receive():
            nonlocal delivered
            if not delivered:
                delivered = True
                return {"type": "http.request", "body": body, "more_body": False}
            await anyio.sleep_forever()

        async def send(message):
            if message["type"] == "http.response.start":
                head.update(message)
                started.set()
            elif message["type"] == "http.response.body":
                await chunks_in.send(message.get("body", b""))
                if not message.get("more_body"):
                    chunks_in.close()

        async def run():
            with scope:
                try:
                    await self.app(asgi_scope(request), receive, send)   # the http scope from the request
                finally:
                    chunks_in.close()
                    started.set()

        self._group.start_soon(run)
        await started.wait()

        class Body(httpx2.AsyncByteStream):
            async def __aiter__(self):
                async for chunk in chunks_out:
                    yield chunk

            async def aclose(self):
                scope.cancel()

        return httpx2.Response(head.get("status", 500), headers=head.get("headers", []), stream=Body())
```

(`receive` hands the body over once, then waits; `asgi_scope` builds the `http` scope from the request's method, path, query and headers, as `httpx2.ASGITransport` does.)

`OpenAIMock` stream rows (`"stream": true`): otherwise → `response.created` (`resp_<n>`, `in_progress`), `response.output_text.delta` `Hel` then `lo`, `response.output_item.done` (the message item), `response.completed` (the full response); input `cut` → `response.created`, one delta, then the body ends; input `fail` → `response.created`, `response.failed` with `error.message` `boom`; input `hang` → `response.created`, a delta `…`, then sets `mock.arrived` and waits forever (`finally` sets `mock.closed`).

- [ ] **Step 1: Write the failing tests**

```python
from mock_backends import FakeTask, OpenAIMock, client_for, openai_agent, text

from kubed.hotline.backends.openai_responses import OpenAIResponsesBackend
from kubed.hotline.domain import TaskState


async def test_a_stream_reports_progress_and_maps_the_completed_response() -> None:
    mock, seen = OpenAIMock(), []

    async def progress(task_id: str, so_far: str) -> None:
        seen.append((task_id, so_far))

    async with client_for(mock.app, streaming=True) as client:
        backend = OpenAIResponsesBackend(openai_agent(model="gpt-5", stream=True), client, on_progress=progress)
        result = await backend.send(FakeTask(task_id="tsk_9"), "hello")
    sent = mock.requests[0]
    assert sent.json["stream"] is True and sent.headers["accept"] == "text/event-stream"
    assert seen == [("tsk_9", "Hel"), ("tsk_9", "Hello")]
    assert result.state is TaskState.COMPLETED and text(result) == "Hello" and result.cursor == "resp_1"


async def test_a_stream_that_ends_early_fails() -> None:
    async with client_for(OpenAIMock().app, streaming=True) as client:
        result = await OpenAIResponsesBackend(openai_agent(model="gpt-5", stream=True), client).send(FakeTask(), "cut")
    assert (result.state, result.status_message) == (
        TaskState.FAILED, "the agent's stream ended before the response finished",
    )


async def test_a_failed_event_fails_the_turn() -> None:
    async with client_for(OpenAIMock().app, streaming=True) as client:
        result = await OpenAIResponsesBackend(openai_agent(model="gpt-5", stream=True), client).send(FakeTask(), "fail")
    assert (result.state, result.status_message) == (TaskState.FAILED, "boom")
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_stream.py -v`
Expected: FAIL (`client_for` takes no `streaming=True`, then the backend reads SSE as JSON).

- [ ] **Step 3: Implement the transport, the mock's stream rows and the SSE path.**

- [ ] **Step 4: Run to verify they pass**

Run: `pytest tests/test_backend_stream.py tests/test_backend_send.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/openai_responses.py tests/streaming_asgi.py tests/mock_backends.py tests/test_backend_stream.py
git commit -m "feat: consume Responses SSE with progress callbacks"
```

---

### Task 8: Cancellation (BCK-16, `cancel`)

**Files:**
- Modify: `kubed/hotline/backends/openai_responses.py`
- Modify: `tests/mock_backends.py` (`OpenAIMock`: `POST /v1/responses/{id}/cancel` appends `id` to `mock.cancelled`; `resp_gone` answers `404`, `resp_405` answers `405`, `resp_slow` waits forever; any other answers `200` with `status: cancelled`)
- Test: `tests/test_backend_cancel.py`

**Interfaces:**
- Consumes: Tasks 5 and 7's exchange.
- Produces:
  - `CANCEL_TIMEOUT: float = 2.0` (module constant, so a test can shorten it).
  - The exchange, when its task is cancelled, cleans up shielded and re-raises; `response_id` is the id `response.created` gave, `None` until then:

```python
except anyio.get_cancelled_exc_class():
    with anyio.CancelScope(shield=True):
        if response is not None:
            await response.aclose()
        if agent.body.get("background") is True and response_id:
            await self._post_cancel(response_id)
    raise
```

  - `async cancel(self, task: BackendTask) -> None`: when `agent.body.get("background") is True` and `task.backend_state.get("response_id")`, the same best-effort post; else nothing. The post is `POST f"{agent.url.rstrip('/')}/{response_id}/cancel"` with `auth_headers(agent)` under `anyio.fail_after(CANCEL_TIMEOUT)`; any status, `httpx2.HTTPError` and `TimeoutError` are logged at DEBUG and swallowed.

- [ ] **Step 1: Write the failing tests**

```python
import anyio
import pytest
from mock_backends import FakeTask, OpenAIMock, client_for, openai_agent

from kubed.hotline.backends import openai_responses
from kubed.hotline.backends.openai_responses import OpenAIResponsesBackend


async def test_cancelling_a_turn_closes_the_request_and_posts_nothing() -> None:
    mock = OpenAIMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(openai_agent(model="gpt-5"), client)
        async with anyio.create_task_group() as group:
            group.start_soon(backend.send, FakeTask(), "hang")
            await mock.arrived.wait()
            group.cancel_scope.cancel()
    assert mock.closed and mock.cancelled == []


async def test_cancelling_a_background_stream_cancels_the_response() -> None:
    mock, ready = OpenAIMock(), anyio.Event()

    async def progress(task_id: str, so_far: str) -> None:
        ready.set()  # the delta comes after response.created, so the id is known

    agent = openai_agent(model="gpt-5", stream=True, body={"background": True})
    async with client_for(mock.app, streaming=True) as client:
        backend = OpenAIResponsesBackend(agent, client, on_progress=progress)
        async with anyio.create_task_group() as group:
            group.start_soon(backend.send, FakeTask(), "hang")
            await ready.wait()
            group.cancel_scope.cancel()
    assert mock.closed and mock.cancelled == ["resp_1"]


@pytest.mark.parametrize("response_id", ["resp_gone", "resp_405"])
async def test_cancel_ignores_404_and_405(response_id) -> None:
    mock = OpenAIMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(openai_agent(model="gpt-5", body={"background": True}), client)
        await backend.cancel(FakeTask(backend_state={"response_id": response_id}))
    assert mock.cancelled == [response_id]


async def test_cancel_gives_up_after_its_cap(monkeypatch) -> None:
    monkeypatch.setattr(openai_responses, "CANCEL_TIMEOUT", 0.05)
    async with client_for(OpenAIMock().app) as client:
        backend = OpenAIResponsesBackend(openai_agent(model="gpt-5", body={"background": True}), client)
        with anyio.fail_after(1):
            await backend.cancel(FakeTask(backend_state={"response_id": "resp_slow"}))


async def test_cancel_without_background_sends_nothing() -> None:
    mock = OpenAIMock()
    async with client_for(mock.app) as client:
        await OpenAIResponsesBackend(openai_agent(model="gpt-5"), client).cancel(FakeTask(backend_state={"response_id": "resp_1"}))
    assert mock.requests == []
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_cancel.py -v`
Expected: FAIL (`cancel` is missing; no cancel post is made).

- [ ] **Step 3: Implement the shielded cleanup, `_post_cancel` and `cancel`.**

- [ ] **Step 4: Run to verify they pass**

Run: `pytest tests/test_backend_cancel.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add kubed/hotline/backends/openai_responses.py tests/mock_backends.py tests/test_backend_cancel.py
git commit -m "feat: shielded cancellation and best-effort background cancel"
```

---

### Task 9: The registry, and the config's agents driving it (BCK-1)

**Files:**
- Create: `kubed/hotline/backends/registry.py`
- Modify: `kubed/hotline/backends/__init__.py` (export `AgentBackend`, `BackendRegistry`, `OpenAIResponsesBackend`, `TurnResult`, `UnknownInputError`)
- Modify (wiki submodule): `wiki/superpowers/specs/backends.md`
- Test: `tests/test_backend_registry.py`

**Interfaces:**
- Consumes: Task 5's `OpenAIResponsesBackend`; the config plan's `load` and `AgentConfig`, only through `pytest.importorskip`.
- Produces: `ADAPTERS: dict[str, type[OpenAIResponsesBackend]] = {"openai_responses": OpenAIResponsesBackend}`; `class BackendRegistry`: `__init__(self, agents: Iterable[BackendAgent], client: httpx2.AsyncClient, on_progress: ProgressCallback | None = None)`, which builds one backend per agent and raises `ValueError` naming an unknown `kind`; `__getitem__(self, name: str) -> AgentBackend` (`KeyError` for an unknown name); `__contains__(self, name: object) -> bool`. The hub owns the client and closes it.

- [ ] **Step 1: Write the failing tests**

```python
import json

import httpx2
import pytest
from mock_backends import FakeAgent, FakeTask, N8nMock, client_for, n8n_agent, openai_agent

from kubed.hotline.backends import BackendRegistry, OpenAIResponsesBackend
from kubed.hotline.domain import TaskState


async def test_the_registry_maps_each_agent_to_its_backend() -> None:
    async with httpx2.AsyncClient() as client:
        registry = BackendRegistry([openai_agent(), n8n_agent(name="helper")], client)
        assert isinstance(registry["helper"], OpenAIResponsesBackend) and registry["helper"].agent.name == "helper"
        assert "assistant" in registry and "nobody" not in registry
        with pytest.raises(KeyError):
            registry["nobody"]


async def test_an_unknown_kind_is_refused() -> None:
    async with httpx2.AsyncClient() as client:
        with pytest.raises(ValueError, match="webhook"):
            BackendRegistry([FakeAgent(kind="webhook")], client)


async def test_a_loaded_agent_config_drives_the_backend() -> None:
    config = pytest.importorskip("kubed.hotline.config")  # lands with 2026-12-03-config-and-cli
    agent = {
        "name": "assistant", "description": "n8n", "kind": "openai_responses",
        "url": "http://n8n.example.com/agent-webhook/assistant/responses", "continuity": "conversation",
        "approvals_url": "http://n8n.example.com/agent-webhook/assistant/approvals",
        "auth": {"type": "bearer", "token": {"env": "N8N_TOKEN"}},
    }
    loaded = config.load([], environ={"HOTLINE_AGENTS": json.dumps([agent]), "N8N_TOKEN": "n8n-token"})
    async with client_for(N8nMock().app) as client:
        result = await BackendRegistry(loaded.config.agents, client)["assistant"].send(FakeTask(), "hello")
    assert result.state is TaskState.COMPLETED and result.cursor == "conv_1"
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_backend_registry.py -v`
Expected: FAIL with `ImportError: cannot import name 'BackendRegistry'` (the last test skips until the config plan merges).

- [ ] **Step 3: Implement `BackendRegistry` and the exports.** Wiki: drop *(proposed)* from BCK-1 to BCK-16. BCK-17 keeps it until the hub deletes the context record; DOM-4 to DOM-7 keep theirs until their wire forms land.

- [ ] **Step 4: Run the full check**

Run: `ruff check . && pytest && python scripts/generate_wiki.py --check`
Expected: PASS

- [ ] **Step 5: Commit (wiki first, then the repo)**

```bash
git -C wiki add superpowers/specs/backends.md
git -C wiki commit -m "spec: the openai_responses adapter shipped (BCK-1 to BCK-16)"
git add kubed/hotline/backends tests/test_backend_registry.py wiki
git commit -m "feat: BackendRegistry maps configured agents to their backends"
```

### Task 10: Polling a background response (BCK-18)

**Files:**
- Modify: `kubed/hotline/backends/openai_responses.py`
- Modify: `tests/mock_backends.py` (`OpenAIMock` answers a `background: true` request `queued`, then serves `GET /v1/responses/{id}` as `in_progress` once and `completed` after)
- Test: `tests/test_backend_background.py`

**Interfaces:**
- Consumes: Task 5's private exchange method and `map_response`; Task 8's `cancel`.
- Produces: `POLL_INTERVAL: float = 2.0` in `openai_responses.py` (module constant, so tests can patch it to `0`).

- [ ] **Step 1: Write the failing tests**

```python
async def test_background_response_is_polled_to_completion(monkeypatch) -> None:
    monkeypatch.setattr(openai_responses, "POLL_INTERVAL", 0)
    mock = OpenAIMock()
    async with client_for(mock.app) as client:
        backend = OpenAIResponsesBackend(openai_agent(body={"background": True}), client)
        result = await backend.send(FakeTask(), "Hi")
    assert result.state is TaskState.COMPLETED
    assert [(r.method, r.path) for r in mock.requests] == [
        ("POST", "/v1/responses"), ("GET", "/v1/responses/resp_1"), ("GET", "/v1/responses/resp_1")]
    assert all(r.headers["authorization"] == "Bearer sk-test" for r in mock.requests)

async def test_background_poll_stops_at_the_agent_timeout(monkeypatch) -> None:
    # OpenAIMock(stuck=True) answers in_progress forever
    monkeypatch.setattr(openai_responses, "POLL_INTERVAL", 0.01)
    async with client_for(OpenAIMock(stuck=True).app) as client:
        result = await OpenAIResponsesBackend(openai_agent(body={"background": True}, timeout=0.2), client).send(FakeTask(), "Hi")
    assert result.state is TaskState.FAILED and "did not answer within" in result.status_message
```

(`Seen` gains `method`; `OpenAIMock(stuck: bool = False)`.)

- [ ] **Step 2: Run them to verify they fail**

Run: `pytest tests/test_backend_background.py -v`
Expected: FAIL (the first returns `submitted` after one POST).

- [ ] **Step 3: Implement the poll in `send` and `answer`**

After mapping a non-streaming response whose `status` is `queued` or `in_progress`, `GET f"{agent.url.rstrip('/')}/{response_id}"` with `auth_headers(agent)` every `POLL_INTERVAL` seconds, re-mapping each body, until the status is neither. The whole loop sits inside the exchange's `anyio.fail_after(agent.timeout)`. The `response_id` is in `backend_state` from the first answer, so a cancel during the poll reaches BCK-16's best-effort post.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pytest tests/test_backend_background.py tests/test_backend_cancel.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git -C wiki add superpowers/specs/backends.md   # BCK-18 without its *(proposed)*
git -C wiki commit -m "spec: BCK-18 shipped"
git add kubed/hotline/backends/openai_responses.py tests/mock_backends.py tests/test_backend_background.py wiki
git commit -m "feat: poll background responses until they finish (BCK-18)"
```

---

## Spec coverage

| Requirement | Task |
|---|---|
| DOM-4 to DOM-7 (domain side) | 1 |
| DOM-8 (`task_id`, `backend_state`, `pending_inputs` as `BackendTask`) | 2 |
| BCK-1 | 2 (protocol, `TurnResult`), 9 (`BackendRegistry`) |
| BCK-2, BCK-3, BCK-4, BCK-14 | 5 |
| BCK-5 | 7 |
| BCK-6 | 3 |
| BCK-7, BCK-8, BCK-9 | 4 (mapping), 6 (the join on answer) |
| BCK-10 to BCK-13 | 6 |
| BCK-15 | 2 (`redact`), 5 (applied to every result) |
| BCK-16 | 8 |
| BCK-17 | 3 (`forget_context`), 5 (n8n end to end); the record is deleted by the hub (BCK-19) |
| BCK-18 | 10 |
| BCK-19 | 2 (`cursor`, `forget_context` on `TurnResult`); the hub's half is sub-issue 4 |
