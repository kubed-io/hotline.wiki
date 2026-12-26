# Tenants

The hard boundary a caller names. A tenant is A2A's `tenant`: an opaque routing identifier that
Hotline reads as a slug, and inside which everything else lives (directory, mail, tasks). Which
agents a caller sees and may reach inside a tenant is the selection (MCP-23) and each agent's accept
list (TNT-12). A tenant is not a namespace: a namespace says where an agent's name comes from
(MAIL-1) and bounds nothing. `default` as a tenant and `default` as a namespace are unrelated.

## Use cases

- A `work` tenant and a `personal` tenant on one Hotline. A client picks one per connection with
  `Hotline-Tenant`, and nothing crosses: not the directory, not mail, not tasks.
- A deployment that never names a tenant sees Hotline as it was: one `default` tenant.
- A configured agent serves both tenants, each with its own tasks and contexts, and an A2A client
  reaches it in one by echoing the `tenant` its card declares.
- The `cluster-*` sessions in a tenant select `*/actions-*`, and the `actions-*` sessions accept
  `*/cluster-*`, so the two groups can talk and the others can't reach the `actions-*` sessions.

## The boundary

**TNT-1.** A caller names its tenant per request, and Hotline keeps no state about
which tenant a caller is in. On MCP and HTTP the tenant is `Hotline-Tenant` or `?tenant=` (MCP-1);
on A2A it is the request's `tenant` (TNT-11). Over stdio, which has no headers, it is the
process's `HOTLINE_TENANT`, else `default`.

**TNT-2.** A tenant is a slug (CFG-8's rule), the `SLUG` pattern every name uses. There is no
registry of tenants: naming one is using it, and no configuration lists them.

**TNT-3.** A request that names no tenant is in the `default` tenant, and the cards of
that tenant declare no `tenant` (A2A-5), so a client that never names one sees Hotline as it is
without tenants.

**TNT-4.** Everything a caller can reach is per tenant: the directory of members,
boxes and mail, tasks and contexts, the pair index, and the bus topics (all of them keys under
`t:<tenant>:`, STA-1); so are wake events and `wake.stuck`, whose payload names its tenant
(MAIL-7). *(proposed)* So are inboxes and notifications, whose payload names its tenant
(MAIL-23, MAIL-37); wakes go, and the pair index becomes the list of open mail tasks (STA-1). No operation
reads or writes across tenants. The same name in two tenants is two agents.

**TNT-5.** A configured agent is in every tenant, unless its entry lists `tenants`
(CFG-8). Each tenant has its own tasks and contexts with that agent. An empty `tenants` list
fails the load: an agent in no tenant is a typo.

**TNT-6.** There is one card per agent per tenant that declares it. A card names its
own tenant and no other (A2A-5), and cards are not how a client discovers tenants: the client knows
its tenant out of band.

**TNT-7.** *(to go)* A member joins one tenant, from `--tenant`, `HOTLINE_TENANT` or the
request's tenant (MBR-15, MBR-20). Its key, token and box belong to that tenant.

**TNT-8.** There is no operation that lists tenants, and none that administers them.

**TNT-9.** *(proposed)* A verified identity is allowed some tenants, and the tenant stays a
per-request choice. Until then the tenant is self-asserted, as `Hotline-Agent` is (MCP-2).

**TNT-15.** Work done for a task runs in that task's tenant: a turn on a worker (the
tenant travels with the carry, as the caller does), the task's timers, and the events it publishes.
A worker never takes a tenant from anything but the task: from its record, or on the MCP task path
from the carry that `accept` stamped on it.

## A2A

**TNT-10.** A card's `supportedInterfaces` entry carries `tenant` when the card is
served in a tenant other than `default` (A2A-5). A client echoes that value in the `tenant` field
of every request it sends to that interface, and omits the field when the card has none.

**TNT-11.** On a JSON-RPC request the tenant is `params.tenant`. When the same request
also gives `Hotline-Tenant` or `?tenant=` and the two differ, the request is invalid params
(`-32602`). Fetching a card takes `Hotline-Tenant` or `?tenant=` (A2A-5).

## Accept lists

**TNT-12.** An agent may declare `accepts`, a selection in MCP-23's grammar: a member at join
(MBR-23), a configured agent in its entry (CFG-8). It is matched against the caller's address and
the labels of the member at that address in the tenant. Those labels count only when the caller is
a member bound by its key and token on that request; a self-asserted `Hotline-Agent` address has
none, though its address still matches a name or glob item. An alias in `accepts` is refused, and
its length is capped at 4096 characters. An agent with none accepts every caller in its tenant.
*(proposed)* Only a configured agent declares one, and it is matched against the caller's address
alone (CFG-18): the member and label parts of this row go.
Discovery is the selection's: an agent that refuses a caller is still listed to it, in
`a2a://agents`, the agents mode, `GET /agents`, `a2a://agents/{namespace}/{name}` and the A2A card.

**TNT-13.** A send from a caller outside the recipient's `accepts` is refused as an unknown agent,
the answer an agent outside the caller's own selection gets (MCP-24, MCP-30), so the refusal reveals
nothing. The check follows only the request's own validation and the agent lookup: it precedes the
offline check and every refusal about the message or the task. The unknown-agent text lists only the
agents that accept the caller. On A2A the refusal is the route's `404` (`No such agent.` or
`No default agent.`), given after the body is checked.

**TNT-14.** An answer always passes (MAIL-3, MBR-5; *(proposed)* MAIL-33, by `task_id` or not): the recipient opened the
conversation by sending first. While a caller's name is self-asserted (MCP-2), an accept list keeps
honest agents apart, not hostile ones; with verified identities (TNT-9) it checks them.

## Sources

- `AgentInterface.tenant` and the request messages' `tenant`:
  https://github.com/a2aproject/A2A/blob/main/specification/a2a.proto
- The client echoes the interface's tenant (8.3.2, rule 4):
  https://a2a-protocol.org/latest/specification/#832-client-protocol-selection
- Multi-tenancy guide: https://a2a-protocol.org/latest/topics/multi-tenancy/
- Cards are not for tenant discovery: https://github.com/a2aproject/A2A/issues/1273
