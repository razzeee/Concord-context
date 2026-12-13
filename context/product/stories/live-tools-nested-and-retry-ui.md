---
concord_version: 1
id: live-tools-nested-and-retry-ui
type: story
title: "Fix live tool IDs and surface `nestedTools` and `generation.retry` in Workbench UI"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/pi-durable-upgrades.md
  - type: depends-on
    target: upgrade-pi-durable-and-pi-images.md
---

# Fix live tool IDs and surface `nestedTools` and `generation.retry` in Workbench UI

## Description

Fix live tool normalization so active tool calls carry stable call/task identifiers, extend the Workbench thread view contract to include nested tool calls (from `codemode` and nested executions) and active generation retry backoffs, and display both in the Workbench live activity strip on desktop and narrow viewports.

## Acceptance criteria

- `normalizeConversationView` reads `live.tools` as a `ToolSlot[]` and assigns stable IDs (`callId`, falling back to `taskId`) instead of array indices.
- Normalized thread view schemas and regenerated OpenAPI/Orval web client expose `nestedTools` (parent link, name, status, output tail, summary) and `retry` (`at` timestamp and `error` from `live.generation.retry`).
- The Workbench live activity UI renders nested tool calls grouped under their parent active tool (such as `codemode` sub-calls) and displays a clear retry backoff indicator during transient provider retries.
- Desktop and narrow-screen layouts remain clean and readable without continuously repainting GPU-heavy animations.
- Unit tests verify normalization of `ToolSlot[]`, `nestedTools`, and `generation.retry`, and UI/E2E checks verify desktop and narrow-viewport rendering.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/pi-durable-upgrades/issues/04-live-tools-nested-and-retry-ui.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
