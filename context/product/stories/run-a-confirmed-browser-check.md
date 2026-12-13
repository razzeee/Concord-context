---
concord_version: 1
id: run-a-confirmed-browser-check
type: story
title: "Run a confirmed check and show what happened"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/story-browser-checks.md
---

# Run a confirmed check and show what happened

## Description

Run a confirmed browser check against the pinned disposable preview. A reviewer can open the result on the story and compare the actual observation with the expectation the contributor confirmed.

## Acceptance criteria

- Execute the confirmed action at the chosen viewport on the pinned application revision using disposable fixtures. Show the observation, confirmed expectation, viewport, and both revisions on the correct attempt.
- Report **Passed** for an observed expected outcome, **Failed** for an observed contradiction, and **Blocked** when a required observation cannot be made. Give a concrete reason for a missing contributor fixture, unavailable runner, or unavailable preview.
- Cover selection, confirmation and result review in the story UI. Exercise persistence, disappearance, and the missing contributor fixture with pinned Chromium in a disposable preview.
- A result can be read under story and evidence permissions regardless of thread membership. Even a pass leaves acceptance, story status, and publication unchanged.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/story-browser-checks/issues/03-run-a-confirmed-browser-check.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
