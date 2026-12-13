---
concord_version: 1
id: add-command-palette-cmdk
type: story
title: "Add global `⌘K` command palette (`cmdk` + shadcn `Command` & `Kbd`)"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/navigation.md
---

# Add global `⌘K` command palette (`cmdk` + shadcn `Command` & `Kbd`)

## Description

Add a T3 Code–style global `⌘K` / `Ctrl+K` command palette built with shadcn `Command` (`cmdk`) and `Kbd` for instant keyboard navigation and quick actions.

## Acceptance criteria

- Pressing `⌘K` (macOS) or `Ctrl+K` (Linux/Windows) opens the command palette from any authenticated route.
- Selecting any item navigates immediately and closes the palette.
- Keyboard navigation (arrows, Enter, Escape) works cleanly in both light and dark modes.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/34-add-command-palette-cmdk.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
