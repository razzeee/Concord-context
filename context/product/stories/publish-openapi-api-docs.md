---
concord_version: 1
id: publish-openapi-api-docs
type: story
title: "Publish OpenAPI API documentation"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/integrations.md
  - type: depends-on
    target: complete-walking-skeleton-acceptance.md
---

# Publish OpenAPI API documentation

## Description

Publish a machine-readable OpenAPI description and a browsable reference for Concord's HTTP API, generated from the same route schemas that validate requests and responses.

## Acceptance criteria

- Public, unauthenticated `GET /api/openapi.json` returns a valid OpenAPI 3.1 document, and public `GET /api/docs` serves an interactive reference without an external service.
- The document covers every application HTTP route except the two documentation routes themselves, including health checks, the signed Forgejo webhook, and the SSE event stream.
- Operations document request parameters, request bodies, success responses, applicable error statuses using the shared structured-error schema, and their authentication requirements.
- The document represents session-cookie authentication, Forgejo webhook-signature authentication, and `text/event-stream` responses explicitly.
- Fastify route schemas drive runtime request and response validation and OpenAPI generation; a drift test fails when a covered route lacks documentation.
- The document does not contain credentials, internal service URLs, example secrets, or administrative data from the running installation.
- Tests cover document validity, documented route coverage, authentication metadata, docs-page loading, and production-image availability.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/25-publish-openapi-api-docs.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
