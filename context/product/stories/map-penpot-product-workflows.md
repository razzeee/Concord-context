---
concord_version: 1
id: map-penpot-product-workflows
type: story
title: "Map Penpot designs into product workflows"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/penpot.md
  - type: depends-on
    target: validate-feature-proposal.md
  - type: depends-on
    target: review-requirement-design-impact.md
  - type: depends-on
    target: connect-synchronize-penpot.md
---

# Map Penpot designs into product workflows

## Description

Let product and design users map Penpot design objects to canonical context artifacts, compare revisions, and include pinned design evidence in validation and impact reports.

## Acceptance criteria

- A permitted user can map a Penpot file, board, flow, screen, or component to a canonical artifact with a `represented-by` relationship.
- Mappings retain both canonical artifact revision and Penpot snapshot revision and identify whether a human or agent proposed them.
- Users can inspect current and prior design snapshots and see when a mapping has become stale or unavailable.
- Feature validation and impact review include only the pinned mapped snapshot and report design evidence coverage.
- Accepted agent-discovered mappings follow the normal human review and context-draft publication path.
- End-to-end tests cover mapping, remapping, deleted design objects, changed snapshots, unavailable Penpot, stale relationships, and code-only behavior.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/21-map-penpot-product-workflows.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
