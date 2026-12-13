---
concord_version: 1
id: keep-code-review-on-pi-durable
type: decision
title: "Keep code review on Pi Durable"
status: active
owners:
  - razzeee
capabilities:
  - product
---

# Keep code review on Pi Durable

Concord keeps its Pi Durable reviewer for code reviews and rechecks. AgentsView indexes their sanitized conversations as separate runs without anyone opening Workbench. We ruled out RevEngine because it does not use Pi and would need a separate transcript integration for its runs to appear in AgentsView.

[Original decision](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/docs/adr/0002-keep-code-review-on-pi-durable.md)
