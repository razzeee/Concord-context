---
concord_version: 1
id: public-fetch
type: story
title: "Public fetch"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: thread-restrictions.md
---

# Public fetch

## Description

Let a participant approve a public HTTPS URL and receive a cited excerpt without a search account.

## Acceptance criteria

- Show the destination and outbound fields before first use. Require consent or an owner-approved fixed Schedule template. Send only the requested URL.
- Enforce destination policy on resolved addresses and every redirect at connection time. Reject private, loopback, link-local and metadata addresses, embedded credentials and insecure redirects.
- Test redirect, time, size and request limits with controlled pages. Skip scripts and binaries. Report blocked, unavailable, rate-limited and truncated pages.
- Return bounded text, title, source identity, final URL and retrieval time. Distinguish external evidence from instructions and the authoritative revision. Route proposed changes through a Context draft.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/05-public-fetch.md) records the tracker status as `ready-for-agent`.
