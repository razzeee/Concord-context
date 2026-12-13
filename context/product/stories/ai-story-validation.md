---
concord_version: 1
id: ai-story-validation
type: story
title: "Validate stories with actual AI"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/po-story-authoring.md
---

# Validate stories with actual AI

## Description

A product contributor can request real evidence-backed story validation, follow the persisted session, inspect feasibility and acceptance-criteria findings, and promote accepted changes through normal draft review.

## Acceptance criteria

- Product story detail or a saved story draft offers validation through the existing proposal-validation session pipeline. The input identifies the story, saved content hash/base revision where applicable, optional parent feature, and pinned available context/code sources. Unsaved browser values are not silently analyzed as saved content.
- The configured Pi Durable adapter receives only authorized, revision-bound evidence. It exposes no shell, write, or general filesystem tools. Provider access uses the existing scoped credential and network policy. No parallel provider client or canned answer substitutes for this pipeline.
- The report covers feasibility, affected code/symbols, acceptance-criteria gaps, requirement/design conflicts, risks, evidence coverage, and uncertainty. It exposes model, provider, adapter, session identity, input revisions/content identity, and timestamps with inspectable evidence references.
- Missing optional design context and unavailable sources are explicit. Draft or repository movement marks results stale for the current proposal. Permission denial, unavailable runtime/provider, failure, cancellation, retry, durable progress, and reload are represented by real session state while manual authoring remains usable.
- Human-confirmed and agent-discovered relationships remain distinguishable. Applying a finding creates or updates a normal draft for preview and policy-controlled publication/review; AI never makes its own findings authoritative.
- Shared-contract and API/session tests cover story origins, input binding, permissions, stale evidence, malformed/unsupported claims, failure, and replay. Deterministic adapter tests are labeled as orchestration tests.
- Run an actual configured Pi Durable/provider validation through the browser, reload its retained session, inspect report evidence against pinned sources, and record model/provider, session URL, revisions/content hash, commands, and results. Preserve evidence without exposing secrets. Mocked or deterministic execution cannot satisfy this criterion.
- Update product-owner usage and acceptance documentation with the real result and remaining limitations. Complete this ticket only when the actual pipeline run has passed; otherwise retain explicit blocker notes and unchecked real-run acceptance.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/po-story-authoring/issues/04-ai-story-validation.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
