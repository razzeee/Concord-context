---
concord_version: 1
id: metadata-changes
type: story
title: "Metadata changes"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
---

# Metadata changes

## Description

Let an authorized actor preview and confirm a single change to labels, reviewers, draft status or open state.

## Acceptance criteria

- Advertise support per forge. Show the exact change and bind confirmation to actor, repository, pull request, head and relevant metadata version.
- Reject stale or reused confirmations. Reconcile a lost response before another attempt. Count external writes in controlled provider tests.
- Offer a manual link and reason when the provider cannot check the preconditions. Keep merge decisions in Delivery.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/19-metadata-changes.md) records the tracker status as `ready-for-agent`.
