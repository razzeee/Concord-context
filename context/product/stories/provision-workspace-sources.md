---
concord_version: 1
id: provision-workspace-sources
type: story
title: "Provision workspace sources automatically"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/platform.md
  - type: depends-on
    target: connect-forgejo-repository.md
---

# Provision workspace sources automatically

## Description

Give each new workspace ready-to-use context and application sources by provisioning and connecting dedicated repositories in the bundled Forgejo through the durable workspace setup flow.

## Acceptance criteria

- An operator can configure one platform Forgejo service account for automatic workspace provisioning without exposing its credential to workspace users, API responses, logs, or audit metadata.
- Creating a workspace durably creates dedicated context and application repositories, seeds each with a valid initial commit, connects both sources, installs authenticated webhooks, and records their exact initial revisions.
- Repository names and provisioning operations are deterministic and idempotent, so retries and worker restarts do not create duplicate repositories, connections, webhooks, commits, or setup effects.
- Workspace setup reports provisioning progress and actionable failure states; administrators can retry failed setup after Forgejo or its credential becomes available.
- Owners can later replace an automatically provisioned source through the existing source-management rules without inheriting the platform service credential. The original repository remains platform-owned with explicit retention disclosure, as approved by the user.
- Existing workspaces are not provisioned by migration; automatic provisioning applies when a workspace is created after the feature is enabled.
- Tests cover fresh Compose deployment, concurrent workspace creation, partial failure at each external effect, retry recovery, credential revocation, cross-workspace isolation, and secret exclusion.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/09-provision-workspace-sources.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
