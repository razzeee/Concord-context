---
concord_version: 1
id: web-search
type: story
title: "Web search"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: public-fetch.md
---

# Web search

## Description

Let participants search by query and domain through an administrator-selected provider and distinguish snippets from pages the agent read.

## Acceptance criteria

- Start disabled. Apply disclosure approval, destination limits and origin-bound credentials. Verify the provider receives only explicit search fields and its own authentication.
- Label snippets with source and retrieval details. Test an unreachable result, hostile content, quota exhaustion and a truncated fetch without presenting snippets as fetched evidence.
- Verify that an unavailable provider leaves direct fetch and ordinary Workbench use available.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/06-web-search.md) records the tracker status as `ready-for-agent`.
