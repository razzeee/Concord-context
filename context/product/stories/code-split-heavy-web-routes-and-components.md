---
concord_version: 1
id: code-split-heavy-web-routes-and-components
type: story
title: "Code-split heavy routes and components in `@concord/web`"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/navigation.md
---

# Code-split heavy routes and components in `@concord/web`

## Description

Code-split heavy routes and modal/feature components using `React.lazy` + `Suspense` (or Vite `manualChunks`) to reduce initial bundle size and speed up first load.

## Acceptance criteria

- `pnpm --filter @concord/web build` produces split chunks with a significantly smaller main entry chunk and no regressions in route navigation or e2e tests.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/38-code-split-heavy-web-routes-and-components.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
