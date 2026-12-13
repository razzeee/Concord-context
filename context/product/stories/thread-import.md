---
concord_version: 1
id: thread-import
type: story
title: "Thread import"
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

# Thread import

## Description

Let participants preview selected messages and findings from a related Workbench thread and import an attributed summary.

## Acceptance criteria

- Limit selection to the same workspace. Exclude private inputs, command grants, parked calls and inaccessible attachments.
- Recheck source revisions, selection digest and target audience access at import. Reject stale previews and revoked access.
- Test retry after a lost response. Append one summary with protected source links without splicing journals or changing files.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/11-thread-import.md) records the tracker status as `ready-for-agent`.
