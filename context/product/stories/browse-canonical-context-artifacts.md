---
concord_version: 1
id: browse-canonical-context-artifacts
type: story
title: "Browse canonical context artifacts"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/context.md
  - type: depends-on
    target: register-pin-git-repositories.md
---

# Browse canonical context artifacts

## Description

Let users browse canonical Markdown artifacts from a pinned context revision while preserving the structure and links that make the repository usable as an Obsidian vault.

## Acceptance criteria

- Concord recognizes canonical artifact paths and validates stable ID, type, title, status, ownership, links, and capability metadata.
- Standard Markdown links, Obsidian wikilinks, properties, and embeds resolve without rewriting unsupported Markdown.
- Artifact pages show rendered content, source path, pinned revision, properties, ownership, status, and outgoing typed relationships.
- Invalid canonical artifacts remain visible with actionable validation errors and are not presented as authoritative.
- Users without a product or design capability can still browse artifacts allowed by their workspace and role.
- Fixture tests cover all V1 artifact types, relationship types, capability combinations, malformed front matter, and duplicate IDs.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/04-browse-canonical-context-artifacts.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
