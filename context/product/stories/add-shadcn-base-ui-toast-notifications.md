---
concord_version: 1
id: add-shadcn-base-ui-toast-notifications
type: story
title: "Add shadcn Base UI `Toast` notifications for mutation feedback"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/navigation.md
---

# Add shadcn Base UI `Toast` notifications for mutation feedback

## Description

Install shadcn's Base UI `toast` component (already backed by `@base-ui/react`) and use it for consistent, non-blocking feedback across mutations and clipboard actions.

## Acceptance criteria

- Saving, pushing PRs, merging PRs, copying credentials, and updating account settings emit clean, auto-dismissing toasts without shifting layout.
- Errors remain actionable and readable in both light and dark themes.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/35-add-shadcn-base-ui-toast-notifications.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
