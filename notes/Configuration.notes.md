## Config file and precedence

The config is read from the YAML file named by `CONFIG_FILE` or `--config-file`; none is read unless
named. Every setting also has an env var and a flag, and a flag beats an env var, which beats the
file.

## Backends and agents

An entry's fields are the `backends[]` and `agents[]` rows; the table shows the `openai_responses`
backend's. The full schema is `/config.schema.json`, also in the repo as
[`generated/config.schema.json`](https://github.com/kubed-io/hotline/blob/main/generated/config.schema.json),
and an example is
[`examples/config.yaml`](https://github.com/kubed-io/hotline/blob/main/examples/config.yaml).

An agent's `tenants` is a list of tenant slugs, at least one. Unset, the agent is in every tenant, and
each tenant has its own tasks and contexts with it. Listed, the agent is carded, listed, selectable,
sendable and the default agent only in those tenants; anywhere else it is unknown, with the answer an
unknown agent always gets. A member may take the name of a configured agent in a tenant the agent is
not in.

## Notifiers

`notifiers[]` entries say who is told when mail waits for a name nobody is running; the entry's `kind`
is `webhook`, and its fields, such as `url`, `auth` and `timeout`, are in the schema
(`/config.schema.json`, also
[`generated/config.schema.json`](https://github.com/kubed-io/hotline/blob/main/generated/config.schema.json)),
as a backend's are. [Members and mail](Members-and-Mail#when-nobody-is-running) shows one at work
([CFG-19](https://github.com/kubed-io/hotline/wiki/config)).

## Tenant over stdio

An HTTP request names its tenant in `Hotline-Tenant`. Over stdio there are no headers, so the server
process's own `HOTLINE_TENANT` names it (a slug; `default` when unset or blank). It is not a setting
in the table above: the server refuses a value that is no slug, naming the variable.
[Tenants and selections](Tenants-and-Selections) says how a caller names a tenant.
