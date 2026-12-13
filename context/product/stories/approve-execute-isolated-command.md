---
concord_version: 1
id: approve-execute-isolated-command
type: story
title: "Approve and execute an isolated command"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/runner.md
  - type: depends-on
    target: run-fake-agent-session.md
---

# Approve and execute an isolated command

## Description

Run Workbench file and command tools through Pi's `RemoteExecutionEnv` in an isolated workspace. Bind commands to Concord's policy decision, obtain any required human approval, and expose the complete result and audit trail.

## Acceptance criteria

- Policy classifies a requested command as allowed, denied, or approval-required before the runner receives it.
- A reviewer can approve or deny an approval-required command, and stale or reused approval records are rejected.
- The runner accepts only authenticated internal requests that match shared contracts and recorded policy decisions.
- Execution uses pinned read-only base checkouts, writable isolated worktrees, no network, and CPU, memory, process, disk, and time limits.
- Output, exit status, changed files, cancellation, timeout, cleanup, and failure remain visible and audited.
- Isolation tests prove no host Docker socket, host workspace mutation, production credentials, or cross-workspace files are accessible.
- Run a Workbench conversation against its pinned remote workspace. Skill discovery, direct tools, codemode and child conversations must use the same scoped environment. Verify diff, fork, reload and publication against those same files.
- Route command requests from these entry points through Concord's policy and review. Submit the approved executable and argument vector unchanged to Pi. A free-form shell string is not an approved argument vector.
- Freeze the thread's uncommitted workspace when the command is requested. Retain the capture outside the writable guest, show the reviewer its diff against the pinned base, and bind the one-use decision to the thread, exact command, base, captured bytes and diff. Restore those bytes in a fresh execution workspace. Later edits require a new request to execute against them; never recapture the live tree during approval, restart or dispatch.
- Exercise approval, denial, cancellation and restart through the real conversation and reviewer controls. Verify a replay cannot run the command twice and that loss of the environment cannot trigger a local fallback.
- Verify the limits and isolation above on the replacement backend, then retire the superseded executor and its deployment requirements.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/14-approve-execute-isolated-command.md) records the tracker status as `ready-for-agent`.
