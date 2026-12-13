---
concord_version: 1
id: share-an-older-passage
type: story
title: "Share an older passage and return to the search"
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

# Share an older passage and return to the search

## Description

A contributor can share a link to the exact exchange rather than asking a teammate to repeat a search. Readers can inspect surrounding history and return to their place when comparing matches.

## Acceptance criteria

- Provide a copyable message link that works without the sender's query or browser state. When the target is older than the initial transcript page, load its surrounding history and highlight it without requiring manual backward paging.
- Recheck current transcript access when resolving the link. A reader who can list the thread but cannot read it, including after access was revoked, receives no passage or snippet.
- Back restores the query and scroll position in the search results, including when opening a match beyond the initial results viewport.
- Exercise HTTP resolution for a stable link after newer messages move its target off the initial transcript page. Retry the same link as an authorized reader, a restricted reader, and after revocation.
- On desktop and narrow screens, open an older match, verify surrounding context, and go Back to the same results position. Open the copied link independently as another reader and verify both authorized and denied paths.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-thread-search/issues/05-share-an-older-passage.md) records the tracker status as `ready-for-agent`.
