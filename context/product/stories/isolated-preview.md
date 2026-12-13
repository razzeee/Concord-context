---
concord_version: 1
id: isolated-preview
type: story
title: "Open an isolated exploratory preview"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Open an isolated exploratory preview

## Description

An engineer can open a disposable browser for a pinned capture of uncommitted changes without selecting a Story criterion.

## Acceptance criteria

- Show the capture identity, revision and expiry. Use an isolated synthetic account and restrict navigation to the preview.
- Start only in a fresh QEMU/KVM guest on the dedicated non-root runner. Deny startup if the runner cannot verify the pinned image or preallocate fixed-size guest disks.
- Enforce session duration and step limits. Close the browser and release resources on cancellation, expiry, disconnect, error or revision change.
- Verify on the runner that a closed session cannot resume and that a new capture opens separately. Neither session creates a Browser check.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/06-isolated-preview.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
