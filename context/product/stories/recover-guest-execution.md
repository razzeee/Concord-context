---
concord_version: 1
id: recover-guest-execution
type: story
title: "Prove guest isolation and recover interrupted execution"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/runner.md
---

# Prove guest isolation and recover interrupted execution

## Description

Keep approved execution within its resource limits and preserve one outcome across runner failure.

## Acceptance criteria

- Reserve host storage before launch. Bound guest overhead, logs and retained captures. Verify the command limits independently of Pi and enforce the deadline outside the guest.
- Test isolation from host files, sockets, credentials, other workspaces and external networks on the deployed image.
- Interrupt dispatch, cancellation and cleanup. After restart reconcile the journal without recapture or a second launch. Preserve uncertain outcomes and quarantine resources until cleanup succeeds.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/51-recover-guest-execution.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
