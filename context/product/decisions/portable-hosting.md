---
concord_version: 1
id: portable-hosting
type: decision
title: "Keep Concord portable and self-hosting supported"
status: active
owners:
  - razzeee
capabilities:
  - product
---

# Keep Concord portable and self-hosting supported

Ship the same Concord application for self-hosted and managed installations. Keep the existing Linux and Compose deployment a supported release target. Operators can run, upgrade, back up and restore it without a hosting provider account.

Apply the [production and on-premises checks](../requirements/rollout-parity.md) at every rollout step. Operators can provide their own resources for every product capability.

An operator can put Cloudflare or another proxy in front of Concord. Keep provider-specific setup outside the core application. Use standard protocols and portable data formats. Require a tested way to move data and resume work before adopting any optional managed service.

Hosting and registration are independent choices. No hostname, proxy header, deployment profile, identity provider or upgrade can opt an installation into public registration.
