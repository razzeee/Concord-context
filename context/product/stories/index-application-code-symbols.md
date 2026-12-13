---
concord_version: 1
id: index-application-code-symbols
type: story
title: "Index application code and symbols"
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

# Index application code and symbols

## Description

Let engineers and agents search files and symbols from the pinned primary application revision, with every result tied to the code snapshot that produced it.

## Acceptance criteria

- A revision-triggered job indexes permitted application files and supported language symbols from an isolated checkout.
- Users can search file paths, source text, and symbols and open a result at its pinned revision.
- Every result reports repository identity, revision, file path, and available symbol location.
- Binary, oversized, generated, ignored, and policy-denied files are excluded with observable index coverage.
- A later repository revision marks previous results stale rather than relabeling them as current.
- Tests cover representative repositories, unsupported files, source changes, indexing failure, retries, and cross-workspace isolation.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/12-index-application-code-symbols.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
