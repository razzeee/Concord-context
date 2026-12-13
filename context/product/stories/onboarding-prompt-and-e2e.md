---
concord_version: 1
id: onboarding-prompt-and-e2e
type: story
title: "Empty-workspace onboarding prompt & Playwright E2E coverage"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workspace-import-build.md
  - type: depends-on
    target: code-destructive-replace-cancel-retry.md
  - type: depends-on
    target: jira-story-import.md
  - type: depends-on
    target: gitlab-story-import.md
---

# Empty-workspace onboarding prompt & Playwright E2E coverage

## Description

Surface a lightweight, dismissible "Import existing code or stories" prompt on newly provisioned workspaces and verify the entire Workspace Import experience end-to-end across desktop and narrow viewports with Playwright against local mock fixtures.

## Acceptance criteria

- Newly provisioned Workspace Overview pages (when the managed primary application repo is seed-only and/or 0 stories are published) show a dismissible "Import existing code or stories" callout linking to `/workspaces/:workspaceId/import`, respecting `repositories.manage` and `product.use` visibility.
- Playwright E2E tests (`pnpm test:e2e`) run on both desktop and narrow viewports against local mock Git and issue-tracker fixtures (no live external SaaS accounts required in CI).
- E2E verifies all entry points (**Sources**, **Stories**, empty-workspace **Overview**, and `⌘K`) and RBAC section gating (a member with only `product.use` sees only Import Stories; a member with `repositories.manage` sees Import Code).
- E2E verifies happy-path Code import (seed-only and `replaceExisting: true` destructive-replace confirmation) and Story import (live progress polling, expandable warnings, PR/commit link, and imported **Features**/**Stories** visible in canonical context).
- E2E verifies failure visibility, cooperative cancellation, and pre-filled retry confirming one-time token inputs are cleared and never persisted.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workspace-import-build/issues/06-onboarding-prompt-and-e2e.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
