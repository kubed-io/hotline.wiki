# State

Where tasks and contexts are kept, how a waiter learns of a change, and where a backend turn runs.
Hotline writes no store, bus or queue of its own: it uses `kubed-mcp`'s `Store` (STO-1 to STO-14),
`Bus` (BUS-1 to BUS-7), Docket through the tasks component (TSK, QUE-1 to QUE-3, QUE-10) and, for
members, `Inbox` (QUE-4 to QUE-9). Everything rides one store: the `store` section (`engine`:
`memory` | `redis`) and, on Redis, the `redis` section.

## Use cases

- Two replicas share one Redis: a task started on one is read, woken and cancelled from the other
  (`tests/test_replicas.py`).
- A replica dies mid-turn; the caller gets a clear failure, and the agent never receives the
  message twice (STA-11, `tests/test_hub_turns.py`). No end-to-end test covers it: in one
  process a replica's teardown always runs `stop_hub` first, so it can't die mid-turn without
  `stop()`, which is STA-14's case.
- A developer runs one process on the memory engine and every behaviour is the same
  (`tests/test_e2e.py`).

## Records and keys

**STA-1.** Records are JSON values in the `Store` (STO-5), under the store's prefix, each key
carrying its tenant as `t:<tenant>:` (TNT-4):

| Key | Value | Expiry |
|---|---|---|
| `t:<tenant>:task:<task_id>` | `TaskRecord` | `hub.task_ttl`, reset on every write |
| `t:<tenant>:ctx:<caller>:<namespace>/<name>:<context_id>` | `ContextRecord` | `hub.context_ttl`, reset on every write |
| `t:<tenant>:open:<caller>:<agent>` | the ids of the open mail tasks `<caller>` sent to `<agent>`, oldest first, at most 100 (the oldest dropped): a task joins it when it is created and leaves it when it ends, whatever ends it (an answer, a refusal, a cancel, its `expire:` timer, a stop); a reader skips an id whose task has ended, and a write that adds an id drops those (MAIL-33) | `members.answer_timeout` (`mail.answer_timeout` once CFG-20 is built) plus 60 s, reset on every write |
| `t:<tenant>:queue:<caller>:<namespace>/<name>:<context_id>` *(proposed)* | a conversation's queue, `[[task_id, turn], …]`, oldest first (STA-17) | `hub.context_ttl`, reset on every write |
| `t:<tenant>:ans:<message_id>` | the task id an answering message completed, so its redelivery finds it | `hub.task_ttl` |
| `t:<tenant>:idx:caller:<caller>` | `[[task_id, created_at], …]`, newest first, at most 500 | `hub.task_ttl` |
| `t:<tenant>:idx:ctx:<caller>:<namespace>/<name>:<context_id>` | `[task_id, …]`, newest first, at most 100 | `hub.context_ttl` |
| `t:<tenant>:member:<member_key>` *(to go)* | the member's record (MBR-2) | `members.record_ttl` |
| `t:<tenant>:presence:<member_key>` *(to go)* | the member's presence | `members.ttl`; a join's first is `members.join_ttl`; a renewal (MBR-26) writes `members.join_ttl` for a member a runner joined, `members.ttl` otherwise |
| `t:<tenant>:name:<namespace>/<name>` *(to go)* | the claim of a name, the member key holding it (MAIL-6) | as the record; an `open` name's claim `members.message_ttl`, else `members.record_ttl` |
| `t:<tenant>:mid:<member_id>` *(to go)* | the claim of a session's `member_id`, the member key it is bound to (MBR-16) | as the record |
| `t:<tenant>:idx:members` *(to go)* | the tenant's roster, the keys of its members | as the record |
| box `t:<tenant>:<member_key>` *(to go)* | the member's `Inbox` box (the store adds `inbox:`) | `members.message_ttl` (else `members.record_ttl`) after its latest message; each message the same from its send |
| `t:<tenant>:wake:<member_key>` *(to go)* | the box's wake (MAIL-8) | `members.message_ttl` (else `members.record_ttl`), reset on every write |
| `t:<tenant>:idx:wakes` *(to go)* | the keys of the tenant's boxes that have a wake, so `GET /agents?wake=` finds open ones; a cleared wake leaves with the next write | `members.message_ttl` (else `members.record_ttl`), reset on every write |
| `t:<tenant>:grant:<sha256>` *(to go)* | a read address (MCP-36), `{member_key, token_hash}` | `members.join_ttl`, deleted by its read |
| `t:<tenant>:mcp:<mcp_task_id>` | the park index: `{task_id, caller}` of the Hotline task a path A MCP task parked on (MCP-15, STA-13); never cleared | `hub.input_timeout` plus 300 s |
| Docket `t:<tenant>:turn:<task_id>:<n>`, `t:<tenant>:expire:<task_id>` | a task's turn (its `runner_key`) and its mail's expiry timer (MAIL-16) | until they run |
| Docket `t:<tenant>:input:<task_id>:<turn>` | a task's input timeout (STA-16) | until it runs |
| Docket `t:<tenant>:queued:<task_id>:<turn>` *(proposed)* | a queued turn's fallback check (STA-18) | until it runs |
| Docket `t:<tenant>:lapse:<member_key>`, `t:<tenant>:stuck:<member_key>:<attempt>`, `t:<tenant>:hook:<member_key>:<attempt>` *(to go)* | a presence's lapse, a wake's stuck timer and its webhook call (MAIL-21) | until they run |
| topic `t:<tenant>:cancel:task:<task_id>`, `changed:t:<tenant>:task:<task_id>` | the bus topics that stop a turn (STA-13) and announce a task write (BUS-5) | none: best effort |
| topic `t:<tenant>:wake`, `t:<tenant>:wake.stuck` *(to go)* | a wake, and a wake that went `stuck` (MAIL-7, MAIL-21) | none: best effort |

