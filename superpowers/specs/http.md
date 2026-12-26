# HTTP

The plain HTTP routes besides `/mcp` and the A2A routes: readiness, the roster, and the OpenAPI
document that describes them.

## Use cases

- A Kubernetes probe reads `/health`; a person reads it to see which store and which agents are up.
- A plugin mod reads the roster without an MCP handshake.

## Routes

**HTTP-1.** `GET /health` answers `200` while serving. It is `kubed-mcp`'s health
route (HLT-1 to HLT-8): each component reports through its `health()`. Its body is
`kubed-mcp`'s (HLT-4):
`{status: "ok", name: "hotline", version, components: {<component>: <its report>}}`. The agents
report `{<address>: {kind, status}}`, where the address is the bare name in `default` and
`namespace/name` otherwise (MAIL-2), the A2A front door `{enabled}`, and the store its
`{engine, prefix}` (`{engine: "memory", prefix: "hotline"}` by default). The `redis` section
never appears. *(proposed)* Backend reachability is reported through `ready()`.

**HTTP-2.** `GET /agents` is the roster as JSON, for callers that don't speak MCP: the agents the
rows of `a2a://agents` list (MCP-7), each as its card (DOM-1 without `metadata`), every status
unless `status` says otherwise. It filters by `namespace`, by `status` (an
unknown `status` is `400`) and by `label=KEY=VALUE` (repeatable, all must match, MBR-18; a repeated
key is `400`). It is the roster of one tenant, named by `Hotline-Tenant` or
`?tenant=` (TNT-1; a tenant that is not a slug is `400`). It takes the selection from
`Hotline-Agents`, else from `agents=` (MCP-1's order), in MCP-23's grammar; a bad one is `400` with
MCP-23's text. `label=KEY=VALUE` stays as shorthand for `label:KEY=VALUE` items that must all
match. It filters by `wake` (`pending`, `claimed` or `stuck`, else `400`; MAIL-18), and each entry carries its box's wake state as `wake`, null when it has none (MAIL-8), as its
`a2a://agents` row does. Only under `wake=` are the open names nobody holds that have a wake also listed (offline, no labels), so a poller finds a box a waker can claim; the plain listing is unchanged.

*(proposed)* The roster lists each inbox as MCP-7 does: by its plain name or full addresses
(MAIL-24) and whether it is live (MAIL-30). The `wake` filter and the `wake` entry go with wakes
(MAIL-8), and the `label=` filter goes with labels (MCP-23).

**HTTP-5.** *(not planned)* `POST /inbox/take` and `POST /inbox/ack`, for a program that reads
its own inbox. Such a runner is a backend instead (BCK-1), and a model reads `a2a://inbox/next`
(MCP-39).

**HTTP-6.** `POST /inbox/refuse {task_id, reason}` refuses a message (MAIL-35). It
needs no name: the caller is whoever may read the inbox, or the admin. It answers `200` with the
task as `a2a://tasks/{task_id}` reads it. A `reason` that is missing, empty or over 1,000
characters is `400`. A `task_id` no key can hold, no task, a task that is not mail, and a caller
who may not refuse it are `404`, and a task that has ended is `409`. Its tenant is the request's
(TNT-1).

Mismatch: the code lets any caller the gateway admits refuse any mail task of the tenant: no caller
is signed in (AUTH-6).

## The OpenAPI document

**HTTP-3.** Every route is declared with `kubed-mcp`'s `@mcp.route(method, path,
body=Model, response=Model, parameters=[…])` (OAS-1 to OAS-15; A2A's JSON-RPC body is its
envelope model), and `kubed-mcp` serves the document. `GET /openapi.yaml` and `GET /openapi.json`
are an OpenAPI 3.1 document for `/health`, `/agents`, the Agent Card routes, the JSON-RPC
endpoints and the `/members/*` routes (*(to go)*; `POST /inbox/refuse`, HTTP-6). The committed copy is written and checked by `kubed-mcp`'s generator, and Redocly's
lint passes under `redocly.yaml`. CI runs that lint.

**HTTP-4.** `kubed-mcp`'s docs generator (DOC-1 to DOC-5) renders `Tools.md` from the live server,
`Configuration.md` from the config schema and `Endpoints.md` from the OpenAPI document.
`scripts/generate_wiki.py` is a thin wrapper over it, so its command and the Wiki workflow stay.
`--check` fails when one is stale. Prose goes in `notes/<Page>.notes.md` after a rule.
`Configuration.md` lists a list's items by type only, and its notes point to the schema for their
fields. `Endpoints.md` lists each operation's parameters, and its notes give `A2A-Version`
and the `/agents` filters. A request body model with a required field carries an example, which the
operation's `curl` line sends.
