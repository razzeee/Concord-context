---
concord_version: 1
id: create-publish-product-story
type: story
title: "Create and publish a Product story"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/po-story-authoring.md
---

# Create and publish a Product story

## Description

A product contributor can open Product, create a distinct story with ordinary product fields, save it, inspect the exact Markdown/diff, publish through existing workspace policy, and reopen the saved or published result after reload.

## Acceptance criteria

- Product has a story list, a New Story action, and discoverable saved story drafts. Empty, loading, failed, and stale-source states are explicit. Product remains the active navigation context.
- The form supplies title, Markdown description, Markdown acceptance criteria, owner, existing artifact status, and optional feature. Identity and canonical location are generated once and survive saves, errors, and title edits without user entry. Default status is proposed and the owner defaults to the contributor.
- Shared contracts, parser/path validation, serializer, API responses, index, and UI recognize `story` under Product's canonical stories directory. Existing feature and requirement artifacts retain their meaning and validity.
- Description and acceptance criteria use the spec's two owned Markdown sections. No-op and targeted edits retain non-form Markdown, unknown YAML metadata/comments, extra owners, capabilities, and unrelated relationships. Ambiguous section layouts preserve source and offer explicit repair instead of destructive normalization.
- Optional feature uses zero or one typed `part-of` relationship to a feature in the pinned snapshot. Wrong-type, duplicate, unresolved, and self targets receive actionable validation errors. Clearing this field leaves other relationships intact.
- Save persists incomplete work within the existing draft contracts. Reload restores the saved values and draft identity. Failed requests retain unsaved input. New-story creation never overwrites an existing artifact, and duplicate IDs fail full-snapshot publication validation.
- Preview reports complete-snapshot errors, exact Markdown, Git diff, and content hash. Publication requires nonblank title, owner, description, and acceptance criteria plus existing canonical validation. Any local edit invalidates an old preview.
- Existing direct publication and Forgejo-review modes work for stories, using existing retries, policy checks, and receipts. The view distinguishes a saved draft, pending review, published Git result, and current indexed artifact; it never labels an open PR authoritative.
- Saved draft discovery uses workspace-scoped authorized persistence reads. Story create/read/update/preview/publish and collection access enforce existing membership, Product capability/action, origin, and worker policy checks, including revoked and cross-workspace access.
- Contract/Markdown round-trip and real API/persistence/publication tests cover the new representation and permissions. A real browser smoke flow proves Product → New Story → save → preview → publish → reload, including Git read-back and one narrow viewport. Existing publication integrations cover both policy modes.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/po-story-authoring/issues/01-create-publish-product-story.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
