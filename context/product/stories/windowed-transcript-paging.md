---
concord_version: 1
id: windowed-transcript-paging
type: story
title: 'Add windowed transcript paging ("Load earlier") and full-history transcript export'
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/pi-durable-upgrades.md
  - type: depends-on
    target: sqlite-workbench-storage.md
---

# Add windowed transcript paging ("Load earlier") and full-history transcript export

## Description

Keep Workbench thread SSE streams bounded to `pi-durable`'s live sliding window while exposing a `before` cursor and backward paging endpoint so users can load earlier history on demand in long Workbench threads and exported transcripts include the full conversation history.

## Acceptance criteria

- Normalized thread views include the pagination cursor from `ConversationView.before` (`beforeEntryId` / `hasEarlier`) while keeping SSE updates bounded to the live window.
- `GET /api/workspaces/:workspaceId/workbench/threads/:threadId/entries` accepts `before` and `limit` query parameters, enforces workspace membership authorization, and returns normalized older transcript items plus the next `before` cursor via `conversation.entries(...)`.
- OpenAPI spec and Orval web client are regenerated and used by the Workbench UI.
- When `hasEarlier` is true, the Workbench transcript displays a "Load earlier" control at the top that fetches older pages and prepends/deduplicates them cleanly alongside incoming SSE updates on both desktop and narrow viewports.
- Transcript export (`syncThreadToAgentsView`) pages the full conversation history rather than writing only the current watch window.
- Session, API, and UI/E2E tests verify multi-page backward paging, deduplication during live updates, and complete history export on threads exceeding the watch window.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/pi-durable-upgrades/issues/05-windowed-transcript-paging.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
