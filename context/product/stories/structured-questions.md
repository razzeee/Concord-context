---
concord_version: 1
id: structured-questions
type: story
title: "Structured questions"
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

# Structured questions

## Description

Let an initiating participant authorize the parent agent to answer a bounded factual Structured question for one child.

## Acceptance criteria

- Keep questions human-only by default. Require cited participant evidence. Leave insufficient evidence, private input, permissions, acceptance, publication and merge decisions for eligible people.
- Record the parent agent, initiating participant and source separately. Show the first authorized answer to all participants.
- Race two answers in a shared thread. Restore the parked call and answer from the execution journal. Report a missing journal as a blocker.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/10-structured-questions.md) records the tracker status as `ready-for-agent`.
