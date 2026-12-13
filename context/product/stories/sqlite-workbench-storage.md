---
concord_version: 1
id: sqlite-workbench-storage
type: story
title: "Switch Workbench thread storage to SQLite (`openNodeSqliteStorage`)"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/pi-durable-upgrades.md
  - type: depends-on
    target: upgrade-pi-durable-and-pi-images.md
---

# Switch Workbench thread storage to SQLite (`openNodeSqliteStorage`)

## Description

Replace JSONL storage (`openNodeJsonlStorage`) with per-thread SQLite storage (`openNodeSqliteStorage`) for interactive Workbench threads, so long threads have bounded server memory, read-only lookups work against SQLite, and forking a Workbench thread copies a consistent SQLite database without WAL corruption.

## Acceptance criteria

- Opening an interactive Workbench thread uses `openNodeSqliteStorage` under the thread's storage directory (no JSONL dual-read or migration path).
- Read-only inspection paths (`readInteractivePendingQuestions`, `getEntryImage`, and thread live-status fallback) read from the thread's SQLite storage cleanly without mutating or corrupting active databases.
- Forking a Workbench thread produces a consistent SQLite copy (flushing/checkpointing or cleanly closing an open parent handle before copying) so the forked thread opens and continues independently without SQLite/WAL errors.
- Removing a Workbench thread cleans up its SQLite files (including any WAL/SHM sidecars).
- Interactive session tests and Workbench fork/lifecycle integration tests pass against real SQLite storage.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/pi-durable-upgrades/issues/02-sqlite-workbench-storage.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
