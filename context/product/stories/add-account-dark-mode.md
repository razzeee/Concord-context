---
concord_version: 1
id: add-account-dark-mode
type: story
title: "Add account-level dark mode"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/navigation.md
  - type: depends-on
    target: enforce-workspace-roles-capabilities.md
---

# Add account-level dark mode

## Description

Let Concord follow the operating-system color scheme by default while allowing each user to persist a Light, Dark, or System preference across browsers and devices.

## Acceptance criteria

- Every user has an account-level theme preference with the values `system`, `light`, and `dark`; existing and new users default to `system`.
- A signed-in user can change the preference from the Concord interface, and the API returns the effective preference without permitting one user to change another user's setting.
- The selected theme applies before authenticated application content renders and does not flash the wrong theme during navigation, reload, sign-in, or sign-out.
- `system` responds to `prefers-color-scheme` changes without a reload, while explicit Light and Dark choices remain stable.
- Concord's semantic colors, controls, focus states, status indicators, rendered artifacts, diffs, and code surfaces remain readable and meet WCAG AA contrast in both themes.
- The theme control works on desktop and mobile and exposes its current state and choices to assistive technology.
- Tests cover preference authorization and persistence, system changes, explicit overrides, first render, both authenticated and signed-out screens, and representative desktop and mobile visual states.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/10-add-account-dark-mode.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
