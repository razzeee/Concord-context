---
concord_version: 1
id: external-evidence
type: story
title: "External evidence"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: code-intelligence.md
---

# External evidence

## Description

Verify citations and revocation through deployment egress with live services.

## Acceptance criteria

- Record approved outbound fields, a cited answer, a denied destination, credential rotation and a disabled operation. Inspect redacted service and Concord logs.
- If code intelligence is available, check a known revision and a mismatched index.
- Record the candidate revision, environment, enabled capabilities, sanitized evidence and outcome. Leave missing access or approvals open with the reason. Use live observations for each claim.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/22-external-evidence.md) records the tracker status as `ready-for-agent`.
