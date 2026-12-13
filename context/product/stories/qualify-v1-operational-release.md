---
concord_version: 1
id: qualify-v1-operational-release
type: story
title: "Qualify the V1 operational release"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/operations.md
  - type: depends-on
    target: provision-workspace-sources.md
  - type: depends-on
    target: add-account-dark-mode.md
  - type: depends-on
    target: produce-implementation-plan.md
  - type: depends-on
    target: review-requirement-design-impact.md
  - type: depends-on
    target: map-penpot-product-workflows.md
  - type: depends-on
    target: back-up-restore-platform.md
---

# Qualify the V1 operational release

## Description

Qualify the complete self-hosted V1 against its product, security, recovery, and deployment boundaries so an operator can install, upgrade, use, and restore it with documented evidence.

## Acceptance criteria

- A fresh-volume reference deployment starts behind documented HTTPS configuration with passing health checks and no manual database or source-connection changes.
- Desktop and mobile end-to-end suites pass in light and dark mode for code-only, product-enabled, design-enabled, and delivery-enabled workspaces and all three product workflows.
- Concurrent drafts, conflicts, stale revisions, unavailable sources, failed commands, retries, cancellation, and human-approved pull requests pass end to end.
- Security tests pass for every role, cross-workspace isolation, capability enforcement, repository permissions, network denial, secret exclusion, command approval, and audit completeness.
- Upgrade and rollback procedures preserve authoritative context, operational state, jobs, sessions, provenance, and evidence references.
- A restore test passes from release backups, and the release notes document V1 boundaries, known limits, resource requirements, and deferred work.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/24-qualify-v1-operational-release.md) records the tracker status as `ready-for-agent`.
