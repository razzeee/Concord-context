---
concord_version: 1
id: ai-schedules
type: feature
title: "Scheduled Workbench runs"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: implements
    target: ../requirements/attribution.md
---

# Scheduled Workbench runs

A member can schedule recurring work and return to runs that need a decision.

## Historical scope

- [Create, view, and manage workspace Schedules](../stories/create-view-manage-schedules.md)
- [Run a Schedule on demand in a Workbench thread with Run history and no-op cleanup](../stories/manual-run-workbench-timeline-cleanup.md)
- [Run due Schedules automatically with overlap skipping, downtime recovery, and 3-failure auto-pause](../stories/automatic-ticking-overlap-downtime-autopause.md)
- [Surface Needs attention across Schedules, Workbench, and Overview with non-viewer question replies](../stories/needs-attention-loop-workspace-surfacing.md)
