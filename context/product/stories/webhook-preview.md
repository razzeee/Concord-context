---
concord_version: 1
id: webhook-preview
type: story
title: "Webhook preview"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: shared-tasks.md
---

# Webhook preview

## Description

Let a Schedule owner test a signed sample, preview the selected fields and rotate the signing key while delivery remains disabled.

## Acceptance criteria

- Scope each key to one workspace and Schedule. Never show an old key or reuse Penpot callbacks. Verify rotation and revocation.
- At the HTTP boundary verify the signed timestamp, delivery ID and body. Reject oversized, expired, malformed and incorrectly signed samples before enqueueing.
- Show a redacted sample and bounded input. Test that sender fields cannot override the prompt, profile, repository or tool restrictions. Preview creates no Run.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/14-webhook-preview.md) records the tracker status as `ready-for-agent`.
