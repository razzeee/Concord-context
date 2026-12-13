---
concord_version: 1
id: upgrade-diff-viewer-with-pierre-diffs
type: story
title: "Upgrade diff viewer with `@pierre/diffs`"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/review.md
---

# Upgrade diff viewer with `@pierre/diffs`

## Description

Replace the custom diff parser/renderer with `@pierre/diffs` (built on Shiki, which is already in `@concord/web`) to provide syntax-highlighted unified and side-by-side diffs with intra-line highlights and expandable context.

## Acceptance criteria

- Workbench Diff Sheet supports both Unified and Side-by-side (Split) views with syntax highlighting and intra-line word diff highlights.
- Clicking a file in `ChangedFilesTree` focuses that file's diff cleanly.
- Light and dark themes match Concord's semantic theme tokens cleanly.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/33-upgrade-diff-viewer-with-pierre-diffs.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
