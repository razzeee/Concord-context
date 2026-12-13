---
concord_version: 1
id: workspace-isolation
type: story
title: "Workspace isolation"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: thread-import.md
  - type: depends-on
    target: shared-tasks.md
---

# Workspace isolation

## Description

Verify access and shared activity in staging with different participants across web and ACP.

## Acceptance criteria

- Compare allowed operations and denials. Capture conflicting settings edits, child results and revocation during a call.
- Verify that the second workspace cannot read the thread, imported evidence or results.
- Record the candidate revision, environment, enabled capabilities, sanitized evidence and outcome. Leave missing access or approvals open with the reason. Use live observations for each claim.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/21-workspace-isolation.md) records the tracker status as `ready-for-agent`.
