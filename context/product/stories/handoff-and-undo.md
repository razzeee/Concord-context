---
concord_version: 1
id: handoff-and-undo
type: story
title: "Verify handoff and undo under contention"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Verify handoff and undo under contention

## Description

An engineer can import exactly the changes reviewed between two Workbench threads and undo the import without losing another participant's edits.

## Acceptance criteria

- Change the source, target, repository generation, base revision or selected content after preview. Verify that applying a stale selection stops before writing.
- Exercise ignored files and synthetic credentials. Verify that rejected content cannot enter the handoff or its retained evidence.
- Import and undo a valid selection. Compare both worktrees and indexes, including unrelated changes. Refuse an undo that would overwrite a later edit.
- Interrupt audit recording and verify either complete rollback or a visible recovery action that identifies the affected handoff.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/14-handoff-and-undo.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
