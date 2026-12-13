---
name: "concord-verify"
description: "Check Story acceptance criteria in a disposable preview and record reproducible evidence."
concord: {"useCases":["design","review","implementation"],"enabled":true,"source":null,"sourceType":"manual","skillPath":null,"computedHash":null,"syncedAt":null,"createdAt":"2026-12-13T12:30:48.777Z","updatedAt":"2026-12-13T12:30:48.777Z"}
---

1. Pick one criterion and identify the application revision, fixture, role, viewport and expected observation. Use a disposable account. Keep real credentials and customer records out of screenshots.
2. Use the Story Browser check when available. Confirm the preview and criterion before starting. If the runner, fixture or permission is missing, record Blocked with the prerequisite.
3. Exercise the action through each supported entry point. For a reversible change, undo it and verify the restored state. For shared state, observe a second participant and test a stale edit. Check relevant desktop, narrow, keyboard and theme variants.
4. Record expected and actual behavior, revision, viewport and evidence reference. Use Failed for an observed mismatch and Passed only for the tested condition. Preserve prior attempts on retry. Distinguish manual observations from a recorded Browser check.
5. Leave product acceptance to the reviewer.
