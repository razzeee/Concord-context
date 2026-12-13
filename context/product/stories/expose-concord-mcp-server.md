---
concord_version: 1
id: expose-concord-mcp-server
type: story
title: "Expose Concord MCP server"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/integrations.md
  - type: depends-on
    target: search-navigate-traceability.md
  - type: depends-on
    target: index-application-code-symbols.md
---

# Expose Concord MCP server

## Description

Expose an authenticated, workspace-scoped Model Context Protocol (MCP) server so external coding and product agents can query pinned canonical context, traceability relationships, code indexes, and Penpot snapshots, and create drafts or start analysis sessions through Concord's existing policy and audit gates.

## Acceptance criteria

- Concord serves a standards-compliant MCP endpoint (Streamable HTTP) authenticated with workspace-scoped credentials, enforcing the same RBAC, capability checks, and audit logging as the HTTP API.
- Read tools/resources expose workspace overview/source revisions, artifact search and detail (features, stories, requirements, decisions), typed relationship neighborhood traversal, indexed code search/file inspection, and Penpot snapshot metadata when the Design capability is enabled.
- Every read result includes exact source revision/snapshot provenance and surfaces stale or unavailable sources explicitly rather than presenting stale data as current.
- Write tools allow creating/updating context drafts, running deterministic draft checks/diffs, and starting or inspecting analysis sessions without bypassing publication policy, Forgejo review requirements, stale-base checks, or second-user command approvals.
- Cross-workspace access, disabled-capability requests, and insufficient-role calls fail closed without disclosing foreign workspace data.
- MCP responses never expose repository tokens, connector secrets, runner credentials, or internal service URLs.
- Automated tests cover MCP protocol handshake, tool schemas, auth/RBAC enforcement, cross-workspace isolation, provenance fields, draft/session policy enforcement, and audit recording.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/26-expose-concord-mcp-server.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
