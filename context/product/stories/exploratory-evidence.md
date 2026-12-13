---
concord_version: 1
id: exploratory-evidence
type: story
title: "Share exploratory evidence"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
  - type: depends-on
    target: isolated-preview.md
---

# Share exploratory evidence

## Description

A tester can share screenshots and short recordings from exploratory previews so a teammate can compare a defect with its fix.

## Acceptance criteria

- Identify the capture, revision, viewport, theme and author for each item. Label it as exploratory evidence wherever it appears.
- Bound recording duration and size. Stop recording when the session closes and clean up incomplete output.
- Capture a defect and its fix on separate revisions. Verify that authorized teammates can reopen both items and revoked viewers cannot.
- Confirm that exploratory evidence cannot satisfy a Story criterion. A separately confirmed Browser check retains its own evidence.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/08-exploratory-evidence.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
