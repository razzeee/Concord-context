---
concord_version: 1
id: audit-and-remove-loose-ends
type: story
title: "Audit codebase for loose ends and clean them up"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/operations.md
---

# Audit codebase for loose ends and clean them up

## Description

Audit the frontend (`apps/web`), API (`apps/api`), worker (`apps/worker`), and shared packages for loose ends and remove dead code, broken links, unused exports, and leftover UI chrome.

## Acceptance criteria

- Zero unused components, helpers, or dead UI routes remain in `apps/web/src/`.
- User-facing copy and terminology are consistent across all pages.
- Typechecks, builds, and tests pass cleanly.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/41-audit-and-remove-loose-ends.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
