---
concord_version: 1
id: platform
type: feature
title: "Workspace setup and access"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: implements
    target: ../requirements/authorization.md
---

# Workspace setup and access

An administrator can set up a workspace and control what members can see and change.

## Historical scope

- [Complete the walking-skeleton acceptance gate](../stories/complete-walking-skeleton-acceptance.md)
- [Enforce workspace roles and capabilities](../stories/enforce-workspace-roles-capabilities.md)
- [Register and pin Git repositories](../stories/register-pin-git-repositories.md)
- [Connect a Forgejo repository](../stories/connect-forgejo-repository.md)
- [Provision workspace sources automatically](../stories/provision-workspace-sources.md)
- [Add `@fastify/helmet` and `@fastify/rate-limit` to `@concord/api`](../stories/add-fastify-helmet-and-rate-limit.md)
