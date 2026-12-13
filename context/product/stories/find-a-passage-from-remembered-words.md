---
concord_version: 1
id: find-a-passage-from-remembered-words
type: story
title: "Find a passage from remembered words or a code identifier"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-thread-search.md
  - type: depends-on
    target: find-and-open-a-new-message.md
---

# Find a passage from remembered words or a code identifier

## Description

A reader can find a message without remembering the original word order or capitalization. A reader who remembers a phrase or identifier can quickly distinguish the best match from other passages.

## Acceptance criteria

- Match all query terms case-insensitively within one searchable exchange. Searching for “legacy importer” finds “the importer still uses the legacy format,” but does not combine words from different messages in the same thread.
- Preserve identifiers such as `request_command` as typed, including inside quoted code.
- Rank contiguous exact phrases first, then sort by descending message or answer time within each rank. Break ties consistently; a reader paging through unchanged results sees no missing or duplicate matches.
- Exercise HTTP search with reordered terms, an identifier, an older exact phrase, a newer non-phrase match, and tied timestamps across a page boundary. Only readable exchanges affect result order and pages.
- In the browser, search using remembered words and an identifier, distinguish individual passages from the same thread, and open the intended occurrence.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-thread-search/issues/02-find-a-passage-from-remembered-words.md) records the tracker status as `ready-for-agent`.
