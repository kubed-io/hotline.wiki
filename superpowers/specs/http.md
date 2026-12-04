# HTTP

The plain HTTP routes besides `/mcp` and the A2A routes: readiness, the roster, and the OpenAPI
document that describes them.

## Use cases

- A Kubernetes probe reads `/health`; a person reads it to see which store and which agents are up.
- A plugin mod reads the roster without an MCP handshake.

## Routes

**HTTP-1.** `GET /health` answers `200` while serving. *(proposed)* It is `kubed-mcp`'s health
route (HLT-1 to HLT-8): each component reports through its `health()`, and backend reachability
through `ready()`. Its body is `kubed-mcp`'s (HLT-4):
`{status: "ok", name: "hotline", version, components: {<component>: <its report>}}`. The agents
report `{<address>: {kind, status}}`, where the address is the bare name in `default` and
`namespace/name` otherwise (MAIL-2), the A2A front door `{enabled}`, and the store its
`{engine, prefix}` (`{engine: "memory", prefix: "hotline"}` by default). The `redis` section
never appears.

**HTTP-2.** *(proposed)* `GET /agents` is the roster as JSON: the cards of `list_agents` with
`status: all`, for callers that don't speak MCP. It filters by `namespace`, by `label=KEY=VALUE`
(repeatable, all must match, MBR-18), by `status` and by `wake` (MAIL-18), and each entry carries
its box's wake state (MAIL-8).

## The OpenAPI document

**HTTP-3.** *(proposed)* Every route is declared with `kubed-mcp`'s `@mcp.route(method, path,
body=Model, response=Model, parameters=[…])` (OAS-1 to OAS-15; A2A's JSON-RPC body is a raw JSON
Schema), and `kubed-mcp` serves the document. `GET /openapi.yaml` and `GET /openapi.json` are an
OpenAPI 3.1 document for `/health`, `/agents`, the Agent Card routes and (with members) the
`/members/*` and `/hooks/*` routes. The committed copy is written and checked by `kubed-mcp`'s
generator; CI lints it with Redocly.

**HTTP-4.** *(proposed)* `kubed-mcp`'s docs generator (DOC-1 to DOC-5) renders `Tools.md` from the
live server, `Configuration.md` from the config schema and `Endpoints.md` from the OpenAPI
document, and `--check` fails when one is stale.
