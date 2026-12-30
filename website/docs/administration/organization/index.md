---
title: Organization
description: "Configure your OpenBox organization: settings, audit log, webhooks, and security including SSO and MFA for all your AI agents."
llms_description: Managing your OpenBox organization
sidebar_position: 8
tags:
  - agent-management
  - audit
---

# Organization

The Organization page has four tabs: **Settings**, **Audit Log**, **Webhooks**, and **Security** (webhooks, SSO, and MFA appear when your plan includes them). Access it from the sidebar by clicking **Organization**.

![Organization](/img/Organization.webp)


## Groups (formerly Teams)

Teams are now groups, under **Identity & Access → Directory → Groups** rather than the Organization page. See [Groups](./teams) for the full reference.

## People, Roles, and API Keys

Members, roles, access grants, and API keys are managed under **Identity & Access**. To add a user, open **Identity & Access → Directory → People** and click **Add user**. See [Identity & Access](/administration/identity-and-access). Declared business resources and agent role grants are in the [Resource Catalog](/dashboard/resource-catalog).

## Platform Operations

Manage the developer-facing webhooks subscription API, platform management API keys, and feature flags. See [Platform Operations](/administration/platform-operations) for the full reference, including how these differ from an agent's own API key and from the notification integrations below.

## Identity Bridge

Optionally connect an identity provider so trust incidents are emitted as CAEP signals over the Shared Signals Framework. Off by default for every organization; new connections start in **Monitor Mode** and send nothing live until you opt in. See [Identity Bridge](/administration/identity-bridge) for the full reference.

## Settings

### General

- **Organization Name**
- **Primary Domain**

### Integrations

:::info 🆕 Coming soon
Organization-level notification integrations are in development. This section will be updated with setup steps once available.
:::

Planned outbound notification integrations:

| Integration | Purpose |
|-------------|---------|
| **Slack** | Approval notifications |
| **PagerDuty** | Critical alerts |
| **Datadog** | Metrics export |
| **Splunk** | Log forwarding |
| **Webhooks** | Custom notification destinations |

:::note 🆕
This "Webhooks" integration sends notifications to a URL you provide; it isn't the same as the developer-facing event-subscription API. See [Platform Operations → Webhooks](/administration/platform-operations#webhooks-event-subscription-api) for that.
:::

### Billing

Plan, usage, seats, spending cap, and invoices are on the **Billing** page in the sidebar. See [Billing & Plans](/administration/billing-and-plans).

## Audit Log

View all organization activity:

| Event Type | Examples |
|------------|----------|
| **Authentication** | Login, logout, failed attempts |
| **Members** | Invites, role changes, removals |
| **Agents** | Created, updated, deleted |
| **Policies** | Created, updated, deleted |
| **Approvals** | Approved, rejected, expired |
| **Settings** | Configuration changes |

### Filtering

Filter audit log by:

- Search text
- Event type
- Time range

See [Audit Log](/administration/organization-audit-log) for details.

## Next Steps

1. **[View Audit Log](/administration/organization-audit-log)** - See detailed activity history and export for compliance
2. **[Compliance](/administration/compliance-and-audit)** - Use audit trails and attestation evidence for auditors
