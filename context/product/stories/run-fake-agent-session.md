---
concord_version: 1
id: run-fake-agent-session
type: story
title: "Run an evidence-backed fake agent session"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/analysis.md
  - type: depends-on
    target: enforce-workspace-roles-capabilities.md
  - type: depends-on
    target: search-navigate-traceability.md
  - type: depends-on
    target: index-application-code-symbols.md
---

# Run an evidence-backed fake agent session

## Description

Let a user start a deterministic analysis session that pins available context and code, streams durable progress, and returns findings whose evidence and uncertainty can be inspected and replayed.

## Acceptance criteria

- Starting a session records its user, originating artifact or task, capabilities, context revision, code revision, and available source snapshots.
- The deterministic fake backend moves through queued, running, and completed or failed lifecycle states using durable jobs and ordered events.
- Findings identify evidence references, evidence coverage, uncertainty, and human-confirmed versus agent-discovered relationships.
- The UI reconnects and replays conversation, progress, findings, and failures without losing ordering.
- Source changes mark the session stale but do not alter its pinned inputs or completed findings.
- Tests cover missing optional capabilities, unavailable sources, cancellation, failure, event replay, retries, and cross-workspace access.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/13-run-fake-agent-session.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
