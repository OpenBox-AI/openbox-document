---
title: Organization
description: "Configure your organization settings: Manage teams, members, SSO, and notification settings in one place for all your AI agents."
llms_description: Managing your OpenBox organization
sidebar_position: 8
tags:
  - agent-management
  - audit
---

# Organization

Manage your organization's teams, members, and settings. Roles, access grants, and API-key permissions are covered in [Identity & Access](/administration/identity-and-access). Access from the sidebar by clicking **Organization**.

![Organization](/img/Organization.webp)


## Teams

Organize agents and members into teams for access control. See [Teams](./teams) for the full reference.

## Resource Catalog

Declare the business resources (APIs, databases, queues) that the [Agent IAM Gate](/trust-lifecycle/authorize/agent-iam-gate) checks operations against, and grant agent roles on each one. See [Resource Catalog](/dashboard/resource-catalog) for the full reference.

## Members

### Adding Members

1. Go to **Organization → Members**
2. Click **Create User**
3. Enter user details and select a role
4. To assign a team, edit the user after creation and select a team

:::note
Team assignment is only available for non-administrator roles (e.g., Developer, Viewer). Organization-level admins have access across all teams.
:::

## Permissions

Configure what each role can access and modify within the organization. Go to **Organization → Permissions**.

| Role | Permissions |
|------|-------------|
| **Admin** | Can manage all teams, agents, policies, organization settings, and resource catalog grants across every team |
| **Developer** | Can create and manage agents within assigned teams, and grant agent roles on resources their team owns. Cannot modify organization settings |
| **Viewer** | Can view agents, logs, reports, and the resource catalog. Cannot make any modifications |

## Platform Operations

Manage the developer-facing webhooks subscription API, platform management API keys, and feature flags. See [Platform Operations](/administration/platform-operations) for the full reference, including how these differ from an agent's own API key and from the notification integrations below.

## Identity Bridge

Optionally connect an identity provider so trust incidents are emitted as CAEP signals over the Shared Signals Framework. Off by default for every organization; new connections start in **Monitor Mode** and send nothing live until you opt in. See [Identity Bridge](/administration/identity-bridge) for the full reference.

## Settings

### General

- Organization name and logo
- Default timezone
- Notification preferences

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

- Date range
- Event type
- User
- Agent
- Team

See [Audit Log](/administration/organization-audit-log) for details.

## Next Steps

1. **[View Audit Log](/administration/organization-audit-log)** - See detailed activity history and export for compliance
2. **[Compliance](/administration/compliance-and-audit)** - Use audit trails and attestation evidence for auditors
