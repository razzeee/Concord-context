---
concord_version: 1
id: structured-results
type: story
title: "Structured results"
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

# Structured results

## Description

Let a caller request a bounded JSON result for a child or Run and see the accepted result.

## Acceptance criteria

- Reject remote references, unsupported features and excessive schemas before launch. Preserve text results without a schema.
- Validate against the original schema. Return field errors without completing the task and accept a corrected submission.
- Test concurrent submissions and restart recovery. Accept one final result per invocation and return the same outcome on identical retries.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/09-structured-results.md) records the tracker status as `ready-for-agent`.
