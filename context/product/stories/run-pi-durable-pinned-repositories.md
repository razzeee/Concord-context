---
concord_version: 1
id: run-pi-durable-pinned-repositories
type: story
title: "Run Pi Durable against pinned repositories"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/runner.md
  - type: depends-on
    target: publish-forgejo-context-review.md
  - type: depends-on
    target: control-network-secret-access.md
---

# Run Pi Durable against pinned repositories

## Description

Let a user run real Pi Durable against isolated context and application worktrees, review its conversation and changes, and open a human-reviewed Forgejo pull request with reproducible evidence.

## Acceptance criteria

- The Pi Durable adapter receives an explicit snapshot of pinned context, code, connector evidence, capabilities, policy, and the originating task.
- The UI streams conversation, commands, approvals, changed files, diffs, tests, findings, evidence, and uncertainty from durable events.
- Pi Durable edits only its isolated branch and worktree and cannot merge or deploy changes.
- A completed session records model and provider, input revisions, timestamps, outputs, tests, commits, and audit events.
- A user can open one Forgejo pull request from the session, and a human must approve it before merge.
- Tests run the deterministic adapter first, then the installed executable, including stale inputs, interruption, restart, retry, and failed tests.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/16-run-pi-durable-pinned-repositories.md) records the tracker status as `ready-for-agent`.
