---
concord_version: 1
id: manual-run-workbench-timeline-cleanup
type: story
title: "Run a Schedule on demand in a Workbench thread with Run history and no-op cleanup"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/ai-schedules.md
  - type: depends-on
    target: create-view-manage-schedules.md
---

# Run a Schedule on demand in a Workbench thread with Run history and no-op cleanup

## Description

Enable non-viewers to trigger **Run now** on any active or paused **Schedule**, launching a fresh **Workbench thread** on a dedicated scheduled branch, tracking its lifecycle in the **Schedule** detail panel's chronological **Run** timeline, supporting cancellation and thread-preserving deletion, and automatically cleaning up empty no-op worktrees when a **Run** finishes without changes.

## Acceptance criteria

- Clicking **Run now** (or calling the manual run endpoint) creates a **Run** (`triggerSource: "manual"`, audited with `triggeredByUserId`) and starts a fresh **Workbench thread** branched from the Schedule's configured base branch (defaulting to the primary repo's default branch) onto `concord/schedule-<slug>-<shortId>` using the Schedule's `workspace_bot` profile and optional model override.
- Firing fails closed (does not start a thread and surfaces a clear reason) if the workspace is archived or the Schedule's `workspace_bot` profile is disabled or missing.
- Any non-viewer can cancel an in-progress **Run** from the **Schedule** detail panel, transitioning the **Run** to `cancelled` and aborting the underlying **Workbench thread** turn.
- Deleting a **Schedule** preserves all historical **Workbench threads** created by its past **Runs** (clearing the schedule foreign key cleanly rather than deleting threads).
- The **Schedule** detail panel renders a chronological **Run** timeline showing each **Run**'s status, relative timestamp, duration, diff/PR badge or "No changes (cleaned)" indicator, and a direct **Open in Workbench** link to its **Workbench thread**.
- When a scheduled **Run** completes with no git diff relative to its base revision and no open PR, Concord automatically removes its git worktree and local branch, marks the **Run** as worktree-cleaned, and preserves both the **Run** record and the **Workbench thread** transcript.
- DB-backed HTTP integration tests verify manual **Run now** end-to-end (including branch naming, audit attribution, fail-closed checks, cancellation, no-op worktree cleanup, and thread preservation on Schedule deletion).

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/ai-schedules/issues/02-manual-run-workbench-timeline-cleanup.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
