---
concord_version: 1
id: workbench-context-reset
type: story
title: "Add Workbench thread context reset (`reset(handoff?)`)"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/pi-durable-upgrades.md
  - type: depends-on
    target: sqlite-workbench-storage.md
---

# Add Workbench thread context reset (`reset(handoff?)`)

## Description

Allow workspace members with `engineering.use` to reset a Workbench thread's model context (with an optional handoff note) via API, thread menu, and `⌘K` command palette, rendering a clear reset divider in the multiplayer transcript so teammates see where the agent's context window started fresh.

## Acceptance criteria

- `InteractiveSessionHandle` exposes `reset(handoff?: string)` backed by `conversation.reset(handoff, context)`.
- `POST /api/workspaces/:workspaceId/workbench/threads/:threadId/reset` accepts `{ handoff?: string }`, enforces writable workspace + `engineering.use` server-side (matching `compact`), and records an audit event.
- OpenAPI spec and Orval web client are regenerated for the reset endpoint.
- `normalizeConversationView` renders `pi.reset` entries as a visible system divider item (including the handoff note when provided) instead of dropping them.
- The Workbench UI exposes **Reset context** (with optional handoff note input) in both the thread action menu and the `⌘K` command palette on desktop and narrow viewports, hidden/disabled when the user lacks permission.
- Session, API (including RBAC denial), and UI/E2E tests verify that resetting clears prior model context, carries the handoff note forward, and displays the reset divider to multiplayer participants.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/pi-durable-upgrades/issues/08-workbench-context-reset.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
