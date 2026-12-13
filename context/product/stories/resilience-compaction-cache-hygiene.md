---
concord_version: 1
id: resilience-compaction-cache-hygiene
type: story
title: "Harden session resilience, model-aware compaction, and prompt-cache hygiene"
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

# Harden session resilience, model-aware compaction, and prompt-cache hygiene

## Description

Make interactive Workbench thread sessions self-healing on storage failure, observable when extensions or storage report faults, appropriately compacted across both small and large model context windows, and cache-friendly by keeping workspace system context deterministic across turns.

## Acceptance criteria

- Interactive session handles listen to `harness.closed`; when a `Harness` closes with `kind: "failed"`, its entry is immediately evicted from `activeHandles` even if zero SSE subscribers are attached, so the next user action reopens cleanly.
- `Harness.open` wires `onReport` to Concord's structured logger so extension errors, storage failures, and task faults are logged with thread context rather than dropped silently.
- Automatic compaction thresholds (`reserveTokens`, `keepRecentTokens`, `backgroundTokens`) scale safely to the active model's resolved `contextWindow` on both session open and model switch (rather than fixed `16k / 20k / 32k` constants that break smaller models).
- `loadSystemContext` and the `concord-workspace-context` section are audited and verified to produce deterministic output across turns when canonical context has not changed, preventing avoidable prompt-cache invalidation.
- Tests cover failed-harness eviction with zero subscribers, `onReport` forwarding, small- vs. large-context compaction settings, and deterministic system-context rendering across turns.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/pi-durable-upgrades/issues/03-resilience-compaction-cache-hygiene.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
