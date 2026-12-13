---
concord_version: 1
id: pi-durable-upgrades
type: feature
title: "Workbench conversation recovery"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: implements
    target: ../requirements/attribution.md
---

# Workbench conversation recovery

Participants can resume a long conversation after a restart without losing pending questions.

## Historical scope

- [Upgrade `@earendil-works/pi-durable` to 1.8.0 and switch to `createNodePiImages`](../stories/upgrade-pi-durable-and-pi-images.md)
- [Switch Workbench thread storage to SQLite (`openNodeSqliteStorage`)](../stories/sqlite-workbench-storage.md)
- [Harden session resilience, model-aware compaction, and prompt-cache hygiene](../stories/resilience-compaction-cache-hygiene.md)
- [Fix live tool IDs and surface `nestedTools` and `generation.retry` in Workbench UI](../stories/live-tools-nested-and-retry-ui.md)
- [Add windowed transcript paging ("Load earlier") and full-history transcript export](../stories/windowed-transcript-paging.md)
- [Defer `concord-mcp` tools behind `tool_search` and park `subagent` on `SubmissionSettled`](../stories/tool-search-and-parked-subagent.md)
- [Park `request_command` durably on a signal with cancel cleanup and worker wake-up](../stories/parked-request-command-and-worker-wakeup.md)
- [Add Workbench thread context reset (`reset(handoff?)`)](../stories/workbench-context-reset.md)
- [Build live multi-session agent workbench view](../stories/live-agent-workbench-view.md)
- [Add a Workbench question tool docked above the composer](../stories/workbench-question-tool-composer-dock.md)
