---
concord_version: 1
id: code-intelligence
type: story
title: "Code intelligence"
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

# Code intelligence

## Description

Let an agent request definitions, references and diagnostics for the selected repository and revision through an approved read-only service.

## Acceptance criteria

- Show the repository and revision with each result. Reject mismatched indexes and report stale or unavailable data.
- Test a matching revision, a stale index and denied access. Clearly label existing code search as a fallback. Never launch a language server on the application host.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/08-code-intelligence.md) records the tracker status as `ready-for-agent`.
