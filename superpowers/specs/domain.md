# Domain

The model every backend is normalized into, shaped on A2A 1.0 (`a2a.proto`, v1.0.1). Lives in
`kubed/hotline/domain/`. How each type is stored is [state](state.md); how it is written on each
wire is [MCP surface](mcp-surface.md) and [A2A](a2a.md).

## Agent cards

**DOM-1.** An `AgentCard` is one directory entry:

| Field | Type | Notes |
|---|---|---|
| `namespace` | slug | MAIL-1; `default` unless the entry or the member names another |
| `name` | slug | CFG-8's rule; unique within its namespace among configured agents and members |
| `title` | `str` | Defaults to `name` |
| `description` | `str` | Routing description shown to callers and models |
| `kind` | `str` | The backend's kind (BCK-20), or `member` for a live session (*(proposed)*: `inbox` for an inbox, MAIL-23) |
| `status` | `Literal["online", "busy", "offline"]` | A configured agent is `online` when `enabled`, else `offline`; a member's comes from its presence and heartbeat (MBR-2) (*(proposed)*: an inbox is `online` while it is live, MAIL-30, else `offline`) |
| `skills` | `list[AgentSkill]` | `{id, name, description, tags}` |
| `labels` | `dict[str, str]` | A member's labels (MBR-18); empty for a configured agent (*(proposed)*: the field goes with labels, MCP-23) |
| `capabilities` | `{streaming, multi_turn, approvals, push_notifications}` | DOM-3 |
| `metadata` | `dict` | Display only; never a credential or an internal URL |

**DOM-2.** An agent with no configured skills gets one, `{id: "default", name: title,
description}`, because A2A requires `skills`.

**DOM-3.** `capabilities` is the backend's (BCK-22). `streaming` is `true` by
default: it is what Hotline offers callers (A2A-10), not what the backend does. Whether the backend
streams is `metadata.backend_streaming`. `push_notifications` is `false`: push is not served (A2A-17). `multi_turn` and `approvals` are `true` for `openai_responses`.

## Task states

**DOM-4.** A task is in one of these states, written three ways:

| Domain and MCP JSON | A2A 1.0 wire | MCP tasks extension `status` | Terminal |
|---|---|---|---|
| `submitted` | `TASK_STATE_SUBMITTED` | `working` | no |
| `working` | `TASK_STATE_WORKING` | `working` | no |
| `input_required` | `TASK_STATE_INPUT_REQUIRED` | `input_required` | no (interrupted) |
| `completed` | `TASK_STATE_COMPLETED` | `completed` | yes |
| `failed` | `TASK_STATE_FAILED` | `failed` | yes |
| `cancelled` | `TASK_STATE_CANCELED` | `cancelled` | yes |
| `rejected` | `TASK_STATE_REJECTED` | `failed` | yes |

The A2A spelling has one L. `rejected` is a refused message (MAIL-35). The MCP tasks
extension has no such status, so it shows `failed`, with the reason as its status message. No
backend produces `rejected`, and none produces A2A's `TASK_STATE_AUTH_REQUIRED`.

## Parts, messages, artifacts, pending inputs

**DOM-5.** A `Part` is a `TextPart` (`{kind: "text", text}`) or a `DataPart`
(`{kind: "data", data, mime_type}`). On the A2A wire a part has no `kind`: it is `{"text": …}` or
`{"data": …, "mediaType": …}`.

**DOM-6.** A `Message` is `{message_id, role: "user" | "agent", parts, created_at}`
(A2A roles `ROLE_USER` / `ROLE_AGENT`). An `Artifact` is `{artifact_id, name, parts, metadata}`.

**DOM-7.** A `PendingInput` is `{input_id, kind: "approval" | "question", prompt,
options, required, metadata}`. A task can carry several at once. `options` is a choice's values,
and is empty for an approval or an open question; `required` defaults to `true`. Its value's schema
is derived, never stored, by `PendingInput.value_schema()`:
- an approval: `{"type": "boolean", "title": <prompt>}`;
- a question with options: `{"type": "string", "enum": <options>, "title": <prompt>}`;
- an open question: `{"type": "string", "title": <prompt>}`.

A view's pending input is `PendingInputView`, the `PendingInput` plus `value_schema` (MCP-11,
A2A-9). The field is not named `schema`, which shadows `BaseModel.schema`.

## Records

**DOM-8.** A `TaskRecord` has:

| Field | Type | Notes |
|---|---|---|
| `task_id` | `str` | `tsk_` + a ULID or UUIDv7 |
| `context_id` | `str` | `ctx_` + a ULID; groups the turns of one conversation |
| `agent` | `str` | The target agent's address, `<namespace>/<name>` (MAIL-1) |
| `caller` | `str` | MCP-1's identity, or `a2a` |
| `sender` *(proposed)* | `{subject, username} \| None` | The person who sent it (AUTH-7); null with no auth |
| `state` | DOM-4 | |
| `version` | `int` | +1 on every write |
| `turn` | `int` | The turn running or last run, from 1 |
| `runner_key` | `str \| None` | The Docket key running the current turn (STA-9) |
| `notice` *(to go)* | `str \| None` | The `member_key` of a sender proven on its send, whose box the states it must see reach (MAIL-22) |
| `told` *(to go)* | `str \| None` | What the sender was last told, `<state>:<turn>`, inline or by mail; empty while its call waits on the task (MAIL-22) |
| `queue` | `bool` | Whether it waits its turn in its conversation's queue (STA-17); `false` for mail; never returned to a caller |
| `status_message` | `str \| None` | Short progress or error summary, sanitized (BCK-15) |
| `messages` | `list[Message]` | In order; an agent's sanitized (BCK-15) |
| `artifacts` | `list[Artifact]` | Sanitized (BCK-15) |
| `pending_inputs` | `list[PendingInput]` | Non-empty while `input_required`, and while `working` on an answer (the inputs it answers, kept for the backend); empty once the task is terminal. Each `prompt` and `metadata` sanitized (BCK-15) |
| `backend_state` | `dict` | The adapter's cursor; never returned to a caller |
| `created_at`, `updated_at` | ISO-8601 UTC | |

**DOM-9.** A `ContextRecord` is keyed by `(caller, agent address, context_id)` and
holds `{latest_task_id, backend_cursor, updated_at}`. Keying by caller means no caller can continue
another's backend conversation by guessing a `context_id`.

**DOM-10.** A task's `message` is the concatenation of the text parts of the task's
latest `agent` message, or `null` when there is none.