`<caller>` is the caller's address, `<namespace>/<name>` (MCP-2): the bare name in a header
is read as `default/<name>`.

*(proposed)* An inbox (MAIL-23), its messages' states, its liveness (MAIL-30) and its notification
series (MAIL-36) are records under the tenant too, each kept by `hub/records.py`'s builders, and a
notification's repeat is a one-shot Docket timer under the tenant. `<caller>` becomes the caller's
name, subject and client (AUTH-3). Keys of members, wakes, read addresses and the pair index are
not read after the upgrade, and nothing migrates them.

*(to go)* A member's box is `kubed-mcp`'s `Inbox`, keyed by the member key under its tenant (MAIL-6), and
lives
`members.message_ttl` after its latest message (MAIL-5); unset, `members.record_ttl`. A message in it is
never taken past that age.

Every key, box, Docket key and bus topic carries its tenant: `t:<tenant>:` follows the store's
prefix, so `task:<task_id>` in the `work` tenant is `t:work:task:<task_id>`, and the `default`
tenant's keys carry `t:default:` the same way (TNT-4). One function formats the segment and it
refuses a tenant that is not a slug. No lookup reads across tenants. Keys written before tenants
are not read: there is no migration.

**STA-2.** Every change to a record is a `Store.update` (STO-6), so two writers never lose each
other's change; `version` is raised inside the mutator. Creation is `Store.update(create=True)`: it
writes only when the key is absent, and otherwise returns the record already there, so a
redelivered create (STA-10) never overwrites a task.

**STA-3.** Creating a task writes the record, then prepends it to both indexes. An
index entry whose task has expired reads as missing through `Store.get_many` and is dropped the
next time that index is updated. A caller with more than 500 live tasks lists the newest 500.

**STA-4.** No request path calls `Store.keys()` (STO-9).

## Waiting

**STA-5.** Every task write passes `notify=True` (BUS-5). A wait for a change is
`Bus.wait_for(f"changed:task:{task_id}", check, timeout=…)` (BUS-4), where `check` reads the record
and returns it when `version` is past the caller's, or the state is terminal or `input_required`,
and `None` otherwise. Listening starts before the first check, so no change is missed. A `None`
from the bus in under half the timeout, with the record unchanged, is a closed bus: `TaskRecords.wait`
raises `WatchStopped`, and each caller returns the task as it is or ends its stream naming the task
to poll.

## Turns

**STA-6.** A turn is one outbound backend exchange: the first message, a follow-up,
or one approval answer. Each turn runs as Docket work, never in a request handler or an in-process
task group.

**STA-7.** Where a turn runs:
- an MCP `send_message` running as an MCP task (MCP-12, path A) runs the turn inside its own
  execution, and never enqueues a second task to wait on (QUE-10); *(proposed)* except a task that
  waits in its conversation's queue, whose turn is Docket work as below (STA-18);
- every other front door enqueues `work.turn(tenant, task_id, n)` with key
  `t:<tenant>:turn:<task_id>:<n>` and waits on the bus in the request.

**STA-8.** The turn function is registered with `TasksComponent(work=[turn])`
(TSK-9), so every replica's worker can run it.

