# Tenants and the mesh design (2026-12-08)

> **History.** A design talk with Dr K on 2026-12-08, held while #15 (boxes and mail) was being
> finished, and checked against the A2A specification and its multi-tenancy guide the same day.
> It is Epic 6, #57. Its requirements are in the spec as *(proposed)*:
>
> - the new [Tenants](tenants) area (TNT-1 to TNT-15);
> - [MCP surface](mcp-surface): MCP-1's `Hotline-Tenant` row, MCP-2's `namespace/name`, MCP-23's
>   grammar, MCP-29 and MCP-30; [Members](members)' intro says how a subagent names itself;
> - [A2A](a2a): A2A-5, A2A-7 and A2A-8 take the tenant;
> - [Members](members): MBR-15, MBR-19 and MBR-20 join a tenant; MBR-23 is the accept list;
> - [Mail](mail): MAIL-1's namespace meaning; MAIL-3, MAIL-4, MAIL-6, MAIL-7, MAIL-16 and MAIL-19
>   are per tenant;
> - [HTTP](http): HTTP-2's selection; [Config](config): CFG-8's `tenants` and `accepts`;
>   [State](state): STA-1's keys.
>
> **Dropped:** there is no "workspace" concept. A tenant is the boundary and a namespace only says
> where a name comes from; selenium-flow's workspace is quoted in §3 only as a comparison.
>
> **Build order:** Epic 6 comes first, before the wake, bus and hook issues that touch tenants;
> the resources-first design (2026-12-08-resources-first-design) rewrites MCP-29's tool list and
> MCP-30's text once it lands.
>
> **Overtakes:** in [2026-12-04-mail-and-wake-design](2026-12-04-mail-and-wake-design), §3.1's
> namespace stays an address part but is not a scope for anything but names. MCP-24's "scope,
> not security" still holds for the selection: the tenant is the boundary.
>
> **Built:** tenants (#58), the selection grammar (#59), `namespace/name` callers (#60) and accept
> lists (#61). **Proven end to end (#62, 2026-12-09)** on the real worker, through MCP, HTTP and
> A2A, on both engines: two tenants that share names never see each other's directory, mail or
> tasks; an A2A client echoes its card's `tenant` in the body; a glob selection follows a renamed
> member; a `label:` group reaches each other; and an accept list refuses an outsider as it refuses
> a ghost, while an answer passes.

## 1. Intent

Dr K wants two things, without either one keeping state about who the caller is:

1. **A hard boundary the client names:** a `work` tenant and a `personal` tenant. He logs in with
   the same identity either way (one OIDC subject, later) and picks the tenant per connection.
   Nothing crosses it: not the directory, not mail, not tasks.
2. **A mesh inside the boundary:** which agents a caller sees and may reach, set from the MCP
   config and the plugin. It is made of explicit agents, name wildcards and labels, combined with
   AND and OR:
   - Explicit agents are the A2A norm: a client is configured with agents.
   - Name wildcards catch an agent whose name changes. A Claude Code session is renamed after a
     laptop sleeps, but its name keeps the repo's prefix (`cluster-15`), so `cluster-*` still
     matches it.
   - Labels are a group anyone can join: everyone labelled `party` can reach each other.

His rule for the two words: tenant is implemented as A2A intends, and if a Hotline concept such
as a "workspace" rubs against it, the workspace goes.

## 2. What A2A says (researched 2026-12-08)

From the specification (§8.3.2, the `AgentInterface` and request messages), the multi-tenancy
guide (`docs/topics/multi-tenancy.md`, added by a2aproject/A2A#1848), and the issue it closed
(a2aproject/A2A#1273):

- **`tenant` is an opaque routing identifier.** "The server is responsible for interpreting the
  value and routing requests accordingly; the protocol does not define its format or semantics."
  A server may use it for "agent identifiers, workspace slugs, organization IDs, or any other
  opaque discriminator".
- **The card declares it, and the client echoes it.** It sits on an entry of
  `supportedInterfaces`. When it is set, the client "MUST include this value in the `tenant` field
  of all request messages sent to this interface", and omits the field when it is not set. #1848
  made this binding-agnostic: it is a body field (`params.tenant` on JSON-RPC), not only the
  HTTP+JSON path prefix `/{tenant}/message:send`, which remains an alternative route.
- **One card per agent per tenant.** Multi-tenancy is the "same agent hosted in different tenants
  with access to different data or permission rights". A card does not list several tenants, and
  "Agent Cards shouldn't be used for tenant discovery": the client knows its tenant out of band.
- **Discovery is outside the protocol.** A client finds cards at a well-known URI, through a
  curated registry ("the current A2A specification does not prescribe a standard API"), or by
  direct configuration. A registry may disclose different cards to different clients.
- **Who may talk to whom is not A2A's.** It is the server's, through its auth and its registry.
- The a2a-sdk's client (`TenantTransportDecorator`) sets `tenant` on every request it sends, and
  its server exposes `ServerCallContext.tenant`.

So Dr K's boundary is A2A's tenant, unchanged, and the mesh is Hotline acting as the registry.

## 3. Decisions

### 3.1 The tenant is the boundary (Dr K)

- **Named by the client, per request, without state.** On MCP and HTTP, `Hotline-Tenant` or
  `?tenant=`. On A2A, the request's `tenant`, which an A2A client copies from the card. A tenant is
  a slug. There is no registry of tenants: naming one is using it, as a selenium-flow workspace is.
- **Nothing given is the `default` tenant**, and its cards declare no `tenant`, so a client that
  never names one sees Hotline as it is today.
- **Everything a caller can reach is per tenant:** the directory of members, boxes and mail, tasks
  and contexts, the pair index, and the bus topics and wake events (Epic 2's #16 and #17). No
  operation reads or writes across tenants. The same name in two tenants is two agents.
- **Configured agents are in every tenant** unless their entry lists `tenants`. Like A2A's "same
  agent hosted in different tenants", each tenant has its own tasks and contexts with that agent,
  and its own card for it, declaring that tenant. *(my call: the alternative, assigning every
  configured agent, would make the common single-tenant deployment configure tenants at all)*
- **A member joins one tenant**, from `--tenant`, `HOTLINE_TENANT` or the request's tenant. Its
  key, token and box belong to that tenant.
- **Who may use a tenant** is open until auth (#50). Then a verified identity is allowed some
  tenants, and the tenant itself stays a per-request choice.
- **No listing of tenants.** A2A leaves that out, and so does Hotline.

### 3.2 A namespace is where an agent comes from (Dr K)

A namespace says who defines an agent's name:
- Hotline's own config (`default` unless an entry says otherwise);
- the system a backend fronts (the agents of a `kagent` connection are `kagent/…`);
- a member's repository (MAIL-1).

It is part of the address and the URL, and nothing else. Agents of many namespaces share a
tenant, and one namespace can appear in many tenants.

### 3.3 The selection grammar (Dr K: "an AND with CSV in one and OR the list of them")

The selection stays MCP-23's `Hotline-Agents` (`?agents=`), the caller's view. It grows:
- **Globs:** `*` matches any run of slug characters in either part: `cluster/cluster-*`,
  `*/cluster-*`, `*/reviewer`. `namespace/*` is the existing special case. No alias on a glob.
- **Labels:** `label:KEY=VALUE` matches an agent whose label has that value, and `label:KEY` one
  that has the key. The `label:` prefix keeps them apart from `alias=address`.
- **AND and OR:** `,` separates items, and an agent selected by any item is selected (OR).
  Repeating the header or parameter adds items, so it is OR too. `;` joins conditions inside one
  item, and all must hold (AND): `*/cluster-*;label:team=party`. An item with an alias is one
  exact address and nothing else.
- **Why not "repeat means OR, CSV means AND"**, as first proposed: RFC 9110 makes a repeated header
  field equal to one comma-joined field, and proxies such as agentgateway merge them, so a repeat
  can't carry its own meaning. `+` reads as a space in a query string, so AND is `;`, which reads
  the same in a header and a query.
- `GET /agents` takes `agents=` with the same grammar. Its `label=KEY=VALUE` filter stays as a
  shorthand for `label:KEY=VALUE` items that must all match.

### 3.4 Accept lists: who may send to an agent *(my call, on Dr K's "cluster-* can talk with actions-*")*

The selection decides what a caller sees. The other half is what an agent takes:
- An agent may declare `accepts`, in the selection grammar: a member at join (`--accepts`), a
  configured agent in its entry. Without it, the agent accepts every caller in its tenant.
- A send from a caller outside the recipient's `accepts` is refused as an unknown agent, the same
  answer as an agent outside the caller's own selection, so it reveals nothing.
- **An answer always passes** (MAIL-3): the recipient opened the conversation by sending first.
- Until auth, a caller's name is self-asserted (MCP-2), so an accept list keeps honest agents
  apart, not hostile ones. With #50 it checks verified identities.

`cluster-* can talk with actions-*` is then: the `cluster-*` members select `*/actions-*`, and the
`actions-*` members accept `*/cluster-*`. A `party` group is every member labelled `team=party`,
selecting and accepting `label:team=party`.

### 3.5 Self-asserted names take a namespace (Dr K)

`Hotline-Agent` and `?agent=` take `namespace/name` as well as a bare name (`default/name`). A
Claude Code hook sends its session's name in its repo's namespace: `cluster/cluster-15`.
`claude-cluster-15` is a slug too; which one the hook sends is #18's call.

### 3.6 Subagents are the harness's (Dr K)

Claude Code's subagents share their parent's MCP connection and its headers, so Hotline can't tell
them apart, as selenium-flow can't. Hotline doesn't try. A subagent that knows its own name (from
`ListAgents`) can send it as `Hotline-Agent`; otherwise it is its parent.

## 4. Why tenant first, before Epic 2's wakes

#16 (wakes), #17 (the bus) and #18 (hooks) add keys, topics and hook payloads. Built before tenants,
each would be rebuilt to carry one. So #57's first sub-issue lands right after #15, and #16 onwards
wait on it.

## 5. Not in this design

- Policy written in Hotline's config (`cluster-*` to `actions-*` as one rule): accept lists
  express it per agent; a central policy can follow if the per-agent form proves clumsy.
- Listing tenants, and tenant administration.
- Verified identities, which are #50's.

## Decisions since

- **12-09, #61, TNT-13 / MBR-23:** `accepts` is a string in config (CFG-8); a YAML list is
  "Later". `--accepts` may repeat, the values joined with `,`.
- **12-08, #59, MCP-23:** the members are read from the store on every call; there is no roster
  cache yet ("Later").

## Open questions for Dr K

- **#61, labels in accept lists (TNT-12, MBR-23).** Labels count only for a member bound by key
  and token (`Caller.bound`); a self-asserted `Hotline-Agent` gets no labels, though its address
  still matches name and glob items. It overrides the plan's reading, so group-based lists cannot
  be self-granted. Confirm.
- **#60, `Hotline-Agent` is self-asserted (MCP-2).** `Hotline-Agent: ops/bob` with no key reads,
  lists and cancels member bob's tasks and can answer mail sent to bob; only bob's box is
  protected. Deployment.md warns. Real identity is the auth epic (#50).
- **#60, reserved names.** Should `default/anonymous` and `default/a2a` be reserved, so a member
  cannot join as one and share every unnamed caller's tasks and pairs? Today the pair key already
  allows it. Left for #50.
- **#60, `HOTLINE_AGENT` for stdio.** Should stdio get it beside `HOTLINE_TENANT`, so a stdio
  caller can name itself? Today it is always `default/anonymous`.
- **Hygiene: the in-cluster Redis service name in committed plans.** Four plans under
  `docs/superpowers/plans/` (#60's among them) name the homelab Redis service in their test
  commands, in a public repo. Sweep them to a placeholder (`<redis-host>`) in a separate change?
