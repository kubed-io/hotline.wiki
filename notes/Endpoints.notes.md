## Parameters

Set `URL` as at the top of this page, and each `curl` example above sends a request body its route
accepts. In a path, `string` stands for a value of yours: replace it with the agent's `{namespace}`
and `{name}`, or the `{member_key}` that `POST /members/register` answers with. A route whose table
lists `Hotline-Member-Token` needs that header too, with the token from the same answer.
[Getting started](Getting-Started#message-it) walks through a first A2A call.

Each route's table above lists its parameters. What they leave out:

Every A2A request, `POST /a2a` and `POST /agents/.../a2a`, needs the `A2A-Version` header or query
parameter: without one the server answers `-32009`. An A2A call also needs `-H 'A2A-Version: 1.0'`, on
every `curl` example above that posts to an A2A route.

`GET /agents`' `status` is `online`, `busy`, `offline` or `all`, and its `wake` is `pending`, `claimed`
or `stuck`: then the open names nobody holds that have one are listed too (MAIL-18). Any other `wake` is
`400`.

A wake is answered and redriven by member key, with no member token: `POST /members/{member_key}/wake/claim`
(`{by, ref?, note?, failed?, attempt?}`) says a waker took it, and `POST /members/{member_key}/wake` sends it
again. Both are open to any caller the gateway admits (MAIL-17).

A tenant is named by the `Hotline-Tenant` header or the `?tenant=` query parameter (the header wins),
on `/agents`, on every `/members/*` route and on the card routes. With neither, the request is in
the `default` tenant, and a tenant that is not a slug is `400`. On an A2A request the tenant is
`params.tenant` (a card says which to send in its `supportedInterfaces[].tenant`); a request that also
names it by header or query and differs is `-32602`.

The OpenAPI document is `/openapi.yaml`, also in the repo as
[`generated/openapi.yaml`](https://github.com/kubed-io/hotline/blob/main/generated/openapi.yaml).
