## Parameters

The tables below list each route's responses but not its parameters. These are the ones that matter.

Every A2A request, `POST /a2a` and `POST /agents/.../a2a`, needs the `A2A-Version` header set to
`1.0` (or `1.0.x`), or the query parameter `?A2A-Version=1.0`. Without one the server answers
`-32009`. Add `-H 'A2A-Version: 1.0'` to each `curl` example above that posts to an A2A route.

`GET /agents` takes three query filters:

- `namespace`: only that namespace's agents.
- `status`: `online`, `busy`, `offline` or `all`; every agent by default.
- `label`: `KEY=VALUE`, repeatable; only agents with every label.

A tenant is named by the `Hotline-Tenant` header or the `?tenant=` query parameter (the header wins),
on `/agents`, on every `/members/*` route and on the card routes. With neither, the request is in
the `default` tenant, and a tenant that is not a slug is `400`. On an A2A request the tenant is
`params.tenant` (a card says which to send in its `supportedInterfaces[].tenant`); a request that also
names it by header or query and differs is `-32602`.

The path parameters `{namespace}` and `{name}` are in the paths. The full list is in `/openapi.yaml`,
or in the repo's
[`generated/openapi.yaml`](https://github.com/kubed-io/hotline/blob/main/generated/openapi.yaml).
