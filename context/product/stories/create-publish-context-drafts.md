---
concord_version: 1
id: create-publish-context-drafts
type: story
title: "Create and publish context drafts"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/context.md
  - type: depends-on
    target: browse-canonical-context-artifacts.md
---

# Create and publish context drafts

## Description

Let an authorized contributor create or edit a product-friendly draft from a pinned artifact revision, validate it, review the Markdown diff, and publish an auditable context-repository commit.

## Acceptance criteria

- A contributor can start a new artifact draft or edit an existing artifact from a recorded base revision.
- The form supports canonical properties and relationships while preserving Markdown content the form does not own.
- Validation reports schema, path, ID, capability, and relationship errors before publication.
- The contributor can preview the exact Markdown and repository diff that publication will create.
- Publication passes policy checks and creates one branch and commit without duplicate effects after retry.
- Published content is read back from Git at the resulting revision, and the draft and audit history link to that revision.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/05-create-publish-context-drafts.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
