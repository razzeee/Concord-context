---
concord_version: 1
id: shared-waits
type: story
title: "Verify shared waits and cancellation"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Verify shared waits and cancellation

## Description

Participants can follow several delegated tasks in one Workbench thread and cancel a wait without stopping the child thread.

## Acceptance criteria

- Two participants see each wait's owner, reason, deadline, status and authorized result link.
- Finish children out of order and pause one for a Structured question. Verify that each result and question points to the correct child.
- Cancel a wait from one participant's session. Both sessions show the cancellation, the child continues and a late result cannot resume the cancelled wait.
- Reopen the parent thread and verify the outcomes and cancellation actor on desktop and narrow screens.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/09-shared-waits.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
