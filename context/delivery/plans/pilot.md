---
concord_version: 1
id: pilot
type: plan
title: "First delivery with Concord"
status: proposed
owners:
  - razzeee
capabilities:
  - delivery
relationships:
  - type: depends-on
    target: ../../product/journeys/story-to-acceptance.md
  - type: depends-on
    target: ../../product/stories/copy-review-revision.md
---

# First delivery with Concord

## Prepare

Connect both repositories and verify the indexed revisions. Use a supported Git host for the application. Check the [proposed Story](../../product/stories/copy-review-revision.md) against the current UI. Confirm the owner and acceptance criteria before implementation.

## Deliver

Start a Workbench thread on a new branch. Record the base commit and inspect the diff. Run the affected tests and verify the clipboard outcome with a keyboard on desktop and a narrow screen. Attach the pull request and CI result for the exact head. Ask a second person to review it.

## Close the loop

After an authorized merge, record the merged revision, the deployed revision and the result for each criterion. Record any manual handoff, the reason and the time it took. Keep missing checks visible. A merge alone cannot establish that the deployed change works.
