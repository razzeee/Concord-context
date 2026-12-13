---
concord_version: 1
id: inline-story-ai-validation-findings
type: story
title: "Show AI story validation findings inline on the Story page"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/po-story-authoring.md
---

# Show AI story validation findings inline on the Story page

## Description

Render the latest AI validation run (live progress while running, and structured Findings + `AiSourcesTrace` once complete) directly inline on the Story page, with a secondary link to the full session receipt when deep provenance or command approvals are needed.

## Acceptance criteria

- Clicking **Validate with AI** shows live progress and findings directly on the Story page without navigating away.
- Reloading the Story retains the latest validation findings and links to prior runs if any.
- Users without run permission still see read-only validation findings without broken controls.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/43-inline-story-ai-validation-findings.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
