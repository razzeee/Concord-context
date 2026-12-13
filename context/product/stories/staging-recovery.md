---
concord_version: 1
id: staging-recovery
type: story
title: "Rehearse upgrade, restore and rollback"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Rehearse upgrade, restore and rollback

## Description

An operator can upgrade a representative staging workspace, recover an interrupted deployment and roll back without losing conversations or repeating external actions.

## Acceptance criteria

- Seed existing threads, parked calls, Schedules, pending forge writes and artifacts. Record their identities and remote counts before upgrading.
- Rehearse pausing workers and restoring PostgreSQL, execution journals, Git revisions and artifact storage to a consistent recovery point.
- Reconcile outstanding writes before resuming workers. Verify one outcome per parked call and scheduled occurrence, accessible artifacts and no duplicate remote actions.
- Rehearse rollback and document the commands, decision points, observed results and recovery steps for operators.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/17-staging-recovery.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
