---
concord_version: 1
id: acp-bridge-read-and-stream
type: story
title: "concord-acp stdio bridge — session discovery, replay, and live streaming"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/acp-workbench-bridge.md
  - type: depends-on
    target: workspace-access-tokens-and-bearer-auth.md
---

# concord-acp stdio bridge — session discovery, replay, and live streaming

## Description

A standalone monorepo package (`concord-acp`) lets ACP v1 clients such as T3 Code or Zed connect to a Concord workspace over standard `stdio` JSON-RPC using a **Workspace Access Token**. Developers configure the bridge via environment variables or CLI flags (`CONCORD_URL`, `CONCORD_WORKSPACE_ID`, `CONCORD_TOKEN`), initialize an ACP v1 session, list authorized **Workbench threads** (`session/list`), and load any thread (`session/load`) to replay its transcript and receive live multiplayer SSE updates as `session/update` notifications—while ignoring client local `cwd`, never requesting client filesystem/terminal access, and stripping server worktree path prefixes from tool outputs (per ADR 0001).

## Acceptance criteria

- A new workspace package provides a runnable `concord-acp` stdio CLI and a testable bridge core configured via `CONCORD_URL`, `CONCORD_WORKSPACE_ID`, and `CONCORD_TOKEN` (env vars or CLI flags), writing diagnostics only to `stderr`.
- The bridge speaks strict newline-delimited UTF-8 JSON-RPC 2.0 on `stdin`/`stdout` per ACP v1 (rejecting JSON-RPC batches with `-32600` and `id: null`) and handles `initialize` advertising ACP v1 `session/list` and `session/load` capabilities without relying on client `fs` or `terminal` delegation.
- `session/list` fetches authorized **Workbench threads** for the configured workspace (including collaborative threads and scheduled **Runs**) and returns them in ACP v1 format; authentication failures return clear ACP auth/error responses.
- `session/load` fetches the requested **Workbench thread**, replays its history via `session/update` notifications (`user_message_chunk`, `agent_message_chunk`, `tool_call`, `tool_call_update`), and subscribes to the thread's SSE stream to forward live updates—including turns and events triggered by teammates in the Concord web UI.
- Client-supplied `cwd` is accepted and ignored in favor of Concord's server-side worktree, and server worktree path prefixes are stripped from tool call arguments, file paths, and diff metadata before emitting `session/update` so internal server paths are never leaked.
- Fast stdio protocol tests against a local fake Concord HTTP+SSE server verify framing, `initialize`, `session/list`, `session/load` replay, live multiplayer updates, and path stripping; an end-to-end integration test wires `concord-acp` stdio directly to a live Concord API server.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/acp-workbench-bridge/issues/04-acp-bridge-read-and-stream.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
