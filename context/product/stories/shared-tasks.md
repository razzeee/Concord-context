---
concord_version: 1
id: shared-tasks
type: story
title: "Shared tasks"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: structured-results.md
  - type: depends-on
    target: structured-questions.md
  - type: depends-on
    target: command-progress.md
---

# Shared tasks

## Description

Show participants which children, commands, watches and Runs still need attention before a parent reports completion.

## Acceptance criteria

- Use existing identities. Show owner, current state, last update and authorized evidence links. Distinguish running, waiting for input, blocked and completed work.
- Show attributed answers and cancellations live and after reconnect. Require the parent to report unresolved work before claiming completion.
- Test concurrent participants, permission loss and restart with missing journals. Verify desktop and narrow layouts, keyboard access and reduced motion.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/13-shared-tasks.md) records the tracker status as `ready-for-agent`.
