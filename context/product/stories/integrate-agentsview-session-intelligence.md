---
concord_version: 1
id: integrate-agentsview-session-intelligence
type: story
title: "Integrate AgentsView for agent session intelligence and behavior improvement"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/integrations.md
  - type: depends-on
    target: run-pi-durable-pinned-repositories.md
  - type: depends-on
    target: configure-workspace-bot-and-user-agents.md
  - type: depends-on
    target: live-agent-workbench-view.md
---

# Integrate AgentsView for agent session intelligence and behavior improvement

## Description

Integrate AgentsView (`agentsview.io`) with Concord so authorized workspace members can search, score, and analyze historical Pi Durable agent sessions—tracking token/cost usage, tool effectiveness, command approval/denial patterns, and Git/RevEngine outcomes—to systematically improve agent behavior, prompts, and project rules.

## Acceptance criteria

- Concord exports sanitized, workspace-scoped Pi Durable session archives (transcripts, tool calls/results, token/cost metrics, agent profile `workspace_bot` vs. `user_agent`, command review outcomes, RevEngine summaries, and Git/PR outcomes) in an AgentsView-compatible format.
- A workspace-scoped AgentsView surface (integrated view or authenticated self-hosted service link) provides full-text transcript search, cost/token and active-time analytics, and Git outcome totals filtered by workspace, agent profile, model, and date range.
- Tool-effectiveness analysis highlights repeated tool failures, retries, and wasted turns with direct citations back to the corresponding Concord session and tool-call records.
- Every AgentsView view and export enforces Concord workspace RBAC and isolation; users cannot search or view transcripts from workspaces they do not belong to.
- Exported transcripts and analytics redact API keys, repository credentials, session cookies, and private user-agent secrets before persistence or indexing.
- Automated tests cover archive serialization, secret redaction, cross-workspace isolation, RBAC enforcement, and metric/citation accuracy against fixture sessions.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/30-integrate-agentsview-session-intelligence.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
