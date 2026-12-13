---
concord_version: 1
id: add-fastify-helmet-and-rate-limit
type: story
title: "Add `@fastify/helmet` and `@fastify/rate-limit` to `@concord/api`"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/platform.md
---

# Add `@fastify/helmet` and `@fastify/rate-limit` to `@concord/api`

## Description

Register `@fastify/helmet` and `@fastify/rate-limit` in `apps/api/src/app.ts` to enforce baseline security headers and protect AI/webhook endpoints against accidental runaway loops or abusive spend.

## Acceptance criteria

- API responses include standard security headers from `@fastify/helmet` without breaking Penpot or AgentsView iframes.
- Excess requests to AI endpoints return HTTP `429` with standard rate-limit headers.
- Existing API integration tests pass without flakiness.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/37-add-fastify-helmet-and-rate-limit.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
