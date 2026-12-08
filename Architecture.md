# Architecture

Hotline is an A2A-style MCP and A2A hub that bridges **interactive coding agents** (IDE assistants, CLI harnesses, web AI clients) with **cluster and remote agentic backends** (workflow agents, CI runners, queue workers, webhooks, and native A2A agents).

## Core model

- **Front door:** Serves **MCP** (Streamable HTTP + stdio via `kubed-mcp` / FastMCP) and **A2A** endpoints from one Python service.
- **State & routing:** Uses immutable session/task IDs internally while exposing human-friendly member names and aliases to callers.
- **Backends normalized to A2A:** Every configured backend is adapted to the same task lifecycle (submit, poll/stream status, cancel, message, input-required handoffs):
  - **Members** — Live coding sessions in any pod or on any machine that join Hotline's pool, with mail between them across harnesses.
  - **Queue-backed workers** — Redis-backed queues scaling ephemeral runners (e.g. via KEDA).
  - **GitHub Actions dispatch** — Triggering headless runner workflows via `repository_dispatch` with callback correlation.
  - **OpenAI Responses / workflow APIs** — Adapting Responses-compatible endpoints (such as standalone n8n agents) into A2A task semantics.
  - **Webhooks & native A2A 1.0 agents** — Direct HTTP/SSE forwarding to external agents.

## Guiding principles

1. **Thin platform on `kubed-mcp`:** Reuse `QuickMCP` for transport, middleware, config, and optional telemetry (`kubed-mcp[telemetry]`).
2. **No silent hangs:** Long-running agent turns return task handles or use async task primitives rather than blocking MCP tool calls past client timeouts.
3. **Config-driven backends:** Adding a new backend or member is configuration, not bespoke glue code per caller.
4. **Incremental delivery:** Ship a minimal end-to-end vertical slice first (bootstrap `hello-world` → registry & messaging → backend adapters → native A2A surface).

## Current milestone

**Epic 1 is built.** Hotline serves MCP and A2A 1.0 in front of the agents in its config, reaches them through its first backend, `openai_responses`, and keeps every task and conversation on one store: in memory, or on Redis for several replicas. Members, mail and more backends come next.

For the full interface contracts, `openai_responses` backend design, `tasks` extension analysis, per-harness hooks, and Epic 1 breakdown, see the **[Specification](Specification)** and the **[2026-12-03 design](2026-12-03-hotline-design)**.
