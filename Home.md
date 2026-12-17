# Hotline

Welcome to the **Hotline** wiki — the manual and design reference for `kubed-io/hotline`.

Hotline is an **A2A and MCP hub** built on [`kubed-mcp`](https://github.com/kubed-io/quick-mcp). It gives interactive coding agents, web AI clients, and A2A callers one consistent switchboard for reaching heterogeneous agentic backends.

## Pages

- **[Specification](Specification)** — What Hotline does, one numbered area per page (package, config, domain, state, backends, MCP, A2A, HTTP, members, mail, tenants, the Responses binding). What is built is the spec without its *(proposed)* rows.
- **[Design, 2026-12-03](2026-12-03-hotline-design)** — The reasoning behind the spec: verified protocol and provider facts, the review log, and candidates for quick-mcp.
- **[Design, 2026-12-04](2026-12-04-mail-and-wake-design)** — The reasoning behind members, mail and wake. Its reply and `undelivered_ttl` are overtaken by the repo's `docs/superpowers/plans/2026-12-08-messages-not-replies.md`.
- **[Design, 2026-12-08, tenants](2026-12-08-tenants-and-mesh-design)** — The reasoning behind tenants, accept lists and the selection grammar.
- **[Design, 2026-12-08, resources first](2026-12-08-resources-first-design)** — The reasoning behind `send_message` as the one tool and the `a2a://` resources.
- **[Design, 2026-12-09, agent cards](2026-12-09-agent-cards-design)** — Proposed: config entries shaped like A2A Agent Cards, and tenants derived from them.
- **[The skeleton](2026-12-03-skeleton)** — History: the code map and test count as of the first build, with every blank since filled.
- **[Architecture](Architecture)** — The core model, guiding principles and current milestone.
- **[Installing](Installing)** — Run it on your machine over stdio with pip, uvx or Docker, and the two settings it needs.
- **[Clients](Clients)** — What works today for each MCP client, with a setup guide each: [Claude Code](Claude-Code), [Antigravity](Antigravity), [Codex](Codex), [n8n](n8n), [VS Code / Copilot](VS-Code-Copilot) and [Cursor](Cursor).
- **[Deployment](Deployment)** — Replicas and Redis, running behind a proxy, stopping, and credentials.
- **[Tools](Tools)** — Generated reference of every MCP tool the live `hotline` server exposes.
- **[Configuration](Configuration)** — Generated reference of every config item: its env var, flag, type, default and whether it is secret.
- **[Endpoints](Endpoints)** — Generated reference of every HTTP route, with `curl` examples, the A2A endpoints and their schemas.

## Repository links

- [README](https://github.com/kubed-io/hotline#readme) — High-level overview and quick start
- [CONTRIBUTING.md](https://github.com/kubed-io/hotline/blob/main/CONTRIBUTING.md) — Dev setup, CI gates, wiki generation, and changelog rules
- [AGENTS.md](https://github.com/kubed-io/hotline/blob/main/AGENTS.md) — Architectural invariants for coding agents
- [CHANGELOG.md](https://github.com/kubed-io/hotline/blob/main/CHANGELOG.md) — Release history
