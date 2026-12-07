# Hotline

Welcome to the **Hotline** wiki — the manual and design reference for `kubed-io/hotline`.

Hotline is an **A2A and MCP hub** built on [`kubed-mcp`](https://github.com/kubed-io/quick-mcp). It gives interactive coding agents, web AI clients, and A2A callers one consistent switchboard for reaching heterogeneous agentic backends.

## Pages

- **[Specification](Specification)** — What Hotline does, one numbered area per page (package, config, domain, state, backends, MCP, A2A, HTTP, members, mail, the Responses binding).
- **[The skeleton](2026-12-03-skeleton)** — What is built: the map of the code, the rules it sets, and which issue fills each blank.
- **[Design, 2026-12-03](2026-12-03-hotline-design)** — The reasoning behind the spec: verified protocol and provider facts, the review log, and candidates for quick-mcp.
- **[Architecture](Architecture)** — System goals, protocol surface (MCP + A2A), pluggable backend adapters, session addressing, and roadmap.
- **[Tools](Tools)** — Generated reference of every MCP tool the live `hotline` server exposes.
- **[Configuration](Configuration)** — Generated reference of every config item: its env var, flag, type, default and whether it is secret.
- **[Endpoints](Endpoints)** — Generated reference of every HTTP route, with `curl` examples, the A2A endpoints and their schemas.

## Repository links

- [README](https://github.com/kubed-io/hotline#readme) — High-level overview and quick start
- [CONTRIBUTING.md](https://github.com/kubed-io/hotline/blob/main/CONTRIBUTING.md) — Dev setup, CI gates, wiki generation, and changelog rules
- [AGENTS.md](https://github.com/kubed-io/hotline/blob/main/AGENTS.md) — Architectural invariants for coding agents
- [CHANGELOG.md](https://github.com/kubed-io/hotline/blob/main/CHANGELOG.md) — Release history
