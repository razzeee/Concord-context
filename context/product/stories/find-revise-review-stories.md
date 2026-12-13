---
concord_version: 1
id: find-revise-review-stories
type: story
title: "Find, revise, and review stories"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/po-story-authoring.md
  - type: depends-on
    target: create-publish-product-story.md
---

# Find, revise, and review stories

## Description

A product owner can find stories by their product fields and parent feature, navigate linked context, revise an existing story, and handle stale drafts and review outcomes without losing content or confusing proposed changes with authoritative context.

## Acceptance criteria

- Product supports text search and artifact status, owner, and linked-feature filters, including unlinked stories. Filters persist across reload/back navigation and operate against one pinned index revision. Draft lifecycle is shown separately from artifact status.
- A story links to its resolved parent feature, and feature detail exposes incoming `part-of` stories through existing traceability. Invalid/unavailable targets remain visible as errors rather than fabricated links. Filtering and navigation enforce the same permissions as artifact detail.
- Opening an existing story starts a draft from its recorded revision and loads the Product form. Saving, previewing, publishing, reloading, and reopening preserve stable ID/location and all unowned source content. Updating or clearing the parent retains other relationships.
- Imported stories with extra sections, comments, references, multiple owners, or ambiguous owned headings can be inspected and repaired explicitly without silent loss. Existing generic Markdown editing remains available for content the form cannot interpret.
- A moved source preserves the draft and explains staleness. Conflict-free rebase refreshes the base and preview without publishing. Concurrent Markdown changes conflict at the existing `markdown` field boundary, and parent changes at `relationships`; explicit resolution revalidates against the current snapshot.
- Rebase and resolution preserve upstream unknown YAML metadata. A deleted artifact, changed feature target, or duplicate story ID cannot be silently restored or overwritten. Every rebase/resolution invalidates the previous preview hash.
- Story review UI exposes open, approved, merged, closed, stale, and unavailable outcomes with existing PR/revision provenance. Merge/reindex updates the canonical Product result. Closed and stale reviews retain history and offer a new draft from current context; normal editable stale drafts use rebase.
- Existing API/index integration tests prove filtering, relationship navigation, imported-content preservation, conflict semantics, policy denial, and review/index transitions. Browser tests prove find → revise → preview → publish → reload, plus a stale-draft resolution and an actual review/merge journey using the established infrastructure.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/po-story-authoring/issues/02-find-revise-review-stories.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
