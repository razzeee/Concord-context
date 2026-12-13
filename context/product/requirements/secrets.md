---
concord_version: 1
id: secrets
type: requirement
title: "Keep private values out of shared records"
status: proposed
owners:
  - razzeee
capabilities:
  - product
---

# Keep private values out of shared records

Redact Penpot callback URLs and command secrets in logs, receipts and audit events. Supply a command secret as a sealed file for that command alone.
