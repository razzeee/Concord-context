---
concord_version: 1
id: operate-failed-jobs-sessions
type: story
title: "Operate failed jobs and interrupted sessions"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/operations.md
  - type: depends-on
    target: run-pi-durable-pinned-repositories.md
  - type: depends-on
    target: connect-synchronize-penpot.md
---

# Operate failed jobs and interrupted sessions

## Description

Give administrators a safe way to inspect and operate failed jobs and interrupted sessions while preserving partial evidence and refusing unsafe continuation from mixed state.

## Acceptance criteria

- Administrators can inspect job attempts, checkpoints, errors, related audit events, source revisions, and retained partial output.
- Recoverable work resumes from its pinned inputs and last durable checkpoint without duplicate external effects.
- Unsafe work restarts as a new session from recorded inputs and leaves the failed session unchanged.
- Administrators can cancel queued or running work and can redrive eligible failed jobs with an auditable reason.
- Retention and cleanup policies remove expired containers, worktrees, logs, events, and objects without deleting referenced evidence.
- Tests cover process interruption, worker restart, exhausted retries, duplicate dispatch, cancellation races, stale inputs, cleanup failure, and storage checksum mismatch.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/22-operate-failed-jobs-sessions.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
