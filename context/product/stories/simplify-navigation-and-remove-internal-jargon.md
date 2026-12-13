---
concord_version: 1
id: simplify-navigation-and-remove-internal-jargon
type: story
title: "Simplify workspace navigation and remove internal jargon"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/navigation.md
---

# Simplify workspace navigation and remove internal jargon

## Description

Streamline sidebar navigation so each role sees only the destinations relevant to their permissions, using plain user vocabulary while keeping deep views accessible via contextual links and the `⌘K` command palette.

## Acceptance criteria

- A `product_contributor`, `designer`, `engineer`, `reviewer`, and `viewer` each see a clean, role-appropriate sidebar without dead or forbidden links.
- All existing deep routes (`/sessions/:sessionId`, `/artifacts`, `/artifact`) continue to work via direct links and `⌘K`.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/46-simplify-navigation-and-remove-internal-jargon.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
