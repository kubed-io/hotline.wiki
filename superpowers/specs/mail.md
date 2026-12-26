# Mail

How a message reaches an agent that may not be running: addresses, boxes that keep mail for an
absent member, the wake events that ask something else to start it. *(proposed)* A connection's name
is its inbox (MAIL-23 to MAIL-30), each send is a task that an answer names (MAIL-32 to MAIL-35),
and a notifier tells whoever starts agents until the mail is taken (MAIL-36 to MAIL-41). Outside apps send through A2A
over HTTP, never through Hotline's store or bus (MAIL-11). A2A 1.0 says nothing about agents that
aren't reachable; this area is Hotline's answer, carried so that a stock A2A client still works
(A2A-18, A2A-19).

## Use cases

- n8n sends a comment to `selenium-flow/code-245` before the runner job that will be that agent
  exists. A waker dispatches the job, the turn joins under that name, and its first hook takes the
  comment.
- A chat joins with the `hotline` plugin and goes idle. Mail to it waits, its presence lapses,
  the namespace's webhook tells a waker, which claims the wake. The chat's next prompt joins
  again, reads the mail through its read address, and answers with `send_message`, which
  completes the sender's task (MBR-5; `tests/test_member_e2e.py`, in a named tenant).
- A wake event is lost because nothing was subscribed at that moment. The box shows `stuck`, and a
  poller, or a person, redrives the wake.
- A waker dispatches a job that never starts; the box shows who claimed the wake and with what
  reference, so the poller can see what went wrong before redriving.
- A Hotline over stdio and one over HTTP share a Redis store, and a message sent to either reaches
  the same member.
- *(proposed)* A workspace's `.mcp.json` gives Hotline the name `docs`. Any agent can write to
  `docs`. The person says "check your mail", and the chat reads and answers it by its task.
- *(proposed)* A CI job connects as `web/code-12` and holds a read of `a2a://inbox/next` open
  while it runs. Mail reaches it in milliseconds.
- *(proposed)* Someone writes to `web/code-12` while no job runs. Hotline notifies whoever starts
  jobs, again and again, until a job is up and takes the message, or that system refuses it.
- *(not planned)* A sender with no HTTP client publishes a message on the bus and reads its result
  from another topic. Every sender uses A2A over HTTP (MAIL-11).

## Addresses

Ids are never renumbered, so the file is not in numeric order. Read it by area: addresses (MAIL-1,
MAIL-2), boxes (MAIL-3 to MAIL-6, MAIL-15, MAIL-22), waking (MAIL-7, MAIL-8, MAIL-17, MAIL-18,
MAIL-16, MAIL-21, MAIL-9, MAIL-10), the bus (MAIL-19, MAIL-20; MAIL-11 to MAIL-13 are not planned),
transports (MAIL-14), and *(proposed)* inboxes (MAIL-23 to MAIL-30), answering (MAIL-32 to MAIL-35)
and notifying (MAIL-36 to MAIL-41).

**MAIL-1.** Every agent has an address `<namespace>/<name>`, both slugs (CFG-8's
rule). A configured agent's namespace is its entry's `namespace`, `default` when absent; a member's
is the one it joined or registered with (MBR-15, MBR-20). A session that registers itself takes
`HOTLINE_NAMESPACE` when set, else the repository's name (the last path segment of the git
remote's repository, else of the working directory), made a slug (`default` when none is left).
The remote is `origin`, else the first. A name is unique within its namespace in its
tenant (TNT-4).

*(proposed)* An inbox's namespace is the one its name gives in `Hotline-Agent` (MCP-37). A name
may have several inboxes in a tenant, told apart by their full addresses (MAIL-24).

Mismatch: the code takes a member's namespace from its join or registration, and a
self-registering session's from its repository; both go with members (MBR-15, MBR-20).

*(proposed)* A namespace says who defines an agent's name: Hotline's own config (`default` unless an
entry says otherwise), the system a backend fronts (the agents of a `kagent` connection are
`kagent/…`), or a member's repository. It is part of the address and the URL and nothing else, not
a boundary: agents of many namespaces share a tenant, and one namespace can appear in many tenants.

*Note:* because a namespace is a slug, a path or URI with more segments (`/agents/a/b/c/a2a`,
`a2a://agents/a/b/c`) names no agent.

