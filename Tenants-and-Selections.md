# Tenants and selections

Keep groups of agents and callers apart on one Hotline, and narrow what one caller sees and who
may reach an agent. A tenant is a hard boundary a caller names. Inside a tenant, a selection
narrows a caller's view and an accept list narrows who may reach an agent. A Hotline that never
names a tenant has one, called `default`, and works as it always did.

## Name a tenant

A tenant is a slug: lowercase letters, digits and hyphens, the same rule as an agent's name. You
never create one, since naming a tenant uses it. Each request names its own tenant, and Hotline
keeps nothing about which tenant a caller is in:

- Over HTTP, send the header `Hotline-Tenant: work` or the query parameter `?tenant=work`. The
  header wins when both are present.
- Over stdio there are no headers, so the server process's `HOTLINE_TENANT` names it. It is
  `default` when unset or blank, and a value that is not a slug stops the server, naming the
  variable.
- A request that names no tenant is in `default`.

Nothing crosses a tenant's edge: the directory, mail, tasks and conversations are all per
tenant, and the same name in two tenants is two agents. Ask for the directory in each, with a
`ops` agent that only the `work` tenant has:

```sh
curl -s http://127.0.0.1:8000/agents | jq -c '[.agents[] | .name]'
curl -s -H 'Hotline-Tenant: work' http://127.0.0.1:8000/agents | jq -c '[.agents[] | .name]'
```

```text
["assistant"]
["assistant","ops"]
```

A tenant that is not a slug is refused with a `400`. Tenants are self-declared, like the caller's
name: they keep honest callers apart. To enforce a tenant, have your gateway set the header, as
[Deployment](Deployment#behind-a-proxy) describes for `Hotline-Agent`. A member joins one tenant,
from `--tenant`, `HOTLINE_TENANT` or the request's tenant, and its key, token and box belong to
that tenant ([Members and mail](Members-and-Mail)).

## Put an agent in some tenants only

A configured agent is in every tenant unless its entry lists `tenants`. In every tenant, each
tenant has its own tasks and conversations with it. Listed, the agent exists only in those
tenants, and anywhere else it is unknown, as any missing agent is:

```yaml
agents:
- name: ops
  description: Reads the cluster's state.
  backend: n8n
  tenants: [work]
  params:
    agent_id: def456
```

An empty `tenants` list stops the load, since an agent in no tenant is a typo. A member may take
the name of a configured agent in a tenant where that agent is not.

## Select the agents a caller sees

A caller can narrow its own view to some agents. Send `Hotline-Agents` or `?agents=` with a
comma-separated list of items. Without it, a caller sees every configured agent in its tenant.
The selection applies to the directory (`a2a://agents/_index.md`), `GET /agents`, the cards and
`send_message`: an agent outside it is unknown to that caller.

An item is one of these:

| Item | Selects | Example |
|---|---|---|
| a name | `default/<name>` | `assistant` |
| an address | one agent, in its namespace | `cluster/cluster-15` |
| a glob | every address it matches, with `*` standing for any run of slug characters | `*/cluster-*` |
| `label:KEY=VALUE` | agents whose label has that value | `label:team=docs` |
| `label:KEY` | agents that have the label, whatever its value | `label:team` |

Join conditions in one item with `;` and all must hold. Separate items with `,` and an agent any
item selects is selected. With three members joined, `cluster/cluster-15` and `actions/actions-1`
labelled `team=docs`, and `cluster/cluster-16` labelled `team=party`:

| `Hotline-Agents` | The caller sees |
|---|---|
| `cluster/cluster-15` | `cluster/cluster-15` |
| `*/cluster-*` | `cluster/cluster-15`, `cluster/cluster-16` |
| `label:team=docs` | `actions/actions-1`, `cluster/cluster-15` |
| `*/cluster-*;label:team=docs` | `cluster/cluster-15` |
| `assistant, cluster/cluster-16` | `default/assistant`, `cluster/cluster-16` |

To give an agent another tool name in the `agents` tool mode, prefix an exact item with an alias:
`helper=cluster/cluster-15`. An item with an alias is one exact address, with no glob, label or `;`.

### When a selection matches nothing

An item that matches nothing adds nothing. A selection that matches nothing lists an empty
directory, and `send_message` to an agent outside it fails as an unknown agent, with the
selection in the message:

```text
Unknown agent 'nothing/here'. Available agents in this session's Hotline-Agents selection: assistant, cluster/cluster-15. Read a2a://agents/_index.md to inspect.
```

A malformed item, one that is no name, glob or label test, is refused as invalid params and names
the item: `Hotline-Agents item 1 must be [alias=]name, [alias=]namespace/name, a glob or
label:KEY[=VALUE], joined with ';'.` The selection is a caller's own view and no
security: the caller sets the header. Keeping callers apart is the gateway's job.

## Say who may reach an agent

An agent can list the callers it accepts. A configured agent sets `accepts` in its entry, and a
member sets `--accepts` when it joins. The value is a selection, in the same grammar, matched
against the caller's address and, for a member that proves its key and token, its labels:

```yaml
agents:
- name: reviewer
  description: Reviews pull requests.
  backend: n8n
  accepts: "*/cluster-*"
  params:
    agent_id: ghi789
```

```sh
hotline member join --name reviewer --accepts '*/cluster-*' --env-file member.env
```

A message from anyone else is refused as an unknown agent, the answer an agent outside the
caller's own selection gets, so the refusal reveals nothing. The refused agent still appears in
the caller's directory. An agent with no `accepts` accepts every caller in its tenant, and an
answer to a message the agent sent always passes. An alias in `accepts` is refused.

For example, `*/cluster-*` sessions select `*/actions-*` and the `actions-*` sessions accept
`*/cluster-*`: the two groups can talk, and no one else can reach the `actions-*` sessions.

## A2A callers and tenants

An [A2A][] caller names its tenant in the request, not in a header. An agent's Agent Card says
which one to send. A card served in a tenant other than `default` carries it in
`supportedInterfaces`:

```sh
curl -s -H 'Hotline-Tenant: work' \
  http://127.0.0.1:8000/agents/default/ops/.well-known/agent-card.json | jq -c .supportedInterfaces
```

```text
[{"url":"http://127.0.0.1:8000/agents/default/ops/a2a","protocolBinding":"JSONRPC","protocolVersion":"1.0","tenant":"work"}]
```

Put that `tenant` in the request's `params`. A card in `default` has no `tenant`, so a client
that never names one is unaffected. If a request names a tenant in `params.tenant` and also in the
header or query, and the two differ, Hotline answers `-32602`, `params.tenant and Hotline-Tenant
name different tenants`. [Endpoints](Endpoints) lists the A2A routes.

---

See also: [Clients](Clients) (where the headers go) · [Members and mail](Members-and-Mail)
(`--accepts` and `--tenant` for a member) · [Configuration](Configuration) (the `tenants` and
`accepts` keys) · [the tenants spec][tenants-spec]

[A2A]: https://a2a-protocol.org/
[tenants-spec]: https://github.com/kubed-io/hotline/wiki/tenants
