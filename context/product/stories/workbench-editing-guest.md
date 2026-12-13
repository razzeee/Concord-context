---
concord_version: 1
id: workbench-editing-guest
type: story
title: "Open a Workbench thread in a pinned editing guest"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/runner.md
---

# Open a Workbench thread in a pinned editing guest

## Description

Give collaborators the same isolated working copy for the lifetime of a Workbench thread.

## Acceptance criteria

- Boot a verified guest image with the pinned base. Keep journals and credentials outside the guest.
- Route skill discovery, direct tools, codemode and child conversations through the thread's scoped Pi environment. Require Concord policy for commands from every entry point.
- Verify concurrent edits, diff, fork, reload and publication against the same files. Refuse local fallback and cross-thread access after guest loss.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/49-workbench-editing-guest.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
