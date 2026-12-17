# Tenants and selections

How to keep groups of agents and callers apart on one Hotline, and how to narrow what one caller
sees and who may reach an agent.

## Name a tenant

<!-- Writer B: Hotline-Tenant header or ?tenant=; over stdio HOTLINE_TENANT; a slug; default when
unset; nothing crosses (directory, mail, tasks). Source: spec tenants.md TNT-1 to TNT-3,
wiki/notes/Configuration.notes.md ("Tenant over stdio"). -->

## Put an agent in some tenants only

<!-- Writer B: agents[].tenants in the config; unset is every tenant, each with its own tasks and
contexts. Source: examples/config.yaml (the ops agent), TNT-5. -->

## Select the agents a caller sees

<!-- Writer B: Hotline-Agents / ?agents=, names, globs, label:KEY=VALUE, ';' AND, ',' OR, aliases.
Source: spec mcp-surface.md MCP-23, MCP-24. One example per form. -->

## Say who may reach an agent

<!-- Writer B: agents[].accepts for configured agents, --accepts for members; an answer always
passes. Source: TNT-12, MBR-23. -->

## A2A callers and tenants

An [A2A](https://a2a-protocol.org/) caller names its tenant in the request.

<!-- Writer B: a card's supportedInterfaces[].tenant, params.tenant, -32602 on a mismatch. Source:
TNT-11, wiki/notes/Endpoints.notes.md. -->

---

See also: [Clients](Clients) · [Members and mail](Members-and-Mail) ·
[Configuration](Configuration) · [the tenants spec](https://github.com/kubed-io/hotline/wiki/tenants)
