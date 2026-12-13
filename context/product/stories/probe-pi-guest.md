---
concord_version: 1
id: probe-pi-guest
type: story
title: "Exercise Pi in a disposable guest"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/runner.md
---

# Exercise Pi in a disposable guest

## Description

Give a developer with KVM access a repeatable way to test [Issue #14](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/14-approve-execute-isolated-command.md) without provisioning XFS.

## Acceptance criteria

- Boot a disposable guest without host shares or a network adapter. Connect Pi over a private serial port as a non-root user.
- Verify file edits, literal command arguments, a diff and a read-only base.
- Observe CPU throttling, memory and task denials, disk exhaustion beyond 512 MiB and a command timeout.
- Verify guest exit, reject reconnection and remove the disposable files.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/48-probe-pi-guest.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
