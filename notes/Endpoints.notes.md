## Parameters

The tables below list each route's responses but not its parameters. These are the ones that matter.

Every A2A request, `POST /a2a` and `POST /agents/.../a2a`, needs the `A2A-Version` header set to
`1.0` (or `1.0.x`), or the query parameter `?A2A-Version=1.0`. Without one the server answers
`-32009`. Add `-H 'A2A-Version: 1.0'` to each `curl` example above that posts to an A2A route.

`GET /agents` takes three query filters:

- `namespace`: only that namespace's agents.
- `status`: `online`, `busy`, `offline` or `all`; every agent by default.
- `label`: `KEY=VALUE`, repeatable; only agents with every label.

The path parameters `{namespace}` and `{name}` are in the paths. The full list is in `/openapi.yaml`,
or in the repo's
[`generated/openapi.yaml`](https://github.com/kubed-io/hotline/blob/main/generated/openapi.yaml).
