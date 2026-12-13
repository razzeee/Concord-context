---
concord_version: 1
id: error-pages
type: story
title: "Find a way back from a 404 or 500"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/navigation.md
  - type: implements
    target: ../requirements/accessibility.md
---

# Find a way back from a 404 or 500

## Description

As a visitor or signed-in user, I want to understand what went wrong and get back to work. Give each error its own illustrated poster with oversized type, bold color and a visual joke that works without technical knowledge.

## Art direction

- 404, page not found. “The goose took it.” Two enormous fours frame a trail of muddy footprints. A goose at the edge of the page wears the missing zero like a pool float.
- 500, server error. “Who let it into the server room?” The same goose, still wearing the zero, stands in a nest of brightly colored cables with one loose plug in its beak.

## Acceptance criteria

- Make each scene funny on its own. Show the complete error code and a plain-language explanation in readable text. Keep the joke at Concord's expense.
- On a 404, keep the route back to the workspace overview when available. Otherwise offer a working way home. Never disclose whether a private resource exists.
- On a 500, explain that Concord had trouble loading the page. Offer a safe way to retry the read or go home. Never repeat a write, claim work was saved or expose internal error details.
- Keep the illustration and navigation available without a successful API call or external asset service. Preserve API error responses.
- Check both pages signed in and signed out, on desktop and narrow screens, in light and dark modes. Keep actions keyboard accessible. If anything moves, show the complete visual joke without motion when reduced motion is enabled.