**STA-9.** A turn claims the task before it sends: one `Store.update` sets
`runner_key` to the runner's key and `turn` to its number, only when no other runner holds
the task. It sets `backend_state.sent_turn` just before the POST, and clears `runner_key` when the
turn ends. The runner's key is path B's Docket key `t:<tenant>:turn:<task_id>:<n>`, or path A's
`mcp:<request id>`; a runner clears its own key on every exit through its cleanup, and a
caller's cancel recovers the rest.

**STA-10.** A new task's id exists before its work is deferred. `carry=` (TSK-6) mints
`tsk_…` for each request that may start a task and carries it as `hotline-carried-task`; path A
creates the record under that id or finds it. Other paths create the record before enqueueing.

**STA-11.** A runner that finds `runner_key` equal to its own key and `sent_turn`
equal to `turn` with no result is a redelivery (QUE-2's at-least-once). It marks the task
`failed` with `interrupted by a restart; send again` and does not send the message again. When
`sent_turn` is behind `turn`, nothing was sent, and it sends. A redelivered request finds its own
message by id, so it neither adds the message again nor starts a second task.

**STA-12.** `tasks.concurrency` defaults to `20` (CFG-5): one worker slot per running
turn.

## A conversation's queue

**STA-17.** *(proposed)* Each conversation with a configured agent whose backend entry has
`queue: true` (BCK-31) keeps its open tasks in order, in its queue (STA-1), built only by
`hub/records.py`. Its entries are `[task_id, turn]`, so a later turn of a task can wait in it too;
the head is a task, and its own later turns never wait behind it.
- A task joins it when it is created, by a compare-and-set, so the order is the order in which the
  joins landed. A redelivered send finds its task already made, and joins only if its entry is
  missing and the task is still `submitted` at turn 0. A task created ended (STA-13) joins no
  queue. A failed join is logged by type and never raised.
- A task leaves it when it ends, however it ends: completed, failed, cancelled, timed out at an
  input (STA-16), or stopped (STA-14). The leave is in the task write that ends it, as an open mail
  task's is (STA-1). A failed leave is logged by type and never raised.
- The head is the task of the first entry whose task is neither ended nor gone. A task that waits
  on an input is still the head until it ends. A reader skips an entry whose task has ended or
  gone, and a write drops them. A task whose entry is missing (its join failed, or the queue
  expired) counts as the head: it runs rather than wait for a leave that will never come. A head
  left `working` by a cursor write that ran out of time (STA-13) holds its queue until a cancel or
  a redelivery (STA-11) ends it, or its record expires (`hub.task_ttl`).
- A task behind the head is `submitted`, with the `status_message`
  `waiting for the tasks before it in this conversation`. The claim of its turn clears it.
- Mail joins no queue (MAIL-32), nor does a task with `queue: false`.

**STA-18.** *(proposed)* A task behind its queue's head when it is accepted waits, and its turn
runs only as Docket work, whichever door sent it (STA-7). Nothing waits for a queue in a worker, so
more waiting tasks than `tasks.concurrency` (STA-12) never delay a turn of another conversation:
- Every task that joins a queue has its fallback check `t:<tenant>:queued:<task_id>:<n>` armed
  60 seconds out before it is created, so a crash anywhere after still leaves it a way to run. A
  waiting task's turn is not queued when it is accepted: only its fallback is armed.
- The write that ends a head and takes it off its queue queues the new head's turn at once as
  `t:<tenant>:turn:<task_id>:<n>`, best effort: a failure is logged by type, and the fallback runs
  it. A task that ends is the head when every entry before it has ended or gone. The write that
  ends a task behind the head starts nothing.
- The fallback check, when it runs, does nothing for a task that has ended or has run that turn.
  It queues the turn of a head, and arms itself again 60 seconds out for a task still behind one,
  so it fires every 60 seconds while its task waits, each time on a worker only for that check. It
  is how a waiting task whose head ended without starting it, as across a restart, still runs.
- As a guard, a turn reads the queue before its claim. Not its task's head, it arms the fallback
  and ends at once, with nothing claimed or written. No door or check queues such a turn.
- A head's turn runs where STA-7 says. When both a path A execution and a Docket turn queued by
  the head's predecessor reach it, the claim (STA-9) lets one run it: a Docket turn that loses
  ends, and a path A execution that loses waits on the task.

## Cancel and shutdown

**STA-13.** A cancel, from any replica, sets `state = "cancelled"` through `Store.update`
unless the task is already terminal, then stops the runner. Path B calls
`docket.cancel(runner_key)`; path A publishes the bus topic `t:<tenant>:cancel:task:<id>`, which the
runner's replica hears. Of a cancel racing a completion, whichever writes first wins, and the
other sees its state. A cancel writes `status_message` `cancelled by the caller`. A path A
execution cancelled before its claim (MCP `tasks/cancel`, or the caller's cancel landing during
accept, the listen setup or the claim's write) ends its task `cancelled` the same way, through a
shielded `Hub.abandon`, with nothing sent; a sent turn is left to STA-11 or the runner's own
cleanup. A send on either path cancelled after it claimed its conversation and before its task
was written writes the task ended the same way, shielded, so the conversation's latest task is
never one nobody will create. Every shielded cleanup gives up after 10 seconds, each on its own,
with one warning naming the task and what was left undone; the cancellation, or the call's result,
then goes on. The shielded write of the backend's
cursor (or of the forgotten context) has the same 10 seconds, but running out fails it as a store
error does: the result is never applied, and the task stays `working` under its runner until STA-11
or a caller's cancel ends it. A redelivered turn that finds its task terminal clears its own `runner_key`; a path A
cancel nobody hears clears the key and tells the backend. A running path A turn holds one Redis
subscription.

Mismatch: the code holds a conversation whose claim names a task not yet created busy until the
claim lapses (10 seconds, `CLAIM_GRACE`). No conversation is busy once MAIL-32 is built.

A task parked at an input on path A (MCP-15) runs no code, so fastmcp-tasks' `tasks/cancel`
reaches no `CancelledError`. Hotline's `TaskCancels` middleware hears it instead: after
fastmcp-tasks' own handler succeeds, it looks the MCP task up in the park index
(`t:<tenant>:mcp:<mcp_task_id>`, in the request's tenant) and acts as the caller the index
recorded. A task still `input_required` is only dismissed: it keeps its pending inputs and its
state, because `tasks/cancel` carries no reason and headless Claude Code cancels a task that asks
(MCP-17); an answer, `cancel_task` or `hub.input_timeout` (STA-16) ends it. A task that has moved on
since it parked (answered another way, and now `working`) is cancelled as above. A task that has
already ended, or an MCP task Hotline never parked (or another tenant's), changes nothing; any
other failure is logged by its type. The index is never cleared, so a later `tasks/cancel` of the
same MCP task still acts. A running leg, the first or a resumed one, is cancelled by Docket as any
path A turn is. A path A wait on mail cancelled the same way withdraws the mail task
(`Hub.withdraw`, MAIL-3).

**STA-14.** `TasksComponent(before_drain=[hub.stop])` (TSK-5) marks every turn this
replica can't finish within the drain `failed`, with a message saying the server stopped, so no
caller polls a task nobody runs. It writes every task first, then tells their backends, within
10 seconds in all, however many turns run. When the time runs out it logs one warning with how many
tasks it didn't write, and the drain goes on. *(proposed)* Each of those writes leaves its task's
queue and queues the next head's turn (STA-18), inside the same 10 seconds; that turn runs on
whichever worker takes it, as any turn queued while a replica stops. Once `stop()` has begun, a cancelled claimed turn (including
one claimed after `stop()` ran), and a path A execution cancelled before its claim, ends `failed`
with `the server stopped; send again`, not `cancelled`. A turn claimed after `stop()` ran and
never cancelled runs to its end as usual: the drain never cancels it. A path B turn cancelled before its claim stays on Docket. Claims
are never refused while stopping. The other replicas read the failure at once
(`tests/test_replicas.py`'s `test_a_stopped_replica_fails_its_turn_and_the_other_reads_it`).
The drain then waits for the running turns, which Docket gathers and never cancels. So the
stopping process stays up until each backend answers, bounded only by the orchestrator's grace
period.

**STA-15.** With `store.engine: redis`, an unreachable Redis fails the boot (STO-10).
Running more than one replica on the memory engine is a misconfiguration; HTTP-1 reports the
store's engine so it shows.

**STA-16.** A task waits in `input_required` at most `hub.input_timeout` (CFG-6).
Before the hub writes an `input_required` result, it arms the Docket timer
`t:<tenant>:input:<task_id>:<turn>` at now plus `hub.input_timeout`, best effort: a failure to arm
is one warning naming its type. When it fires, a task still `input_required` at that `turn` is
written `failed` with `no answer to its input in time; send again` and no pending inputs, and the
backend is told to cancel, best effort; the backend is not sent a rejection. A timer that fires
after the task moved on (answered, cancelled, or at a later turn) changes nothing. The MCP task's
`execution_ttl` is `max(900, hub.input_timeout + 300)` (CFG-5), so a parked MCP task outlives its
input timeout, and `hub.input_timeout` stays under fastmcp-tasks' fixed one-hour input TTL.
