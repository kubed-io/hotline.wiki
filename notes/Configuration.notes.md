## Config file and precedence

The config is read from the YAML file named by `CONFIG_FILE` or `--config-file`; none is read unless
named. Every setting also has an env var and a flag, and a flag beats an env var, which beats the
file.

## Backends and agents

The table shows `backends` and `agents` as lists without their entries' fields. Those fields are in
`/config.schema.json` under `$defs` (`AgentEntry`, `OpenAIResponsesConfig`), which is also in the repo as
[`generated/config.schema.json`](https://github.com/kubed-io/hotline/blob/main/generated/config.schema.json),
and in
[`examples/config.yaml`](https://github.com/kubed-io/hotline/blob/main/examples/config.yaml).

An agent's `tenants` is a list of tenant slugs, at least one. Unset, the agent is in every tenant, and
each tenant has its own tasks and contexts with it. Listed, the agent is carded, listed, selectable,
sendable and the default agent only in those tenants; anywhere else it is unknown, with the answer an
unknown agent always gets. A member may take the name of a configured agent in a tenant the agent is
not in.

## Tenant over stdio

An HTTP request names its tenant in `Hotline-Tenant`. Over stdio there are no headers, so the server
process's own `HOTLINE_TENANT` names it (a slug; `default` when unset or blank). It is not a setting
in the table above: the server refuses a value that is no slug, naming the variable.
