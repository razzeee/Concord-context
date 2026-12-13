---
concord_version: 1
id: tool-search-and-parked-subagent
type: story
title: "Defer `concord-mcp` tools behind `tool_search` and park `subagent` on `SubmissionSettled`"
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

# Defer `concord-mcp` tools behind `tool_search` and park `subagent` on `SubmissionSettled`

## Description

Reduce per-turn tool schema overhead by deferring all `concord-mcp` tools behind `pi-durable`'s `tool_search` extension while keeping them directly callable in `codemode`, and make `subagent` park durably on `SubmissionSettled` so delegated subagent runs survive server restarts without holding an in-memory wait.

## Acceptance criteria

- Every tool registered by the `concord-mcp` extension is marked `deferred: true`, and `createToolSearchExtension()` from `@earendil-works/pi-durable/tool-search` is installed in interactive Workbench sessions.
- Core coding tools (`read`, `write`, `edit`, `grep`, `find`, `ls`, `bash` or `request_command`), `workspace_context`, `skill`, `question`, `codemode`, `subagent`, and `tool_search` remain eager.
- `concord-mcp` tools are discoverable and loadable by the model via `tool_search` and remain directly callable inside `codemode` scripts under the `concord` namespace without requiring `tool_search` first.
- The `subagent` tool submits to its child conversation with `notify: { taskId: api.taskId, key: "answered" }` and parks with `{ kind: "sleep", signals: [SubmissionSettled.key("answered")] }` instead of awaiting `sub.wait()`.
- On wake (including after closing and reopening the SQLite `Harness`), `subagent` reads `SubmissionSettled` and returns the child's final assistant response or error status cleanly without duplicating the child submission.
- Session tests verify `tool_search` discovery, `codemode` direct invocation of deferred `concord-mcp` tools, and `subagent` survival across close/reopen.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/pi-durable-upgrades/issues/06-tool-search-and-parked-subagent.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
