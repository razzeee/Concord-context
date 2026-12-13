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

## What belongs in Concord

Before adding a subsystem, name the Concord workflow that needs it now. Check whether an existing component or standard protocol covers the need and how self-hosters can supply the service independently. If only the hosted operator needs it, record an operational task.

Concord administers accounts, organizations, workspaces, registration, runners and moderation. It enforces permissions, application rate limits and fair scheduling, and keeps audit history. Operators provision and update servers, maintain databases, terminate TLS, run reverse proxies and handle network attacks. They collect and retain structured logs, monitor infrastructure and storage capacity, track costs and operate any external status page. Keep secrets and private content out of logs.

Concord authenticates users and links accounts. Configured identity providers handle enterprise authentication policies and workforce provisioning. Concord prepares transactional messages for operator-provided SMTP and displays configurable links to operator-published legal information.

Git hosts administer repositories, access, branch protection and advanced fork settings. Concord checks provider permissions and coordinates authorized contribution and review actions. AgentsView provides session analytics from sanitized events. Concord retains the history and usage records its workflows need.
