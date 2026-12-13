---
concord_version: 1
id: syntax-highlight-diff-sidebar-code
type: story
title: "Style code inside the diff sidebar with proper code typography and syntax highlighting"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/review.md
---

# Style code inside the diff sidebar with proper code typography and syntax highlighting

## Description

Render diff lines inside the Diff sidebar with proper code typography and language-aware syntax highlighting (via Shiki / `useHighlightedCode` or `@pierre/diffs` per [33-upgrade-diff-viewer-with-pierre-diffs.md](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/33-upgrade-diff-viewer-with-pierre-diffs.md)), inferring language from each file's extension while keeping added/removed line tints and markers crisp.

## Acceptance criteria

- Code inside the Workbench Diff sidebar is syntax-highlighted per file language and styled cleanly as code.
- Added (`+`), removed (`−`), and context lines remain clearly distinguishable in both light and dark themes.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/39-syntax-highlight-diff-sidebar-code.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
