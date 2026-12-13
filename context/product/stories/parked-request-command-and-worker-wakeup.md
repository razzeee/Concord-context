---
concord_version: 1
id: parked-request-command-and-worker-wakeup
type: story
title: "Park `request_command` durably on a signal with cancel cleanup and worker wake-up"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/pi-durable-upgrades.md
  - type: depends-on
    target: sqlite-workbench-storage.md
---

# Park `request_command` durably on a signal with cancel cleanup and worker wake-up

## Description

Make `request_command` in Supervised Workbench threads park durably on a `pi-durable` signal until the command is denied or finishes executing in the sandboxed runner, feeding the command's real output straight back into the paused agent turn across restarts, and cancelling the underlying command request if the user aborts the thread.

## Acceptance criteria

- `request_command` memoizes an idempotency key (`api.memo`) before creating the Concord command request, so a crash before parking does not create duplicate command requests.
- After creating the command request (linking Workbench thread ID and `pi-durable` `taskId`), `request_command` publishes tool `details` and parks indefinitely (`{ kind: "sleep", signals: [commandResultSignal.key("result")], checkpoint: { commandId } }`, no `until` deadline).
- Aborting a Workbench thread while `request_command` is parked invokes `cancel()`, which cancels the underlying command request in Concord (removing it from the approval queue or stopping in-flight execution).
- Denying or cancelling a Workbench command in `apps/api` immediately delivers the terminal signal to the parked task so the agent turn resumes with the denial/cancellation outcome.
- When `apps/worker` finishes executing an approved Workbench command (completed, failed, or timed out), it notifies `apps/api` via an authenticated internal endpoint (preserving `apps/api` as the single writer of Workbench SQLite storage), and `apps/api` delivers the signal to wake the parked task.
- If `apps/api` was down when the command reached a terminal state, waking or reopening the Workbench thread reconciles against the stored command request row and returns the terminal result instead of remaining parked forever.
- Session, API/worker integration, and E2E tests verify approval→execution→automatic turn resume, denial→resume, thread abort→command cancellation, and reopen reconciliation after an outage.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/pi-durable-upgrades/issues/07-parked-request-command-and-worker-wakeup.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
