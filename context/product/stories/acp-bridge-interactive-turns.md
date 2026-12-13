---
concord_version: 1
id: acp-bridge-interactive-turns
type: story
title: "concord-acp interactive turns — session/new, session/prompt, session/cancel, and model switching"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/acp-workbench-bridge.md
  - type: depends-on
    target: bearer-workbench-write-and-idle-threads.md
  - type: depends-on
    target: acp-bridge-read-and-stream.md
---

# concord-acp interactive turns — session/new, session/prompt, session/cancel, and model switching

## Description

Developers connected to Concord via `concord-acp` can start new idle **Workbench threads** (`session/new`), send user-attributed prompts (`session/prompt`) that stream back assistant responses and tool calls until the turn completes, queue concurrent prompts as `follow-up` turns when a thread is already busy, abort running turns (`session/cancel`), and inspect or switch among authorized workspace agent profiles/models (`workspace_bot` and their own `user_agent`) via ACP `configOptions` and `session/set_config_option`.

## Acceptance criteria

- `session/new` creates a real idle **Workbench thread** in Concord using the workspace's default enabled agent profile, subscribes to its live SSE stream, and returns the real thread ID as `sessionId` along with `configOptions`.
- `session/prompt` posts the prompt to the **Workbench thread** under the token's owning user, streams assistant text, thoughts, and tool calls via `session/update`, and resolves with an ACP v1 `stopReason` (`end_turn`, `cancelled`, etc.) once the turn finishes.
- Sending `session/prompt` while a turn is already running on the **Workbench thread** (for example, started by another user in the web UI or a scheduled **Run**) submits the message with `mode: "follow-up"` and resolves once the thread returns to idle.
- `session/cancel` invokes Concord's thread abort endpoint and resolves the in-flight `session/prompt` with `stopReason: "cancelled"`.
- `session/new` and `session/load` expose enabled profiles/models the token's user is authorized to use (`workspace_bot` plus their own `user_agent`) as an ACP `configOptions` selector (`category: "model"`), and `session/set_config_option` applies the chosen profile/model to subsequent prompts.
- Read-only (`workbench:read`) tokens receive clean ACP permission errors on `session/new`, `session/prompt`, `session/cancel`, and `session/set_config_option`.
- Stdio protocol tests against a fake Concord server and an end-to-end integration test against a live Concord API server verify `session/new`, `session/prompt` (idle and busy `follow-up`), `session/cancel`, `session/set_config_option`, and read-only token rejection.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/acp-workbench-bridge/issues/05-acp-bridge-interactive-turns.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
