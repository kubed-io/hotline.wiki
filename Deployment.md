# Deployment

Run Hotline for a team: several replicas on [Redis][], behind a proxy that sets who callers are,
and stopping without dropping work. [Configuration](Configuration) lists every setting, and
[Endpoints](Endpoints) has the probes and routes. To try Hotline on your own machine first, see
[Getting started](Getting-Started).

## Run the image

The image serves [MCP][] and [A2A][] over HTTP on port 8000. It reads its config from a file you
mount, and runs as UID 65534, so the file must be readable by that user:

```sh
docker run --rm -p 8000:8000 \
  -v "$PWD/config.yaml:/etc/hotline/config.yaml:ro" \
  -e CONFIG_FILE=/etc/hotline/config.yaml \
  -e A2A_PUBLIC_URL=https://hotline.example.com \
  -e ASSISTANT_TOKEN \
  kubed/hotline:v<version>
```

Export `ASSISTANT_TOKEN`, or whichever variables your config reads, before you run it: the
server stops at start when one is missing. The config shape is in
[Fronting agents](Fronting-Agents).

Pin a release. A bare `kubed/hotline` is the newest build of `main`, which can be ahead of the
last release. Read the current version from the [Releases][releases] page and use it in the tag,
as `kubed/hotline:v<version>`. [Docker Hub][] lists every tag.

## One replica

The memory store is the default: no setting, and nothing else to run. Tasks and conversations live
in the process and end with it.

## Several replicas

- Set `STORE_ENGINE=redis` and `REDIS_HOST` on every replica, plus `REDIS_PORT` and
  `REDIS_PASSWORD` as needed. The replicas share one store under one prefix (`STORE_PREFIX`,
  `hotline` by default), so a task started on one replica is read, woken and cancelled from any
  other. An unreachable Redis stops the start. The store comes from
  [kubed-mcp][quick-mcp-store], which Hotline is built on.
- More than one replica on the memory store is a misconfiguration: each replica keeps its own
  tasks, and a caller's next request finds none of them. The `store` report in `/health` shows the
  engine, and behind a load balancer its `engine` must be `redis`.
- Each running MCP-task turn holds one Redis pubsub connection, and the connection pools grow under
  load and keep their connections: about 2.6 Redis clients per concurrent MCP-task turn. Size
  Redis's client limit for that.
- In [Kubernetes][], beside a Service named `redis`, set `enableServiceLinks: false` on the pod.
  Otherwise Kubernetes injects a `REDIS_PORT` variable, and it stops the start.

## Behind a proxy

- **Set `a2a.public_url`** (`A2A_PUBLIC_URL`) to the URL callers reach Hotline at. Unset, an Agent
  Card's URLs follow the request's `Host` header.
- **Callers are self-declared, not authenticated.** A caller names itself with `Hotline-Agent`, or
  with `?agent=` when it sends no header, and Hotline believes it. Deploy behind auth, with the
  gateway setting `Hotline-Agent` on every request from a verified identity (a header it sets beats
  the query), or stripping `agent` from the query. A caller that names none is `anonymous` on MCP
  and `a2a` on A2A, and anonymous callers share their tasks and their mail. A self-asserted
  address that names a member reads, lists and cancels that member's tasks and answers mail sent
  to it. Only the member's box, its mail, is protected.
- Through a gateway that puts several servers on one connection, addresses take the gateway's
  form: see [kubed-mcp's gateway page][quick-mcp-gateway]. Hotline's results, refusals,
  instructions, descriptions and skill name addresses in that form. Name the gateway target
  something other than `hotline`: behind a target of that name the skill's address is never
  written ([quick-mcp#205][quick-mcp-205]).
- To keep teams apart on one Hotline, have the gateway also set `Hotline-Tenant`:
  see [Tenants and selections](Tenants-and-Selections).

## Stopping

- **Set `server.graceful_timeout` short** (`GRACEFUL_TIMEOUT`, 15 seconds by default). Open A2A SSE
  streams end only when it runs out, so they hold every stop that long.
- **Set the pod's termination grace period with running turns in mind.** A stopping replica fails
  its running turns at once (`the server stopped; send again`), and the other replicas read that.
  Its drain then waits for those turns' backend calls to end, so the process stays up until the
  backend answers, bounded only by the grace period. If Redis is unreachable, failing the turns
  gives up after 10 seconds, and each cleanup of a cancelled call after 10 seconds of its own.

## Credentials

Put credentials in `auth` and `params` through `{env: NAME}`, never in the file: Hotline reads the
variable at load, as [`examples/config.yaml`][example-config] does.

---

See also: [Configuration](Configuration) (every setting) · [Endpoints](Endpoints) (probes and
routes) · [How Hotline works](Architecture) (the store and the hub) ·
[Tenants and selections](Tenants-and-Selections)

[A2A]: https://a2a-protocol.org/
[Docker Hub]: https://hub.docker.com/r/kubed/hotline/tags
[example-config]: https://github.com/kubed-io/hotline/blob/main/examples/config.yaml
[Kubernetes]: https://kubernetes.io/
[MCP]: https://modelcontextprotocol.io/
[quick-mcp-205]: https://github.com/kubed-io/quick-mcp/issues/205
[quick-mcp-gateway]: https://github.com/kubed-io/quick-mcp/wiki/gateway
[quick-mcp-store]: https://github.com/kubed-io/quick-mcp/wiki/store
[Redis]: https://redis.io/
[releases]: https://github.com/kubed-io/hotline/releases
