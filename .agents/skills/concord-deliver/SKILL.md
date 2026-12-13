---
name: "concord-deliver"
description: "Implement an agreed Story in a Workbench thread and prepare a reviewable change."
concord: {"useCases":["implementation"],"enabled":true,"source":null,"sourceType":"manual","skillPath":null,"computedHash":null,"syncedAt":null,"createdAt":"2026-12-13T12:30:48.777Z","updatedAt":"2026-12-13T12:30:48.777Z"}
---

1. Confirm the Story ID, context revision, application repository and base commit. Check the application for an existing implementation and inspect outstanding changes. If every criterion already holds, report the evidence instead of making a cosmetic diff.
2. Map each unmet criterion to the smallest observable check. For a bug, reproduce the failure first. Change only the application files needed for that outcome. Preserve other participants' edits.
3. Use request_command when a command needs runner approval. Explain the command and intended result. Later edits need a new capture. If the run appears interrupted, inspect its existing receipt before requesting another run.
4. Follow the application checks. Inspect the final diff for unrelated files and secrets. Map each criterion to its result and tested revision. Name any check still blocked.
5. Return the branch, diff summary and remaining decisions. When authorized to open a pull request, link it to the Story and verify the head. A new push invalidates earlier head-specific results.
