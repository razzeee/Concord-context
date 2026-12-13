---
concord_version: 1
id: adopt-streamdown-and-remark-gfm
type: story
title: "Adopt `streamdown` and `remark-gfm` for Markdown & streaming AI output"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/navigation.md
---

# Adopt `streamdown` and `remark-gfm` for Markdown & streaming AI output

## Description

Adopt `streamdown` (with `remark-gfm`) for streaming assistant responses in the Workbench and GFM support in story/artifact Markdown, routing fenced code blocks into the existing Shiki-powered shadcn `CodeBlock`.

## Acceptance criteria

- Streaming assistant messages in Workbench render incomplete code fences, bold text, and tables smoothly without flicker.
- Fenced code blocks in assistant responses render using shadcn `CodeBlock` with syntax highlighting and copy button.
- GFM tables, strikethrough, and task lists render cleanly in stories, drafts, and Workbench replies.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/32-adopt-streamdown-and-remark-gfm.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
