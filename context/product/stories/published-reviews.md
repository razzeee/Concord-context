---
concord_version: 1
id: published-reviews
type: story
title: "Published reviews"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: metadata-changes.md
---

# Published reviews

## Description

Let reviewers preview and separately confirm a reply, line review, resolution, reopening or review submission on the forge.

## Acceptance criteria

- Bind each confirmation to the authorized actor, exact action, target, current head and relevant comment version. Reject changed heads and edited comments.
- Distinguish a published review from an internal PR code-review finding. Recording a finding never posts approval or merges a change.
- Test interrupted writes and replay against controlled forge adapters. Reconcile before retry and offer manual links when required checks are unsupported.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/20-published-reviews.md) records the tracker status as `ready-for-agent`.
