---
name: Concord
colors:
  background: "#f8f9fb"
  foreground: "#0f172a"
  card: "#ffffff"
  primary: "#1d4ed8"
  primary-foreground: "#ffffff"
  secondary: "#eef1f6"
  secondary-foreground: "#1e293b"
  muted-foreground: "#526075"
  dark:
    background: "#0e1116"
    foreground: "#eef2f7"
    card: "#151a22"
    primary: "#60a5fa"
    primary-foreground: "#0a101d"
    secondary: "#1d2430"
    secondary-foreground: "#e2e8f0"
    muted-foreground: "#94a3b8"
typography:
  heading:
    fontFamily: Schibsted Grotesk
    fontSize: 1.25rem
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: -0.025em
  body:
    fontFamily: Schibsted Grotesk
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.43
  button:
    fontFamily: Schibsted Grotesk
    fontSize: 0.875rem
    fontWeight: 600
    lineHeight: 1.43
  code:
    fontFamily: IBM Plex Mono
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.6
spacing:
  unit: 0.25rem
  sm: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
rounded:
  control: 5px
  card: 0.4rem
  popover: 0.5rem
motion:
  copy-check:
    duration: 320ms
    timingFunction: ease-out
  publication-check:
    duration: 600ms
    timingFunction: ease-in-out
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.foreground}"
  page-dark:
    backgroundColor: "{colors.dark.background}"
    textColor: "{colors.dark.foreground}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.primary-foreground}"
    typography: "{typography.button}"
    height: 2rem
    rounded: "{rounded.control}"
  button-primary-dark:
    backgroundColor: "{colors.dark.primary}"
    textColor: "{colors.dark.primary-foreground}"
    typography: "{typography.button}"
    height: 2rem
    rounded: "{rounded.control}"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.secondary-foreground}"
  button-secondary-dark:
    backgroundColor: "{colors.dark.secondary}"
    textColor: "{colors.dark.secondary-foreground}"
  card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.foreground}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  card-dark:
    backgroundColor: "{colors.dark.card}"
    textColor: "{colors.dark.foreground}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  metadata:
    textColor: "{colors.muted-foreground}"
  metadata-dark:
    textColor: "{colors.dark.muted-foreground}"
---

# Concord design system

## Overview

Start with the decision the current participant needs to make. On a Story, show the next permitted action and its prerequisites. In Delivery, keep the reviewed revision beside the current head. In Workbench, keep a pending question within reach of the composer.

## Colors

Use the base palette in light mode and the `dark` group in dark mode. Reserve primary blue for the main action, links and focus. Pair it with its own foreground: dark mode uses ink on pale blue. Use muted text for timestamps and supporting details.

| Role        | Light     | Dark      | Use                                             |
| ----------- | --------- | --------- | ----------------------------------------------- |
| Border      | `#dde3ee` | `#252e3d` | Separate surfaces and rows                      |
| Input       | `#c5cedd` | `#344155` | Outline editable fields                         |
| Success     | `#15803d` | `#4ade80` | Passed checks and additions                     |
| Warning     | `#b45309` | `#fbbf24` | Conditions that need attention                  |
| Destructive | `#c81e1e` | `#f87171` | Failed checks, removals and destructive actions |

Pair status colors with text or an accessible icon.

## Typography

Use Schibsted Grotesk for headings and controls, with a system sans-serif fallback. Set compact headings at 20px/28px and dense interface text at 14px/20px. Use IBM Plex Mono for code, diffs and revision IDs, with a monospace fallback. Keep prose in the interface font even when it sits beside a diff.

## Layout

Work in 4px steps. Use 8px between related controls and 16px inside a standard card. Default page gutters start at 20px and grow to 32px at the `sm` breakpoint. Let long titles wrap. Keep the next action reachable on narrow screens.

## Elevation & Depth

Separate cards from the page with a 1px ring. Use a small shadow for primary buttons and a medium shadow for popovers. Keep rows in a list on one surface.

## Shapes

Default buttons and inputs share a 5px corner radius. Cards use the theme's medium radius and popovers use the large radius.

## Motion

Use a brief check mark to confirm a copy and a longer one for publication. Keep controls responsive. With reduced motion, show the same confirmation immediately. Announce feedback without moving focus.

## Voice & Content Strategy

Distinguish a missing prerequisite from a failed check. Explain what the user can do next. Keep durable results in the view after transient feedback disappears. Pair reversible changes with a visible way to undo them.

## Components

Reuse `apps/web/src/components/ui` and the semantic theme tokens in `apps/web/src/styles.css` in the application repository.

- Use the default filled button for the next action. Use secondary or outline buttons for alternatives and ghost buttons for quiet toolbar actions. Default buttons are 32px tall with 10px horizontal padding and 16px icons.
- Align inputs with buttons at 32px high. Use 16px input text on narrow screens and 14px from `md` up. Keep labels visible and explain invalid values beside the field.
- Use a compact card with 12px spacing for dense inspectors. Keep keyboard access and visible focus across menus, shortcuts and narrow layouts.

## Do's and Don'ts

Show who changed shared state. Preserve unsent text, focus and scroll position when another participant acts. When edits conflict, show both versions and offer a way to resolve them.

When a Story links a Penpot board, compare the relevant retained snapshot with the implementation. Cite the snapshot and viewport. State which details remain assumptions if the board is unavailable.
