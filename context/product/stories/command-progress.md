---
concord_version: 1
id: command-progress
type: story
title: "Command progress"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: revocation-check.md
---

# Command progress

## Description

Let participants reconnect to an approved command, inspect its outcome or cancel a wait independently of the command.

## Acceptance criteria

- Show the operation identity, evidence, current state and cancellation actor. Distinguish cancelling the wait from cancelling its target.
- Reconcile both runner journals and restore waits only with the execution journal. Report unavailable pinned QEMU/KVM prerequisites, missing journals and uncertain launches.
- Test disconnect, cancellation and restart with controlled runner outcomes. Prove an uncertain launch cannot trigger a second request.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/12-command-progress.md) records the tracker status as `ready-for-agent`.
