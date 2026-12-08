# Architecture

Hotline is an A2A-style MCP and A2A hub that bridges **interactive coding agents** (IDE assistants, CLI harnesses, web AI clients) with **cluster and remote agentic backends** (workflow agents and other agent APIs, and CI runner jobs that join as members).

## Core model

- **Front door:** Serves **MCP** (Streamable HTTP + stdio via `kubed-mcp` / FastMCP) and **A2A** endpoints from one Python service.
- **State & routing:** Uses immutable session/task IDs internally while exposing human-friendly member names and aliases to callers.
- **Agents normalized to A2A:** Every agent is adapted to the same task lifecycle (submit, poll/stream status, cancel, message, input-required handoffs):
  - **Members** — Live coding sessions in any pod or on any machine that join Hotline's pool, with mail between them across harnesses. Mail waits in a box while a member is away.
  - **`openai_responses`** — Adapting Responses-compatible endpoints (such as standalone n8n agents) into A2A task semantics.
  - **`a2a`** *(proposed)* — Forwarding to native A2A 1.0 agents.
  - **Waking** *(proposed)* — Hotline never starts an agent. It publishes a wake event for mail that waits for an absent member, and something outside Hotline, such as a workflow that dispatches a runner job, answers it.

## Guiding principles

1. **Thin platform on `kubed-mcp`:** Reuse `QuickMCP` for transport, middleware, config, and optional telemetry (`kubed-mcp[telemetry]`).
2. **No silent hangs:** Long-running agent turns return task handles or use async task primitives rather than blocking MCP tool calls past client timeouts.
3. **Config-driven backends:** Adding a new backend or member is configuration, not bespoke glue code per caller.
4. **Incremental delivery:** Ship a vertical slice of the spec at a time, each requirement true of the code or tagged *(proposed)*.

## Current milestone

Built: Hotline serves MCP and A2A 1.0 in front of the agents in its config, reaches them through its first backend, `openai_responses`, and keeps every task and conversation on one store: in memory, or on Redis for several replicas. Members join the pool and take their mail from a box, and answer by sending a message.

*(proposed)* Wake events, mail over the bus, the Claude Code, Antigravity and Codex hooks, the `a2a` backend and the Responses binding.

For the full interface contracts, `openai_responses` backend design, `tasks` extension analysis, per-harness hooks, and Epic 1 breakdown, see the **[Specification](Specification)**, and the designs it was split from: **[2026-12-03](2026-12-03-hotline-design)** and **[2026-12-04](2026-12-04-mail-and-wake-design)**.
