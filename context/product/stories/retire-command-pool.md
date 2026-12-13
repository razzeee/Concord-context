---
concord_version: 1
id: retire-command-pool
type: story
title: "Retire the Podman and XFS command pool"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/runner.md
---

# Retire the Podman and XFS command pool

## Description

Enable approved commands on a fresh KVM host without Podman or a dedicated quota filesystem.

## Acceptance criteria

- Prove fresh installation and upgrade. Refuse cutover with unresolved operations. Preserve historical receipts and replay protection across restore.
- Remove the superseded executor and host checks. Update installation, recovery, release notes and agent instructions.
- Run the [Issue #14](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/14-approve-execute-isolated-command.md) acceptance cases on the new default and verify that missing prerequisites disable execution.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/53-retire-command-pool.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
