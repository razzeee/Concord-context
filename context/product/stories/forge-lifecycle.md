---
concord_version: 1
id: forge-lifecycle
type: story
title: "Forge lifecycle"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: pr-stacks-and-guides.md
  - type: depends-on
    target: lifecycle-watches.md
  - type: depends-on
    target: published-reviews.md
---

# Forge lifecycle

## Description

Verify watches, guide freshness and confirmed writes on each supported forge.

## Acceptance criteria

- Record a late review after green CI, a changed head, a stale guide and a rejected stale write.
- Confirm a reply and verify one external effect. Record terminal closure and explicit unavailable outcomes with manual links for unsupported operations.
- Record the candidate revision, environment, enabled capabilities, sanitized evidence and outcome. Leave missing access or approvals open with the reason. Use live observations for each claim.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/24-forge-lifecycle.md) records the tracker status as `ready-for-agent`.
