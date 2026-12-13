---
name: "concord-review"
description: "Review a pull request against its Story or recheck an earlier PR code-review finding after a push."
concord: {"useCases":["review"],"enabled":true,"source":null,"sourceType":"manual","skillPath":null,"computedHash":null,"syncedAt":null,"createdAt":"2026-12-13T12:30:48.777Z","updatedAt":"2026-12-13T12:30:48.777Z"}
---

1. Identify the repository, base, current head and Story revision. Inspect the diff and relevant callers. Say which files or checks were unavailable.
2. Compare each changed behavior with the acceptance criteria. For a permission change, check direct requests as well as visible controls. For a shared edit, check a concurrent update and recovery after interruption.
3. Report concrete regressions in severity order. Give a file and line, triggering state, consequence and a check that would reproduce it. Keep product questions separate.
4. For a Recheck, read the original finding and test the original scenario at the new head. State whether the concern persists, with the reason. Leave closure to the reviewer.
5. Re-read the head before relying on CI or reporting readiness. If it moved, mark the previous assessment stale. Keep the report in the thread unless asked to post it.
