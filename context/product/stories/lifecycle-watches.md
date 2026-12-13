---
concord_version: 1
id: lifecycle-watches
type: story
title: "Lifecycle watches"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
---

# Lifecycle watches

## Description

Let a participant choose whether to stop after checks or follow a pull request until closure. Preserve the existing default.

## Acceptance criteria

- Notify once for new comments, conflicts, review decisions and head changes. Keep lifecycle watches active after green checks and later notifications.
- Reconcile missed changes after restart. Test duplicate events, late reviews and terminal reasons for merge, closure, cancellation, expiry and access loss.
- Verify that cancelling a watch leaves the pull request untouched and passing checks never authorizes a merge.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/18-lifecycle-watches.md) records the tracker status as `ready-for-agent`.
