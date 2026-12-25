# The Hotline spec

What Hotline does, one area per file. Each requirement is numbered, says one thing, and is true of
the code unless it is tagged *(proposed)*. An agent that reads every file here can build the
server: the requirements and use cases are in the area files.

The spec holds the present only. Why a requirement is the way it is, what was verified to settle
it, and what it replaced are in the dated designs and plans in [plans/](../plans/). The first is
[2026-12-03-hotline-design](2026-12-03-hotline-design), which every requirement here was split from;
[2026-12-04-mail-and-wake-design](2026-12-04-mail-and-wake-design) added Mail, the Responses
binding, the `a2a` backend's wire and the tool modes;
[2026-12-08-tenants-and-mesh-design](2026-12-08-tenants-and-mesh-design) added Tenants and the
selection grammar,
[2026-12-08-resources-first-design](2026-12-08-resources-first-design) made `send_message` the one
tool and the rest `a2a://` resources, and the repo's
`docs/superpowers/plans/2026-12-24-one-inbox-per-name-design.md` makes a connection's name its
inbox, in place of members. The ruling that there is no reply, only
messages (MAIL-3, MAIL-5, MBR-5), is the repo's
`docs/superpowers/plans/2026-12-08-messages-not-replies.md`.

## What Hotline is

Hotline (`kubed-hotline`, package `kubed.hotline`, CLI `hotline`, image `kubed/hotline`) is an
agent switchboard built on `kubed-mcp`. It serves MCP and A2A 1.0 to callers, and delivers to
configured agents, through backends (`openai_responses`; `a2a` is *(proposed)*), and to members,
live harness sessions that join the pool and take their mail, under one address scheme. Mail waits
while a member is away. *(proposed)* A connection's name is its inbox: nobody joins, mail waits as
a task until someone takes it, and Hotline notifies until somebody does (MAIL-23, MAIL-36). A request names a tenant; inside it a selection and accept
lists decide who sees and reaches whom.
Every agent is normalized into one A2A-shaped model of agents, tasks, contexts, messages and
artifacts.

## Areas

| Area | IDs | Covers |
|---|---|---|
| [Package](package.md) | PKG | The distribution, namespace, Python range, the dependency on `kubed-mcp`, extras, the image |
| [Config](config.md) | CFG | The config file and its sections (`hub`, `a2a`, `members`, `backends`, `agents`; *(proposed)* `auth`, `oidc`, `mail`, `notifiers`), placeholders, env and flags, the schema, the CLI |
| [Auth](auth.md) | AUTH | *(proposed)* Signing in at every door with the server token or a JWT, and the caller as a name, a subject and a client |
| [Domain](domain.md) | DOM | Agent cards and addresses, task states and their wire names, parts, messages, artifacts, pending inputs, task and context records |
| [State](state.md) | STA | Records in the `kubed-mcp` store, indexes, waiting on the bus, turns as Docket work, cancel, redelivery, shutdown |
| [Backends](backends.md) | BCK | The `Backend` interface and its entry-point group, resolving an agent onto its backend, the `openai_responses` backend (continuity, approvals, errors, cancellation) and the `a2a` backend (its wire, kagent's approvals) |
| [MCP surface](mcp-surface.md) | MCP | Request headers (including `Hotline-Tenant`), the tool modes, the agent selection and its mesh grammar, schemas and validation, the two execution paths, MCP tasks, resources, instructions, errors |
| [A2A](a2a.md) | A2A | Protocol version, Agent Cards, namespaced JSON-RPC endpoints and methods, blocking, streaming, push notifications, the Mail extension, the Responses binding, error codes |
| [HTTP](http.md) | HTTP | `/health`, `GET /agents`, the OpenAPI document, the Endpoints page |
| [Members](members.md) | MBR | *(to go)* Agents that join Hotline's pool themselves: registration, joining before the harness, labels, accept lists, tokens, hook endpoints, and the Claude Code, Antigravity and Codex integrations |
| [Mail](mail.md) | MAIL | Addresses with namespaces, boxes that keep mail for absent agents, wake events; *(proposed)* inboxes by name, answering a task, notifiers; outside apps send through A2A, not the bus |
| [Tenants](tenants.md) | TNT | The tenant a caller names per request as the boundary: per-tenant directory, mail, tasks and cards that declare it (built); accept lists (built) |
| [Responses binding](responses-binding.md) | RSB | Hotline's custom A2A binding over the OpenAI Responses API: routes, request and response shapes, states, approvals, streaming, listing, errors |

An area file avoids the names of the wiki's top-level pages (`Home`, `Architecture`, `Tools`,
`Specification`). A GitHub wiki addresses a page by its basename, ignoring case and folder.

## Ids and rules

- An id is the area's prefix and a number: `CFG-3`. Numbers count up within an area and are never
  reused; a removed requirement leaves a gap.
- **A behaviour change updates its spec file in the same pull request.**
- **Proposed work is written here as *(proposed)*** and loses the mark when it ships.
- **Work that removes a built requirement marks it *(to go)*.** The row stays true of the code, and
  goes when that work ships. A proposed requirement that planned work overtakes is *(not planned)*.
- **Where the code differs from a requirement,** a note under it says so, starting
  "Mismatch: the code …". **A question the design leaves open** is a note starting "Unsettled: …".
- **Statements only.** No dates, issue numbers or "used to". Requirements from `kubed-mcp`'s own
  spec are cited by their ids there (`STO-6`, `BUS-4`, `TSK-9`, `QUE-10`).
- **Public repo:** no hostnames or personal names. The maintainer is Dr K; examples use
  `example.com`.
