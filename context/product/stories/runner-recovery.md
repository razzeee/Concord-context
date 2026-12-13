---
concord_version: 1
id: runner-recovery
type: story
title: "Runner recovery"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: command-progress.md
---

# Runner recovery

## Description

Verify that a participant can follow an approved command through a restart without launching another guest.

## Acceptance criteria

- Reconnect during execution, cancel the wait and reconcile both journals after restart.
- Record the operation identity, terminal status and evidence of one fresh guest launch.
- Record the candidate revision, environment, enabled capabilities, sanitized evidence and outcome. Leave missing access or approvals open with the reason. Use live observations for each claim.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/25-runner-recovery.md) records the tracker status as `ready-for-agent`.
