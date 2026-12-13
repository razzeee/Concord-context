---
concord_version: 1
id: qualification-record
type: acceptance-evidence
title: "Workbench qualification at cb225418"
status: archived
owners:
  - razzeee
capabilities:
  - delivery
---

# Workbench qualification at cb225418

The [qualification record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/18-release-qualification.md) reports 721 Vitest tests and 8 Node tests passed on `cb225418`. Vitest skipped 512 tests. The database suites passed 363 API tests and 233 worker tests. Three guest tests skipped.

The browser runs passed 80 tests per theme default with simulated API responses. The isolation and acceptance suites stopped before guest launch.

Repeat the live forge and runner checks on the release candidate. Obtain the independent security assessment and staging restore evidence before the release owner decides. This record covers an earlier revision.
