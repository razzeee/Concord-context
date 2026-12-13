---
concord_version: 1
id: live-agent-workbench-view
type: story
title: "Build live multi-session agent workbench view"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/pi-durable-upgrades.md
  - type: depends-on
    target: run-pi-durable-pinned-repositories.md
  - type: depends-on
    target: configure-workspace-bot-and-user-agents.md
---

# Build live multi-session agent workbench view

## Description

Add a live workbench view in `apps/web` where workspace members can watch AI agents working in flight—switching between active and recent sessions, following streamed conversation turns, tool calls, and command output in real time, inspecting live diffs and pinned evidence, and handling inline approvals, steering, cancellation, or retries.

## Acceptance criteria

- The workspace **Sessions** view provides a live workbench with a session rail/sidebar showing all in-flight and recent sessions, filterable by status (`queued`, `running`, `waiting_for_approval`, `completed`, `failed`, `cancelled`) and agent class (`workspace_bot` vs. `user_agent`).
- Selecting a session streams ordered events over SSE with `Last-Event-ID` replay, rendering conversation turns, tool calls/results, command status, progress updates, and findings in real time without losing history on page reload or reconnect.
- Waiting command requests render inline review cards with approve/deny actions and notes for authorized second-user reviewers; controls are hidden/forbidden for the requesting user and roles without `reviews.manage`.
- An inspector panel shows pinned context/code revisions, changed files and diffs (when available), stdout/stderr artifact previews, evidence links, and links to any created drafts or Forgejo pull requests.
- Authorized users can cancel, retry, or steer an active Pi Durable session directly from the workbench, with every control action audited and enforced server-side.
- The workbench degrades cleanly on narrow/mobile viewports without horizontal overflow and preserves selected session and filters across reload.
- Playwright desktop and narrow-screen tests cover multi-session switching, live SSE updates and reload replay, inline second-user approval/denial, hidden controls for unauthorized roles, and cancellation/retry states.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/28-live-agent-workbench-view.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
