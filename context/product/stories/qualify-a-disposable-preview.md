---
concord_version: 1
id: qualify-a-disposable-preview
type: story
title: "Qualify one disposable app on the real runner"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/story-browser-checks.md
---

# Qualify one disposable app on the real runner

## Description

On a configured rootless runner, exercise a pinned application preview with `specpi-browser-qa`, pinned Chromium, and disposable local fixtures. Demonstrate that the browser can distinguish an application failure from an unavailable prerequisite.

## Acceptance criteria

- Start one pinned preview and browser inside the runner boundary. Confirm readiness before interacting. Use a synthetic contributor account, with no live credentials or external target.
- At 390 × 844, submit a named draft and reload. Record **Passed** when it persists and **Failed** when the application loses it. Record the observed state, tested revision, viewport, and screenshot from the disposable preview.
- Exercise the missing contributor fixture and missing preview configuration. Record **Blocked** with a reason; neither case contacts a live URL or launches the browser in the API process.
- Add real-runner [acceptance](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/tests/e2e/command-runtime.acceptance.ts#L292) and [isolation](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/tests/isolation/draft-preview.mjs) coverage.
- Run `pnpm test:isolation` and `pnpm test:acceptance` on the designated runner. Record the host, tested revision, and results, including the authorized screenshot view and the outcomes when optional or required capture fails.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/story-browser-checks/issues/01-qualify-a-disposable-preview.md) records the tracker status as `ready-for-agent`.
