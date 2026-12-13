---
concord_version: 1
id: use-date-fns-relative-timestamps
type: story
title: "Use `date-fns` for human-readable relative timestamps"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/navigation.md
---

# Use `date-fns` for human-readable relative timestamps

## Description

Adopt `date-fns` to format timestamps as scannable relative times (`"3m ago"`, `"2h ago"`, `"Yesterday"`) with the exact localized timestamp available on hover (`title` attribute / `<time dateTime={...}>`).

## Acceptance criteria

- Relative timestamps render consistently across Team Activity, Delivery, Analysis Sessions, and Workbench.
- Hovering any `<time>` element shows the full localized date and time.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/36-use-date-fns-relative-timestamps.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
