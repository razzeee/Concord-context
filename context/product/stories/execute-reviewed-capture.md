---
concord_version: 1
id: execute-reviewed-capture
type: story
title: "Run a reviewed capture in a fresh guest"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/runner.md
---

# Run a reviewed capture in a fresh guest

## Description

Run exactly the files and arguments the reviewer approved, even when the author continues editing.

## Acceptance criteria

- Freeze a consistent capture outside the editing guest at request time. Bind the review to the actor, thread, pinned base, capture, diff and argument list.
- Exercise allowed, denied and approval-required commands through Workbench. Reject stale or reused authority before starting a command.
- Restore the retained bytes in a fresh guest and pass the approved argument list unchanged. Verify the signed receipt, output and changed files against the review.
- Run a Bash script on the host against the running Workbench API with `curl` and two authenticated collaborators. Submit a command, change the file after capture, approve the original request and fetch the result. Check that the command read the captured bytes and received arguments with spaces and shell metacharacters literally. Verify the receipt and diff outside the guest. Repeat with a denied request and confirm no command ran.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/50-execute-reviewed-capture.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
