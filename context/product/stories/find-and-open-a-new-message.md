---
concord_version: 1
id: find-and-open-a-new-message
type: story
title: "Find and open a newly submitted message"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-thread-search.md
---

# Find and open a newly submitted message

## Description

A workspace member can find a recent passage without knowing its Workbench thread title. Open **Search messages** from the rail or command palette, search messages in the current workspace, and open the highlighted exchange.

## Acceptance criteria

- Submitted user messages and completed assistant replies become searchable within seconds while the thread is active. Include quoted code; exclude streaming replies, thinking, system activity, raw tool arguments and output, and attachment contents.
- Use a rebuildable PostgreSQL search projection of the Workbench execution journals. Identify an exchange by its thread and stable journal identity, independently of display order, the query, or a paging cursor.
- Return a separate result per matching message with the matching passage, speaker, date, and thread title. Opening a result highlights the message in context.
- Apply current transcript-read permissions, including configured and active profile restrictions, before returning results, counts, or pages. A thread visible only as metadata contributes no matches. Resolving a message link independently checks transcript access.
- Exercise the HTTP API with two users with different transcript access and with messages outside the current workspace. Verify both search and link resolution.
- Exercise both browser entry points on desktop and narrow screens, open a result, and verify that the existing title, branch, and story filter still works independently.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-thread-search/issues/01-find-and-open-a-new-message.md) records the tracker status as `ready-for-agent`.
