---
concord_version: 1
id: resolve-stale-drafts-conflicts
type: story
title: "Resolve stale drafts and conflicts"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/context.md
  - type: depends-on
    target: create-publish-context-drafts.md
---

# Resolve stale drafts and conflicts

## Description

Prevent a draft from silently overwriting newer context. When its base revision becomes stale, let the contributor rebase, resolve conflicts explicitly, or abandon the draft.

## Acceptance criteria

- Publication compares the draft's base revision with the current permitted target revision and blocks mismatches.
- The UI explains which source changed and preserves the contributor's draft content.
- A conflict-free rebase updates the base revision and diff without publishing automatically.
- Conflicting Markdown and front matter are presented for explicit resolution, followed by full artifact validation.
- Abandoning a draft records the decision without modifying Git.
- Concurrent-edit tests cover clean rebases, content conflicts, relationship conflicts, deleted artifacts, and repeated publication attempts.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/06-resolve-stale-drafts-conflicts.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
