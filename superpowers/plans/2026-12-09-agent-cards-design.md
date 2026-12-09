# Agent cards and tenants design (2026-12-09)

> **History.** Proposed 2026-12-09, from Dr K's asks of that day: make a configured agent's entry
> feel like filling out an A2A Agent Card, and derive the tenants from the cards. Research read
> A2A 1.0 at the source on 2026-12-08 and 2026-12-09. **Nothing is built and no requirement has
> changed.** Once accepted, its requirements will live in [Config](config) (CFG-8's agent entry,
> CFG-9), [A2A](a2a) (A2A-5's card), [Domain](domain) (DOM-1 to DOM-3, if the domain card follows)
> and [Tenants](tenants) (TNT-2, TNT-5 and the error for an unknown tenant). It builds on
> [2026-12-08-tenants-and-mesh-design](2026-12-08-tenants-and-mesh-design) §2, which first read
> A2A's tenant.

Protocol read: **A2A 1.0** (release v1.0.1, 2026-05-28; the site's "latest" is 1.0). The source of
truth is `specification/a2a.proto` on `main` (last change 2026-07-21, a comment), and the JSON
Schema is generated from it. `v1.1.0-rc` (tag 2026-10-29, unreleased) changes no card or tenant
field. It adds `capabilities.userArtifacts` and a task `generation` (§4).

## 1. Sources

- Spec 1.0: https://a2a-protocol.org/v1.0.0/specification/ (moving:
  https://a2a-protocol.org/latest/specification/)
- AgentCard, with 4.4.2 to 4.4.7 after it:
  https://a2a-protocol.org/latest/specification/#441-agentcard
- Security objects: https://a2a-protocol.org/latest/specification/#45-security-objects
- Sample card: https://a2a-protocol.org/latest/specification/#85-sample-agent-card
- Client protocol selection, the tenant echo rule:
  https://a2a-protocol.org/latest/specification/#832-client-protocol-selection
- JSON field naming (camelCase):
  https://a2a-protocol.org/latest/specification/#55-json-field-naming-convention
- Proto (normative): https://github.com/a2aproject/A2A/blob/main/specification/a2a.proto
- JSON Schema (generated, non-normative, `$defs.AgentCard`):
  https://a2a-protocol.org/latest/spec/a2a.json
- Multi-tenancy guide: https://a2a-protocol.org/latest/topics/multi-tenancy/ (added by
  https://github.com/a2aproject/A2A/pull/1848)
- Tenant discussion: https://github.com/a2aproject/A2A/issues/1273
- Update delivery (polling, streaming, push):
  https://a2a-protocol.org/latest/specification/#35-task-update-delivery-mechanisms
- SubscribeToTask: https://a2a-protocol.org/latest/specification/#316-subscribe-to-task
- Streaming and async guide: https://a2a-protocol.org/latest/topics/streaming-and-async/
- Extensions: https://a2a-protocol.org/latest/specification/#46-extensions and
  https://a2a-protocol.org/latest/topics/extensions/
- Discovery: https://a2a-protocol.org/latest/topics/agent-discovery/

## 2. The A2A AgentCard, exactly

JSON is camelCase (spec 5.5, MUST). R = required.

| Field | Type | R | Meaning |
|---|---|---|---|
| `name` | string | R | Human-readable name ("Recipe Agent"), not a slug |
| `description` | string | R | What the agent does |
| `supportedInterfaces` | `AgentInterface[]` | R | Ordered; first is preferred |
| `provider` | `AgentProvider` | | Who runs it |
| `version` | string | R | The **agent's** version ("1.0.0") |
| `documentationUrl` | string | | Docs URL |
| `capabilities` | `AgentCapabilities` | R | What the A2A server supports |
| `securitySchemes` | map string → `SecurityScheme` | | Auth schemes, by name |
| `securityRequirements` | `SecurityRequirement[]` | | Which schemes (and scopes) a caller needs |
| `defaultInputModes` | string[] (media types) | R | Accepted input, all skills |
| `defaultOutputModes` | string[] (media types) | R | Produced output, all skills |
| `skills` | `AgentSkill[]` | R | What it is good at |
| `signatures` | `AgentCardSignature[]` | | JWS over the canonical card (8.4) |
| `iconUrl` | string | | Icon URL |

| Object | Fields |
|---|---|
| `AgentInterface` | `url` R; `protocolBinding` R (`JSONRPC`, `GRPC`, `HTTP+JSON`, open string); `protocolVersion` R (`"1.0"`, Major.Minor only); `tenant` (opaque routing id) |
| `AgentProvider` | `url` R, `organization` R |
| `AgentCapabilities` | `streaming`, `pushNotifications`, `extendedAgentCard` (optional bools); `extensions: AgentExtension[]` |
| `AgentExtension` | `uri`, `description`, `required` (bool), `params` (free JSON object) |
| `AgentSkill` | `id` R, `name` R, `description` R, `tags` R (string[]); `examples`, `inputModes`, `outputModes` (string[]), `securityRequirements` |
| `SecurityScheme` | one of `apiKeySecurityScheme`, `httpAuthSecurityScheme`, `oauth2SecurityScheme`, `openIdConnectSecurityScheme`, `mtlsSecurityScheme` |
| `SecurityRequirement` | `schemes`: map scheme name → `{list: [scopes]}` |
| `AgentCardSignature` | `protected` R (b64url JWS header), `signature` R, `header` (object) |

A card has no `metadata` field, so an extension's `params` is the only free-form place. The extended
card (`GetExtendedAgentCard`, 3.1.11) has the same shape. It is served after auth when
`capabilities.extendedAgentCard` is true. The spec's example (8.5), trimmed:

```json
{
  "name": "GeoSpatial Route Planner Agent",
  "description": "Provides advanced route planning, traffic analysis, and custom map generation.",
  "supportedInterfaces": [
    {"url": "https://georoute-agent.example.com/a2a/v1",
     "protocolBinding": "JSONRPC", "protocolVersion": "1.0"},
    {"url": "https://georoute-agent.example.com/a2a/grpc",
     "protocolBinding": "GRPC", "protocolVersion": "1.0"}
  ],
  "provider": {"organization": "Example Geo Services Inc.",
               "url": "https://www.examplegeoservices.com"},
  "iconUrl": "https://georoute-agent.example.com/icon.png",
  "version": "1.2.0",
  "documentationUrl": "https://docs.examplegeoservices.com/georoute-agent/api",
  "capabilities": {"streaming": true, "pushNotifications": true, "extendedAgentCard": true},
  "securitySchemes": {"google": {"openIdConnectSecurityScheme": {
    "openIdConnectUrl": "https://accounts.google.com/.well-known/openid-configuration"}}},
  "securityRequirements": [{"schemes": {"google": {"list": ["openid", "profile", "email"]}}}],
  "defaultInputModes": ["application/json", "text/plain"],
  "defaultOutputModes": ["application/json", "image/png"],
  "skills": [{
    "id": "route-optimizer-traffic",
    "name": "Traffic-Aware Route Optimizer",
    "description": "Calculates the optimal driving route between two or more locations.",
    "tags": ["maps", "routing", "navigation"],
    "examples": ["Plan a route from A to B avoiding tolls."],
    "inputModes": ["application/json", "text/plain"],
    "outputModes": ["application/json", "application/vnd.geo+json"]
  }],
  "signatures": [{"protected": "eyJhbGciOiJFUzI1NiIs…", "signature": "QFdkNLNszlGj3z3u…"}]
}
```

### Hotline's served card against the spec

These notes compare A2A-5, `a2a/wire.py` and `a2a/mapping.py` with the spec.

- It has every required field. `name` is the config's `title`. `supportedInterfaces` is one
  `JSONRPC`/`1.0` entry at `<base>/agents/<ns>/<name>/a2a`, with `tenant` set outside `default`.
- `version` is Hotline's package version, but the spec means the agent's own version.
- The optional fields are all missing: `provider`, `documentationUrl`, `iconUrl`,
  `securitySchemes`, `securityRequirements`, `signatures` and `capabilities.extendedAgentCard`. On
  skills, `examples`, `inputModes`, `outputModes` and `securityRequirements` are missing. The
  config can set none of them today.
- The domain card (DOM-1: `card://`, `GET /agents`, MCP) has a different shape. It is snake_case,
  and it adds `namespace`, the slug `name`, `title`, `kind`, `status`, `labels`, `metadata`,
  `wake`, `capabilities.multi_turn` and `approvals`. None of these is A2A.

## 3. Tenant in A2A

The tenant is on the interface and on every request, not on the card itself.

- `AgentInterface.tenant` in the proto says: "An opaque string used for routing requests to a
  specific agent or tenant when multiple agents are served behind a single A2A endpoint. When set,
  clients MUST include this value in the `tenant` field of all request messages sent to this
  interface. The server is responsible for interpreting the value and routing requests
  accordingly; the protocol does not define its format or semantics."
- Every request message has `tenant`: `SendMessageRequest`, `GetTaskRequest`, `ListTasksRequest`,
  `CancelTaskRequest`, `SubscribeToTaskRequest`, the push-config requests,
  `GetExtendedAgentCardRequest` and `TaskPushNotificationConfig`. Each says it "Must match the
  `tenant` value from the selected `AgentInterface` in the Agent Card when that field is set." On
  JSON-RPC it is `params.tenant`. On HTTP+JSON it may also be the path prefix
  `/{tenant}/message:send`.
- A client picks the tenant by echoing it (8.3.2, rule 4): "Set the `tenant` field in every request
  message to exactly the value declared in the selected `AgentInterface` entry (omit the field if
  `tenant` is not set in that entry)." The client doesn't choose a tenant; it copies the card's.
- The guide says a server "MAY use the `tenant` field to represent any routing key … agent
  identifiers, workspace slugs, organization IDs". In #1273 a maintainer wrote "Agent Cards
  shouldn't be used for tenant discovery", and defined multi-tenancy as "Same agent hosted in
  different tenants".

So Dr K is right that the tenant is in the card, with two corrections:

- It sits in `supportedInterfaces[].tenant`, with one value per interface.
- A2A means one card per tenant. A client takes the first interface it supports, so a card that
  listed a `work` and a `personal` interface would send every client to the first.

Hotline already does this (TNT-10, TNT-11, A2A-5).

## 4. Watching a task

This is what Hotline points outside apps at. A2A has no bus, and no subscription wider than one
task. It has three ways to watch (3.5):

- **Stream.** `SendStreamingMessage`, then `SubscribeToTask` to reattach. The first frame is the
  task, then status and artifact events follow, and the stream closes at a terminal state. When
  several streams follow one task, each MUST get the same events in the same order (3.5.2). This
  needs `capabilities.streaming`.
- **Push.** A webhook per task, given at send time (`configuration.taskPushNotificationConfig`) or
  later (`CreateTaskPushNotificationConfig`). The server POSTs `StreamResponse` payloads with the
  config's `token` and `authentication`. This needs `capabilities.pushNotifications`; Hotline's is
  A2A-17, proposed.
- **Poll.** `GetTask`, and `ListTasks` with `contextId`, `status` and `statusTimestampAfter`. This
  is A2A's only "everything since T" view.

1.1.0-rc adds `generation` on tasks and events, `SubscribeToTask.lastSeenGeneration` to resume
without gaps, and `GetTask.currentGeneration` for long-polling.

To watch everything in a tenant, an outside app uses `ListTasks` with `statusTimestampAfter`, or a
push config on each send. The bus stays internal.

## 5. Config shaped like a card

### Today

This is CFG-8, as in `examples/config.yaml`:

```yaml
agents:
- name: ops
  description: Reads the cluster's state and answers questions about it.
  backend: n8n
  tenants: [work]             # only in the work tenant; unset, an agent is in every tenant
  params:
    agent_id: def456
- name: researcher
  description: Research agent that answers with sources.
  backend: openai
  params:
    key: {env: RESEARCHER_KEY}  # any credential in params goes through {env:}
  model: gpt-5
  body:                       # merged into every request body; Hotline's own keys win
    instructions: Answer with sources.
    tools: []
```

### Proposed

The top level of each entry is an A2A card, with A2A's names, nesting and camelCase. Every Hotline
setting sits under one sibling key, `hotline`. The map key is the address, because A2A's `name` is
a display name and the slug has no card field to live in.

```yaml
agents:
  ops:                          # the address; ns/name outside the default namespace
    name: Ops                   # A2A name, shown to callers; the key when unset
    description: Reads the cluster's state and answers questions about it.
    version: 1.2.0              # the agent's version; Hotline's when unset
    provider:
      organization: Example Org
      url: https://example.com
    documentationUrl: https://docs.example.com/ops
    defaultInputModes:          # a subset of what Hotline carries; both when unset
    - text/plain
    skills:
    - id: cluster-state
      name: Cluster state
      description: Answers questions about what is running and why.
      tags:
      - kubernetes
      examples:
      - Why is a pod restarting?
    hotline:
      backend: n8n
      tenants:
      - work
      accepts: '*/cluster-*'
      params:
        agent_id: def456
  research/researcher:
    name: Researcher
    description: Research agent that answers with sources.
    hotline:
      backend: openai
      params:
        key: {env: RESEARCHER_KEY}
      model: gpt-5
      body:
        instructions: Answer with sources.
        tools: []
```

**Casing.** Recommended: camelCase for the card's keys and snake_case inside `hotline`. A card is
JSON with camelCase names (5.5, MUST), so camelCase brings three gains:

- a card from any A2A agent pastes in unchanged;
- the served card is the entry dumped as it is;
- `wire.py` already speaks camelCase.

The mixed case also marks the boundary: camelCase is A2A, snake_case is Hotline. The cost is a file
that is snake_case everywhere else.

**Why a sibling key, not an extension.** `capabilities.extensions[].params` is served to every
caller, and three settings must never be: `params` holds secrets, `accepts` is never shown
(TNT-12), and the backend URL is internal. Putting them on the served shape would make the strip
step the only thing keeping them secret. With a sibling key, the served card is the entry minus
`hotline`, plus what Hotline computes.

| Today | Proposed | Note |
|---|---|---|
| `name` (slug) | map key | `ns/name`; CFG-9's duplicate check moves to the loader (Q1) |
| `namespace` | map key prefix | |
| `title` | `name` | A2A display name; the meaning of `name` flips |
| `description` | `description` | same |
| `skills[]` `{id,name,description,tags}` | `skills[]` | adds `examples`, `inputModes`, `outputModes` |
| (Hotline's version) | `version` | the agent's own, with Hotline's as fallback |
| none | `provider`, `documentationUrl`, `iconUrl` | passed through |
| none | `defaultInputModes`, `defaultOutputModes` | a subset of `text/plain`, `application/json` |
| `enabled` | `hotline.enabled` | |
| `backend` | `hotline.backend` | |
| `params` | `hotline.params` | secrets stay `{env:}` |
| `tenants` | `hotline.tenants` | alternative below |
| `accepts` | `hotline.accepts` | never served |
| `model`, `body` (the kind's `agent_fields`) | `hotline.model`, `hotline.body` | BCK-27 unchanged |
| computed by Hotline | `supportedInterfaces`, `capabilities`, `securitySchemes`, `securityRequirements`, `signatures` | refused in config: Hotline owns the URL, binding and version, what it offers, its front-door auth and any signing |

**Served card** for `ops`, fetched with `Hotline-Tenant: work`:

```json
{
  "name": "Ops",
  "description": "Reads the cluster's state and answers questions about it.",
  "version": "1.2.0",
  "provider": {"organization": "Example Org", "url": "https://example.com"},
  "documentationUrl": "https://docs.example.com/ops",
  "supportedInterfaces": [{"url": "https://hotline.example.com/agents/default/ops/a2a",
    "protocolBinding": "JSONRPC", "protocolVersion": "1.0", "tenant": "work"}],
  "capabilities": {"streaming": true, "pushNotifications": false},
  "defaultInputModes": ["text/plain"],
  "defaultOutputModes": ["text/plain", "application/json"],
  "skills": [{"id": "cluster-state", "name": "Cluster state",
    "description": "Answers questions about what is running and why.",
    "tags": ["kubernetes"], "examples": ["Why is a pod restarting?"]}]
}
```

**Alternative tenant placement.** The config could say `supportedInterfaces: [{tenant: work}]`
instead of `hotline.tenants`, which looks most like a card. It is not recommended, because the
field would have the card's shape but not its meaning:

- a config interface would have no `url`, binding or version;
- a list would mean "served in each", where a card's list means "a client prefers the first";
- the `default` tenant would be `{}`.

**Lost or awkward:**

- Some required card fields come from Hotline (`supportedInterfaces`, `capabilities`, the modes),
  so the config is a card with holes. The schema should say which fields are Hotline's.
- `HOTLINE_AGENTS` and `--agents` take a JSON object, not an array.
- PyYAML silently keeps the last of two duplicate keys in a map. The loader needs its own duplicate
  check, or a duplicate is lost without an error.
- Every existing config breaks. That is acceptable with one user, and the break is loud: an old
  entry's top-level `backend` is unknown, so it fails the load.
- Card authors may expect to set `capabilities`, and Hotline refuses them.
- Member cards (from `join`: labels, accepts, wake) are not config. The same split fits them: card
  fields, plus Hotline-only public data in the Mail extension (A2A-19).

## 6. Tenants from cards

A config card carries `hotline.tenants` (or `supportedInterfaces[].tenant` in the alternative), so
a unique list can be derived. But an agent with no `tenants` is in every tenant (TNT-5) and names
none. The derived list is therefore `default` plus the tenants that restricted agents name. A
tenant served only by every-tenant agents (`personal`, say) appears nowhere unless some card names
it.

| Option | What a tenant is | A member joins an unnamed tenant | TNT-2 would say |
|---|---|---|---|
| A. Open (today) | Any slug; the derived list is a report (`hotline check`, boot line) | works | unchanged, plus "the cards name some tenants; that list gates nothing" |
| B. Closed, derived | `default` and every tenant a card names | refused | "The tenants are `default` and every tenant a configured agent names (CFG-8); naming any other is refused. Nothing else lists them." |
| C. Closed, declared | B, plus a top-level `tenants:` list for agent-less tenants | refused unless declared | a registry: the opposite of today's TNT-2 |

**Recommended: B.** A2A leaves the tenant to the server ("the server is responsible for
interpreting the value"), so a server that accepts only the tenants it hosts is A2A-correct.
Until TNT-9 lands, the open model has two holes, and B closes both:

- a typo (`wrok`) becomes a silent empty tenant;
- any caller can mint a tenant.

B's costs:

- A member-only tenant (two sessions in `party`, with no configured agent) needs a card that names
  it, and Hotline has no agent-less card.
- A tenant served only by every-tenant agents must also be named by some card.

TNT-8 (no list operation) and TNT-6 stay. The derived set gates requests, and clients still learn
their tenant out of band, as #1273 says. If member-only tenants matter, take A now and B with
TNT-9, when the tenants an identity is allowed become the real gate.

## 7. Open questions for Dr K

1. Should agents be a map keyed by address (`ops`, `research/researcher`), or a list with
   `hotline.address`?
2. Are camelCase card keys with a snake_case `hotline` block OK?
3. Should tenants go in `hotline.tenants` (recommended), or in `supportedInterfaces[].tenant`
   stubs?
4. Which tenant set: A (open), B (closed, derived from cards) or C? Under B, how does a member-only
   tenant like `party` exist?
5. Under B, what error answers an unknown tenant: the unknown-agent `404`, which reveals nothing,
   or a `400`?
6. Should `version` be the agent's own, set in config, with Hotline's as the fallback?
7. Should the domain card (`card://`, `GET /agents`, MCP) become the A2A card plus a Hotline
   extension, dropping the snake_case `title`, `kind` and `status`?
8. Should cards declare Hotline's front-door auth as `securitySchemes`, computed from Hotline's
   auth config?
