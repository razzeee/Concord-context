---
concord_version: 1
id: needs-attention-loop-workspace-surfacing
type: story
title: "Surface Needs attention across Schedules, Workbench, and Overview with non-viewer question replies"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/ai-schedules.md
  - type: depends-on
    target: manual-run-workbench-timeline-cleanup.md
---

# Surface Needs attention across Schedules, Workbench, and Overview with non-viewer question replies

## Description

Close the unattended human-in-the-loop workflow so parked questions, pending command approvals, failed Runs, and missed/auto-paused Schedules surface clearly across **Schedules**, the sidebar, **Workbench**, and Workspace **Overview**, and so any non-viewer who manages Schedules can answer parked agent questions while command execution approvals stay restricted to engineers and admins.

## Acceptance criteria

- When a scheduled **Workbench thread** parks on a `question` tool call or creates a `waiting_for_approval` command request, the linked **Run** transitions to `waiting_for_attention` with a clear reason (parked question vs pending command approval) and returns to `running` once answered or approved.
- Any non-viewer (`schedules.manage`) can answer a parked `question` on a scheduled **Workbench thread**, while command execution approvals (`reviews.manage`) and push/PR actions remain restricted to `admin` and `engineer`.
- The **Schedules** ledger pins a **Needs attention** group at the top whenever any **Schedule** has a `waiting_for_attention`, `failed`, or `missed` latest **Run** or is auto-paused, with direct action buttons (**Answer in Workbench**, **Review command**, **Run now**, or **Resume**).
- The **Build → Schedules** sidebar item displays a quiet count indicator when one or more **Schedules** need attention, and Workspace **Overview** shows a compact **Schedules** summary of items needing attention and upcoming runs.
- **Workbench** displays a **Scheduled** filter and pill on threads originated by a **Schedule**, with direct cross-links between the **Workbench thread** and its parent **Schedule**.
- DB-backed HTTP integration tests verify `waiting_for_attention` synchronization and the split RBAC boundary (product owner/designer can answer a parked question on a scheduled thread; viewer cannot; product owner/designer still cannot approve commands or push/PR).
- Playwright E2E tests verify the desktop and narrow-viewport **Schedules** flow: repo-missing empty state, creating/editing a Schedule with live next-3-runs preview, **Run now** and **Run** timeline, resolving a parked **Needs attention** question in **Workbench**, sidebar attention badge, Workspace Overview summary, Workbench **Scheduled** filter, `⌘K` entries, and `viewer` read-only mode.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/ai-schedules/issues/04-needs-attention-loop-workspace-surfacing.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
