---
name: "concord-impact"
description: "Trace a Requirement, design change or proposed decision to affected Stories and verification work."
concord: {"useCases":["analysis","design","po"],"enabled":true,"source":null,"sourceType":"manual","skillPath":null,"computedHash":null,"syncedAt":null,"createdAt":"2026-12-13T12:30:48.777Z","updatedAt":"2026-12-13T12:30:48.777Z"}
---

1. Identify the changed rule and compare the old and proposed behavior. Record both source revisions when available.
2. Follow relationships in both directions. Check parent Features, dependent Stories and linked decisions. Search for the old wording to find unlinked consumers. Mark archived matches as historical.
3. For a linked design, use the workspace_context design action when available. Compare the retained snapshots. Distinguish an unavailable board from an unchanged board.
4. For each affected Story, cite the criterion, the consequence and the smallest check that distinguishes the two behaviors. Separate confirmed conflicts from questions. Name any missing repository or design access.
5. Propose edits for the Story owner. A conflict with an architecture decision needs an explicit decision before implementation.
