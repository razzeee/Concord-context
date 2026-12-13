---
concord_version: 1
id: wait-recovery
type: story
title: "Recover waits after interruptions"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Recover waits after interruptions

## Description

A returning participant gets one outcome for a completed wait even when a signal arrives early, repeats or goes missing during a restart.

## Acceptance criteria

- Exercise an event before parking, duplicate events, a missed notification and a worker restart during delivery. Verify one result in the recovered thread.
- Recover the parked call from its execution journal and reconcile outstanding subscriptions and retries from PostgreSQL.
- Recheck access, cancellation and the expected head revision before delivery. Suppress stale or unauthorized results.
- Remove a journal from a disposable copy. Verify a visible recovery error without starting a replacement conversation, then restore it and deliver once.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/10-wait-recovery.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
