# Deployment

What to set when Hotline runs for real. Every setting is in [Configuration](Configuration), and the
probes and routes are in [Endpoints](Endpoints).

## One replica

The memory engine is the default: no setting, and nothing else to run. Tasks and conversations live
in the process and end with it.

## Several replicas

- Set `STORE_ENGINE=redis` and `REDIS_HOST` (and `REDIS_PORT`, `REDIS_PASSWORD` as needed) on every
  replica. They share one store under one prefix (`STORE_PREFIX`, `hotline` by default), so a task
  started on one replica is read, woken and cancelled from any other. An unreachable Redis fails the
  boot. The store is [`kubed-mcp`'s](https://github.com/kubed-io/quick-mcp/wiki/store).
- More than one replica on the memory engine is a misconfiguration: each replica keeps its own
  tasks, and a caller's next request finds none of them. `/health`'s `store` report shows the
  engine.
  Behind a load balancer its `engine` must be `redis`.
- Each running MCP-task turn holds one Redis pubsub connection, and the connection pools grow under
  load and keep their connections: about 2.6 Redis clients per concurrent MCP-task turn. Size
  Redis's
  client limit for that.
- In Kubernetes, beside a Service named `redis`, set `enableServiceLinks: false`, or the
  `REDIS_PORT` Kubernetes injects stops the boot.

## Behind a proxy

- **Set `a2a.public_url`** (`A2A_PUBLIC_URL`) to the URL callers reach Hotline at. Unset, an Agent
  Card's URLs follow the request's `Host` header.
- **Callers are self-declared, not authenticated.** A caller names itself with `Hotline-Agent`, or
  with `?agent=` when it sends no header, and Hotline believes it. Deploy behind auth, with the
  gateway setting `Hotline-Agent` on every request from a verified identity (a header it sets beats
  the query), or stripping `agent` from the query. A caller that names none is `anonymous` on MCP
  and `a2a` on A2A, and anonymous callers share their tasks and their mail. A self-asserted address
  that names a member reads, lists and cancels that member's tasks and answers mail sent to it; only
  the member's box, its mail, is protected. Real identity is the auth epic's.
- Through a gateway that puts several servers on one connection, addresses take the gateway's
  form: see [`kubed-mcp`'s gateway page](https://github.com/kubed-io/quick-mcp/wiki/gateway).
  Hotline's results, refusals, instructions, descriptions and skill name addresses in that form.
  Name the gateway target something other than `hotline`: behind a target of that name the
  skill's address is never written (kubed-io/quick-mcp#205).

## Stopping

- **Set `server.graceful_timeout` short** (`GRACEFUL_TIMEOUT`, 15 seconds by default). Open A2A SSE
  streams end only when it runs out, so they hold every stop that long.
- **Set the pod's termination grace period with running turns in mind.** A stopping replica fails
  its running turns at once (`the server stopped; send again`), and the other replicas read that.
  Its drain then waits for those turns' backend calls to end, so the process stays up until the
  backend answers, bounded only by the grace period.

## Credentials

Put credentials in `auth` and `params` through `{env: NAME}`, never in the file: Hotline reads the
variable at load, as `examples/config.yaml` does.
