---
concord_version: 1
id: revocation-check
type: story
title: "Revocation check"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: approved-calls.md
  - type: depends-on
    target: web-search.md
---

# Revocation check

## Description

Demonstrate a cited answer followed by a denied call after an administrator disables the connection. Use controlled services before adding integrations.

## Acceptance criteria

- Drive database-backed workspace settings and a shared Workbench thread with deterministic agent responses. Compare citations with captured outbound fields, fetched excerpts and snippets.
- Verify discovery and stale invocation through direct calls, tool search, code composition, a child, a Run and scoped ACP. Count calls and prove no new request crosses the boundary after revocation.
- Test in-flight revocation, schema drift, credential rotation, profile changes, archived workspaces and a second workspace. Check redaction and external MCP isolation.
- Exercise concurrent settings changes and restoration in the browser. Record the local outcome separately from live qualification.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/07-revocation-check.md) records the tracker status as `ready-for-agent`.
