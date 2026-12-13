---
name: "concord-story"
description: "Capture a bug, refine a Story, or convert an analysis finding into a proposed context draft."
concord: {"useCases":["po","analysis"],"enabled":true,"source":null,"sourceType":"manual","skillPath":null,"computedHash":null,"syncedAt":null,"createdAt":"2026-12-13T12:30:48.774Z","updatedAt":"2026-12-13T12:30:48.774Z"}
---

1. Search for the outcome and the affected Feature. Compare matching Stories with current behavior. Reuse an existing Story when the outcome matches. If it is archived, cite it as history and explain the new gap.
2. Name the affected person, the action and what they should observe. For a bug, include the shortest reproduction, expected result and observed result. Remove private data.
3. Use one Description and one Acceptance criteria section. Give each criterion a starting state, action and observable result. Separate failure and recovery so a reviewer can check them independently. Link at most one parent Feature.
4. Preserve stable IDs, owners, unrelated Markdown and relationships. Check the target repository and base revision. If another contributor has edited the Story, reconcile the diff before saving.
5. Return the draft link or the exact proposed text when drafting is unavailable. Identify unresolved product choices. Leave publication to the workspace policy and the requested review.
