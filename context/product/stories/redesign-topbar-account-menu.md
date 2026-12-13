---
concord_version: 1
id: redesign-topbar-account-menu
type: story
title: "Redesign top bar user/account menu with shadcn `DropdownMenu`"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/navigation.md
---

# Redesign top bar user/account menu with shadcn `DropdownMenu`

## Description

Replace the separate user button + `Sign out` button in the top bar with a clean shadcn `DropdownMenu` account menu (referencing shadcn/ui's `DropdownMenu` / `Avatar` / sidebar user-menu patterns) where **Account settings** (avatar & appearance) and **Sign out** live as sub-items inside the dropdown.

## Acceptance criteria

- Top bar shows a single clean user menu trigger instead of separate settings + sign-out buttons.
- Clicking the user trigger opens a shadcn `DropdownMenu` with user info, **Account settings**, and **Sign out**.
- Keyboard navigation and focus management work cleanly in both light and dark modes.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/40-redesign-topbar-account-menu.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
