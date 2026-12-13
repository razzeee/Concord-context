---
concord_version: 1
id: event-recovery
type: story
title: "Event recovery"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: webhook-delivery.md
  - type: depends-on
    target: milestone-feed.md
---

# Event recovery

## Description

Verify signed delivery and subscriber recovery across a staging worker restart.

## Acceptance criteria

- Deliver the same event twice and restart during processing. Record one Run, one terminal outcome and rejected deliveries.
- Resume the feed, check for duplicates and verify delivery stops after revocation.
- Record the candidate revision, environment, enabled capabilities, sanitized evidence and outcome. Leave missing access or approvals open with the reason. Use live observations for each claim.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/23-event-recovery.md) records the tracker status as `ready-for-agent`.
