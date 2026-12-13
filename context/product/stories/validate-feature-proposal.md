---
concord_version: 1
id: validate-feature-proposal
type: story
title: "Validate a feature proposal"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/analysis.md
  - type: depends-on
    target: run-pi-durable-pinned-repositories.md
---

# Validate a feature proposal

## Description

Let a product contributor create a feature proposal, connect its requirements and available design context, and receive a code-aware validation report that states feasibility, affected areas, gaps, risks, evidence, and uncertainty.

## Acceptance criteria

- A contributor can create and review a canonical feature proposal without direct application-repository access.
- The proposal can link requirements, decisions, personas, journeys, and available design artifacts through typed relationships.
- Validation pins all available source revisions and reports unavailable optional capabilities before execution.
- The resulting report covers feasibility, affected code and symbols, requirement or design gaps, risks, evidence coverage, and uncertainty.
- A reviewer can distinguish human-confirmed links from agent-discovered links and promote accepted findings through the normal draft review path.
- End-to-end tests cover code-only, product-enabled, and design-enabled workspaces, stale proposals, unavailable sources, and unsupported claims.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/17-validate-feature-proposal.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