**MAIL-2.** Wherever an agent is named (a route, `send_message`, A2A, config, `/health`), a bare
name means `default/<name>`; any other namespace needs `<namespace>/<name>`.

## Boxes

**MAIL-3.** *(to go)* A message to a member is mail. Sending it creates the task in `TASK_STATE_SUBMITTED`,
records the box (the member's `member_key`) on the task, and puts the message in the member's box
(`Inbox.send`, QUE-4), whether or not the member is online. The same holds from every door: MCP, A2A
and HTTP. No turn runs for mail, and an MCP task-mode send waits for the answer only for a bounded
time. An MCP send's result links `a2a://tasks/{task_id}` while the task waits for its answer
(MCP-33). A path A send cancelled while it waits (MCP `tasks/cancel`, MCP-17) cancels
the mail task, shielded, unless the hub is stopping; the message stays in the box. After the wait
the MCP task is done, and the mail task ends with the answer, MAIL-5's expiry or
`cancel_task`. The order is: arm `expire:<task_id>` (MAIL-16), record the task, then `Inbox.send`
with `members.message_ttl`. A crash at any point ends by `members.answer_timeout`. The task moves to
`TASK_STATE_WORKING` when the member takes the message, and on to `COMPLETED` when the member
answers by sending (MBR-5, MAIL-33); a proven member asker gets the answer in its box as MAIL-22's
notice. A sender Hotline can't identify is the one caller `anonymous` (`a2a` on A2A).

**MAIL-4.** *(to go)* A namespace's `mailbox` setting (CFG-13) decides which names have a box:
`registered` (the default) gives one to a member that has joined or registered, and keeps its record
(address and labels) for `members.record_ttl` from the record's last write, so mail to a turn that
just finished still waits and wakes; `open` gives one to every well-formed name in the namespace,
so mail can wait for an agent that doesn't exist yet. Mail to a name without a box fails as an
unknown agent. Boxes are per tenant: a name has a box in a tenant, never across
tenants (TNT-4).

**MAIL-5.** *(to go)* A mail task and its message have two lifetimes. A task not answered within
`members.answer_timeout` (an hour by default), taken or not, fails with `no answer from <agent>`;
the timer never touches the message. The box lives `members.message_ttl` (`members.record_ttl`, 7 days by default, unless it is set) after
its latest message, a Redis TTL set through `Inbox.send(ttl=)`, so an IDE closed for hours still
finds its mail. A message has an age of its own, as long as the box's, set through
`Inbox.send(max_age=)`: past it the message is never taken, retaken or peeked, however busy its box.
The two lifetimes are independent. A take delivers every message in the box, whatever its
task's state, and does not stop the timer: taking is not answering. A message the member has taken
is the member's until it acknowledges it (MBR-4). `hub.task_ttl` must exceed
`members.answer_timeout`, else the load fails naming both, so a task record outlives its timer; an
expiry that finds no task record does nothing.

**MAIL-6.** *(to go)* A box, a member's record and its presence are keyed by the member's
`member_key` (MBR-21), never by its address: mail sent before the member joins, after its session is
bound (MBR-16) and after a rename is in the same box. An address resolves to the key; an `open` name
that nobody holds gets a key when its first mail is sent, never when a card is read, and a later
join adopts that key. A member's key, record, presence and box belong to its tenant
(TNT-7). A join that adopts a key and then fails keeps the box and the key, so mail
already in it is not stranded. An offline member's box still takes mail.

**MAIL-15.** Configured agents have no box: a send to one goes to its backend. A name a configured
agent holds, enabled or not, never has an inbox, and no notifier covers it (MAIL-41). A connection
may still send under it (MCP-37).

Mismatch: the code refuses a join or registration under a configured agent's name, or under `join`
or `leave` (`409`, `that name belongs to a Hotline tool`), skips them in a name derived from a
title, and keeps them out of `open` mailbox names. All of that goes with members and `join`.

**MAIL-22.** *(to go)* A member's own task reaches its inbox. A task whose sender is a member proven on the
send (MBR-26, MCP-34, or the member routes' token, MBR-5) is told each state its sender must see
once, inline or by mail: `completed`, `input_required`, `failed`, `rejected`, and `cancelled` unless the sender
cancelled it itself (its `cancel_task` or a hang-up, MAIL-3). A
send that returns such a state has told it, and it is not mailed. Any later one is put in the
sender's box as mail, as MAIL-3 to MAIL-5 keep mail (`members.message_ttl`, acknowledged as any
message) and waking its box as MAIL-7 does, with `from` the agent that answered (`display`), the
`task_id`, the `context_id`, the `state` and `text`: the agent's reply when `completed`; its message
and how to answer, as the send's `status_message` says it, with `pending_inputs` (DOM-7) when
`input_required`; the reason otherwise. The mail is built from the stored task, redacted as the task
is (BCK-15). The same holds for a task to a member (its answer, MBR-5, or MAIL-5's expiry) and to a
configured agent, and on paths A and B (MCP-13).

The task keeps what it told (DOM-8's `told`: its state at its turn), so each input a task waits on
is a notice of its own. While the sender's call waits on the task, `told` is empty and nothing is
mailed: the call returns the state, and once it has returned, with the task or by a hang-up while it
waited, the state the task holds then is mailed unless the call returned that very state. After
that, a write that settles the task in a state not yet told mails it, and only the write that wins
the compare-and-set posts. An answer to the task's inputs (MCP-35), by whoever its sender's address
names, waits on it again. A path A call whose replica dies is run again from its MCP task's carry,
and that run returns the task. A path B call whose replica dies while it waits leaves `told` empty,
and nothing more of that task is mailed: a deadline on the record would mail only a state written
after it, so closing this needs a timer for every send.

The box is the sender's `member_key` (MAIL-6), the one that proved the send (a path A worker reads
it from the carry, MCP-16), kept on the task (DOM-8's `notice`): the notice follows the member
through a rename (MBR-1), and a member that takes its old name gets none of it. The box is woken
under the member's address when the notice lands, never the one it sent from. A sender whose record
is gone (`members.record_ttl` ran out) is sent no notice and no wake. A sender that is not a proven
member (a `Hotline-Agent` header, anonymous, an A2A caller) gets no mail, and a call on another's
task (a member's answer returns the task it completed, MBR-5) tells that task's sender nothing.

A notice reads as a message does (MBR-7, MCP-32), with `state` and, for an input, `pending_inputs`
added; a message to the member has neither.

## Waking

**MAIL-7.** *(to go)* An agent has live presence from its join or registration until its TTL
lapses or it leaves; the join itself starts the TTL. When mail lands in a box whose agent has no
live presence and no wake state (MAIL-8), Hotline at once publishes a wake event on the bus topic
`wake` (internal, MAIL-19) and, when the namespace configures one,
POSTs it to `wake.webhook`. The same happens when a
member's presence ends, by `leave` or by its TTL lapsing, while mail waits in its box. Before it
looks, the end acknowledges what the member's `a2a://inbox/_next` reads gave and it never read past
(MCP-32), so a message already read wakes nobody. A lapse is noticed by a one-shot timer
`lapse:<member_key>` that each join and heartbeat schedules again for 1 second after the new expiry
(MAIL-16). The event:

```json
{"tenant": "default", "member_key": "mbr_…", "agent": "selenium-flow/code-245",
 "namespace": "selenium-flow", "name": "code-245",
 "labels": {"role": "code", "number": "245"}, "task_id": "tsk_…", "message_id": "…",
 "waiting": 1, "attempt": 1}
```

`labels` are the last known (MBR-18), empty for a name that never joined. `member_key` is what a
waker claims and redrives with (MAIL-17, MAIL-18); it is an identifier, and the member's token
never leaves the member. A wake sent because a presence ended has a null `task_id` and
`message_id`: no mail caused it, the box held some; a redrive repeats the latest mail's. MAIL-18
says what later mail does. A wake event belongs to the tenant of the box, named in `tenant`, and
is published on that tenant's topic (TNT-4).

**MAIL-8.** *(to go)* A wake is sent once. The box then records its wake state, shown in
`GET /agents` as `wake` and in the box's `a2a://agents` row (MCP-7) as `io.kubed.hotline/wake` and
in its description (the card's `params.wake` is A2A-19's, and still proposed):

| State | Means |
|---|---|
| `pending` | a wake went out at `since` (attempt `n`), and nothing has answered |
| `claimed` | a waker answered (MAIL-17): `by`, `ref` and `note` say who and what it did |
| `stuck` | `wake.stuck_after` passed in `pending` or `claimed` without the agent joining |

The state also holds `member_key`, `waiting` and, once answered, `by`, `ref` and `note`. Its
`waiting` is the most mail the box has held during this wake: an ack does not lower it, and it is
not the card's top-level `waiting`, which is the mail in the box now. The state
clears when the agent becomes present, or when the box empties, a presence's end acknowledging
`_next`'s message included (MCP-32). Hotline never repeats a
wake on its own. `wake.stuck_after` defaults to 15 minutes: a runner job is queued, scheduled and
joined within a few minutes, so three times that is a real stall.

**MAIL-17.** *(to go)* A waker claims a wake with `POST /members/{member_key}/wake/claim {by,
ref?, note?}` (`ref` is, for example, the run it dispatched), or a `failed: true` claim with a
`note` when it couldn't. A claim moves `pending` to `claimed` and keeps `since`; a failed claim
moves the box to `stuck` at once, and a failed claim needs a `note`. A second claim replaces the
first's `by`, `ref` and `note`. A claim on a `stuck` box is `409` (redrive it instead), as is one
whose optional `attempt` is not the wake's current one, so a late claim for an earlier wake is
refused; a box with no wake is `404`. Claims and redrives (MAIL-18) are open to any caller the
deployment's gateway admits, as caller identity is (MCP-2); they take no member token.

**MAIL-18.** *(to go)* A wake is redriven, as a new wake with `attempt` `n + 1` and the state
back to `pending`, by `POST /members/{member_key}/wake`, or by new mail landing in a `stuck` box
while the box has had fewer than `wake.max_attempts` wakes (default `5`); a redrive by the route is
allowed past the cap, from any state. It is `409` when the agent is present or the box is
empty, and `404` for a box with no wake and no member. Mail landing in a `pending` or `claimed` box sends nothing: it raises
`waiting` in the box's state. Finding stuck boxes is `GET /agents?wake=stuck`; whatever redrives
them, a poller or a person, runs outside Hotline.

**MAIL-16.** The timer `expire:<task_id>` fires at a mail's `answer_timeout` (MAIL-5). It is
`pydocket`'s keyed scheduling: `docket.add(fn, when=<aware datetime>, key=…)` (a second add with the
same key is a no-op while it is scheduled or running), and `docket.cancel(key)` when the mail was
answered, refused (MAIL-35) or cancelled. One replica runs it, and it survives a restart. Nothing in Hotline runs on
a schedule of its own. It needs at least one serving Hotline on the store: a deployment with none
expires nothing. A cancel is best effort: an `expire:` left armed is harmless, as it never removes
a taken message (MAIL-5). Its key carries its tenant, as every key does (STA-1).

**MAIL-21.** *(to go)* Three more one-shot timers, each scheduled when its cause happens:
`lapse:<member_key>` at a presence's expiry (MAIL-7), replaced by every join and heartbeat with
`docket.replace(fn, when, key)` and cancelled when the member leaves; and
`stuck:<member_key>:<attempt>` at a wake's `since + wake.stuck_after`, set with `docket.replace`
(attempts restart at 1 after a presence, and an earlier absence's timer must not end the new one;
a timer that fires before its wake is that old is armed again for then),
which marks the box `stuck` if it is still `pending` or `claimed` on that attempt and publishes
`wake.stuck` once (every move into `stuck`, a failed claim included, publishes it once); and
`hook:<member_key>:<attempt>` (MAIL-10), added with each wake when the namespace has a webhook.
The `stuck:` timer is armed before the wake record is written, so a crash between the two is
still ended by it. A deployment with no serving Hotline sends no wake events. A presence held
through `hotline member` on the store sets no `lapse:` timer, and its end sends no wake: the next
mail to the box, or a redrive, does. Its leave still acknowledges what `_next` gave (MCP-32); its
lapse is noticed by nothing. Each timer's key carries its tenant, as every key does (STA-1).

**MAIL-9.** Hotline never starts an agent. A wake event is a request to whatever
listens: a workflow that dispatches a job, a scaler, another platform. *(proposed)* So is a
notification (MAIL-36): who starts jobs decides what to do with it.

**MAIL-10.** *(to go)* A wake webhook is called, as a one-shot Docket timer `hook:<member_key>:<attempt>`,
with the namespace's `auth` and `timeout` (10 seconds by default). A `2xx` answer with a JSON body
`{by, ref?, note?}` is a claim (MAIL-17); any other failure is logged with the status or the error's
type, and the box stays `pending`. A `2xx` whose body is not a claim leaves the box `pending`,
unlogged: the waker may claim through the route. Nothing logged holds the URL or a token.

**Later.** A wake sent because a presence ended has no `task_id` or `message_id` (MAIL-7):
`Inbox.peek`, in kubed-mcp's unreleased queue, can read the box's latest mail to fill them. A
failed webhook is a log line today; a metric for it waits for kubed-mcp's telemetry.

## Inboxes

**MAIL-23.** *(proposed)* An inbox belongs to a tenant and a caller (AUTH-3). The first request
that carries a name makes that caller's inbox of it: a read, a send, any request. A name a
configured agent holds is the exception (MAIL-15). Two such
requests at once make one inbox. A name with no inbox that no notifier covers (MAIL-26) and no
configured agent holds is an unknown agent (MCP-9). Mail to an inbox is a task in
`TASK_STATE_SUBMITTED`, with the message waiting in the inbox, from every door: MCP, A2A and HTTP.
No turn runs for it.

**MAIL-24.** *(proposed)* When a name has more than one inbox in a tenant, each has a full address,
`<name>@<user>.<client>`: the name as the directory shows it (MAIL-2), the subject's
user name (AUTH-1), and its client (AUTH-4). Beside OIDC the admin's user part is `admin`. With no
auth, or with the server token alone, there is one subject and no user part: `docs@claude`. A full address always names its
own inbox, wherever an agent is named. The agents index (MCP-7) and `GET /agents` (HTTP-2) show the
plain name while the name has one inbox, and every full address once it has more.

**MAIL-25.** *(proposed)* A plain name names the only inbox of that name in the tenant. With
several, it names the sender's own subject's, when that subject has exactly one. Otherwise a send
to it is refused as an unknown agent, and the refusal lists the full addresses (MAIL-24). An agent's
card (A2A-5) and its A2A route follow the same rule.

**MAIL-26.** *(proposed)* A name that a notifier covers (MAIL-41) has one inbox, which takes mail
before anybody has used the name, and it is one caller whatever its client: a job's program and its
model share it. It belongs to the notifier's `listener` (CFG-19). A request under that name from
any other subject, the admin included, is refused, a send included. Without OIDC every caller is the listener.

**MAIL-27.** *(proposed)* A mail task that nobody answers within `mail.answer_timeout` (CFG-20,
an hour by default), taken or not, fails with `no answer from <agent>` (MAIL-16). Its message is
over then, and no read gives it again. An inbox that nobody reads and nobody writes to for
`mail.inbox_ttl` (a week by default) is forgotten with what it holds. `hub.task_ttl` must exceed
`mail.answer_timeout`, else the load fails naming both.

**MAIL-28.** *(proposed)* A message is *waiting*, *taken* or over. Several connections of one
caller may read its inbox, and each message is taken by exactly one of them. A read of
`a2a://inbox/next` (MCP-39) takes the message it gives. No read acknowledges or ends a message that another read took. Two reads at
once never get one message. Taking moves its task from `submitted` to `working`.

**MAIL-29.** *(proposed)* A message that was taken and not answered stays a row of `a2a://inbox`,
and readable at `a2a://inbox/{message_id}`, until its task ends (MCP-39). So a message whose reader
was lost is still in sight. `next` never gives it again.

**MAIL-30.** *(proposed)* A name is live while a read of `a2a://inbox/next` waits on its inbox, or
a listen stream is open on it (MCP-43), and for 90 seconds after any request on its inbox: a read of
`a2a://inbox` or of an address under it. A send under the name is no such request. The agents
index (MCP-7), `GET /agents` (HTTP-2) and the card show whether each inbox is live.

**MAIL-31.** *(not planned)* Labels on an inbox, sent in a `Hotline-Labels` header. They were for
a job that listens on its own inbox, and such a runner is a backend instead (BCK-1).

## Answering

**MAIL-32.** Each send is a task of its own. Nothing is superseded, and a
conversation can hold several open mail tasks, so a second message may follow before the first is
answered: a mail task never makes its conversation busy, and two sends racing on one conversation
are both accepted. *(proposed)* With a configured agent, too, a second message in a conversation
opens a task of its own: it is sent once the tasks before it have ended, in the order they came,
unless the agent's backend entry says to send it at once (MCP-9).

**MAIL-33.** An answer names its task: `send_message(to, task_id, message)` with the
`task_id` the message carried in the inbox. It completes that task `COMPLETED` with the message, and
opens no task of its own. A send with no `task_id` to an agent that holds exactly one open mail task
to the sender answers that one, found by the list of open mail tasks from `to` to the sender
(STA-1). With none or several it is a new message, with one exception: when the agent lookup refuses
`to` (it has no box or inbox and is no configured agent, as an A2A or anonymous asker has none, or
it is out of the caller's reach), so a new message to it could only be an unknown agent, a send with
several open tasks from it is refused naming those task ids, to pass one as `task_id` (MCP-9's
text). The ids are the caller's own mail, so the refusal tells it nothing it could not read. An
answer, with or without `task_id`, always passes the recipient's accept list (TNT-14) and the
session's selection (MCP-24), which narrow whom a caller can send a new message, never whom it
answers. Two answers at once complete the task once: the second is refused as an answer
to an ended task is (MCP-9), and the same answer delivered again returns the task it completed.

**MAIL-34.** *(proposed)* When nobody waits for a mail task any more, its outcome goes to the
sender's inbox as mail: the answer, the refusal (MAIL-35) or the timeout (MAIL-27), with the
`task_id`, the `context_id` and the state. A sender with no inbox (an A2A caller with no name)
reads the task instead (A2A-12).

**MAIL-35.** Whoever may read an inbox, and the admin (AUTH-6), can refuse a message
in it with a reason: `POST /inbox/refuse` with the `task_id` and the `reason` (HTTP-6), which needs
no name. Only a mail task still `submitted` or `working` can be refused; one that has ended already
is refused (`409`). The message leaves its inbox first, taken or not, so no read gives it after the
refusal. Then its task ends `TASK_STATE_REJECTED` (DOM-4) with that reason as its status message,
which its sender gets as it gets an answer, and its `expire:` timer is cancelled (MAIL-16).
*(proposed)* The task leaves its notification series (MAIL-36) as any message that stops waiting
does.

Mismatch: the code lets any caller the gateway admits refuse any mail task of the tenant: no caller
is signed in (AUTH-6).

## Notifying

**MAIL-36.** *(proposed)* While mail waits in an inbox whose name is not live (MAIL-30), and a
notifier covers the name (MAIL-41), Hotline sends a notification. A series is the inbox's: its
first notification goes out when a message waits while the name is not live, or when the name
stops being live while a message waits, and one series covers all the mail that waits, with its
count. It repeats 30 seconds after the first, then after 60, 120 and 240 seconds,
then every 300 seconds, until nothing waits: every message taken, refused or timed out. While the
name is live no repeat goes out; when it stops being live with mail still waiting, the same series
goes on at once with its next repeat. A series has one notification id, so a receiver can tell a
repeat. Once nothing waits it ends, and the next message that waits starts a series with a new id.
A message that arrives during a series starts none of its own. A notification names the oldest
waiting message's task and sender (MAIL-37).

**MAIL-37.** *(proposed)* A notification is JSON. It never carries the message's text:

```json
{"tenant": "default", "address": "web/code-12", "waiting": 1, "task_id": "tsk_…",
 "from": {"name": "docs", "subject": "…", "username": "dana"},
 "notification_id": "ntf_…", "repeat": 0}
```

`address` is the inbox's, as `display` writes it (MAIL-2). `waiting` counts the messages that wait.
`task_id` and `from` are the oldest waiting message's: `name` is its sender's address, and
`subject` and `username` its sender's sign-in (AUTH-1), null for a sender with none. `repeat`
counts from 0.

**MAIL-38.** *(proposed)* Hotline decides when to notify; a notifier only sends. `Notifier` is an
interface, as `Backend` is (BCK-1), found through the entry-point group
`notifiers.hotline.kubed.io` (PKG-12) with `kubed-mcp`'s `Group`, and chosen in the config by
`kind` (CFG-19). A notifier runs as Docket work, never in a request. One that fails, or hangs past
its `timeout`, never fails or delays a send: the failure is logged with its type, and the next
repeat tries again. Each notifier entry that covers the name is called once per repeat. Each
repeat is a one-shot Docket timer keyed by its series' id and its number (STA-1). A timer that finds
the name live, nothing waiting, another series' id, or its repeat already sent sends nothing and
arms nothing, so a late timer never sends.

**MAIL-39.** *(proposed)* `kind: webhook` POSTs the notification to the entry's `url`, with its
`auth` and `timeout` (10 seconds by default). Any `2xx` answer delivers it, and its body is not
read. Nothing logged holds the URL or a token.

**MAIL-40.** *(not planned)* A `redis` notifier. A webhook reaches whatever starts jobs, and a
runner that must get the message itself is a backend (BCK-1). Another notifier is a package of its
own (PKG-12).

**MAIL-41.** *(proposed)* A notifier entry's `addresses` is a selection in MCP-23's grammar, with
no alias and no `label:` item (CFG-19). Every name it covers has its inbox (MAIL-26) before its
first use. A name a configured agent holds is never covered (MAIL-15): an exact item that names one
fails the load, and a glob passes over it.

## The bus

**MAIL-11.** *(not planned)* Dr K ruled on 2026-12-09 that nothing outside Hotline writes into its
store or bus, "like adding to a DB and bypassing the API". Outside apps send through A2A over HTTP
(A2A-9) and watch with SSE (A2A-10, A2A-11), where Hotline handles the edge cases. What follows is
the design that was dropped. Hotline takes mail from the bus topic `send`:
`{to, from, message_id, text, context_id?, task_id?, metadata?}`. Every serving replica
subscribes. The task's id is `tsk_` and the first 32 hex digits of SHA-256 of `<from>`, a newline
and `<message_id>`, so the sender can compute it and read the task with `GetTask` or
`a2a://tasks/{task_id}`; the replica that creates it does so with `Store.update(create=True)`
keeping any value already there, so exactly one does. A `task_id` in the message continues that
existing task, as A2A-9 does.
`from` is the caller, self-asserted: whoever can publish on the store's Redis is trusted, so
`members.bus_ingress: false` turns this door off. A `task_id` naming a terminal task, or a
`context_id` Hotline never made (A2A contexts are server-made), gets the task created `failed` with
the reason. A `to` with no box, or a disabled agent, still gets the task, created `failed` with the
reason, so reading the task explains; a message that doesn't validate is logged and dropped.

**MAIL-12.** *(not planned)* Outside apps watch a task with A2A SSE (A2A-10, A2A-11), not a
topic. Every state change of a task is published on `task.<caller>` as
`{task_id, agent, state, message?}`, `message` being the agent's latest message when there is one.

**MAIL-19.** A topic `T` of a tenant is the Redis channel `<store prefix>:bus:t:<tenant>:T`
(`kubed-mcp`'s `Bus`), and the store's prefix defaults to the server's name, so with defaults the
wake channels are `hotline:bus:t:<tenant>:wake` and `hotline:bus:t:<tenant>:wake.stuck`. That is
the form of Hotline's own channels. The wake topics are internal: an external waker uses the
namespace webhook (MAIL-10) and finds stuck boxes with `GET /agents?wake=stuck`, and subscribes to
nothing. *(proposed)* The wake topics go with wakes, and no notifier publishes on Hotline's
topics. *(not planned)* The topics `send` and `task.<caller>` (MAIL-11, MAIL-12) would have been
channels of the same form.

**MAIL-20.** A send to a configured agent publishes no wake: such an agent is always
reachable through its backend. *(proposed)* Nor is it ever notified (MAIL-36). *(not planned)* Its task's changes are not published on
`task.<caller>` (MAIL-12); a watcher uses A2A SSE (A2A-10, A2A-11).

**MAIL-13.** *(not planned)* With MAIL-11 and MAIL-12 not planned, nothing relies on this. Both
topics are best effort: pub/sub keeps nothing, so a message published
while no Hotline listens is lost. The HTTP routes and the A2A methods are the reliable doors.

## Transports

**MAIL-14.** *(proposed)* Mail lives in the store, so Hotlines on any transport that share a
Redis store (`store.engine: redis`) serve the same inboxes and tasks. A Hotline on the memory
engine serves only its own process: over stdio, nothing outside that process can reach its
inboxes.
