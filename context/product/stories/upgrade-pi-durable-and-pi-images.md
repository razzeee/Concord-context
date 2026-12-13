---
concord_version: 1
id: upgrade-pi-durable-and-pi-images
type: story
title: "Upgrade `@earendil-works/pi-durable` to 1.8.0 and switch to `createNodePiImages`"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/pi-durable-upgrades.md
---

# Upgrade `@earendil-works/pi-durable` to 1.8.0 and switch to `createNodePiImages`

## Description

Upgrade Concord's `@earendil-works/pi-durable` dependency and its synchronized `@earendil-works/*` peer packages from `1.6.1` to `1.8.0`, and replace main-thread Photon image processing with `createNodePiImages` so tool-result images and user image attachments in Workbench threads are decoded and resized in a worker thread with bounded memory and idle cleanup.

## Acceptance criteria

- `@earendil-works/pi-durable`, `@earendil-works/chord`, `@earendil-works/pi-ai`, `@earendil-works/pi-codemode`, and `@earendil-works/pi-schema` are upgraded to `1.8.0` and lockfile is updated cleanly.
- Hardcoded `pi-durable` provenance adapter version strings and corresponding test assertions reflect `1.8.0`.
- Interactive Workbench threads use `createNodePiImages` (worker-thread mode with idle instance drop) for tool-result image fitting (`createFitImagesExtension`), `read` image handling, and user image attachment fitting (`fitImage`).
- Any unused direct `@silvia-odwyer/photon` dependency is removed if no longer referenced anywhere in the repository.
- Existing image-fitting tests (tool results and user attachments) and full package build, typecheck, and unit tests pass on `1.8.0`.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/pi-durable-upgrades/issues/01-upgrade-pi-durable-and-pi-images.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
