---
title: Audit Log
description: "Track every change in your organization: Complete audit trail of policy updates, user actions, and permission changes with export."
llms_description: Full org-level audit log reference
sidebar_position: 1
tags:
  - audit
  - compliance
---

# Organization Audit Log

Complete activity history across all agents and users.

Access via **Organization → Audit Log** tab. Changes to people, roles, and access grants are also listed in the [Identity & Access](/administration/identity-and-access) audit log.

---

## Table Columns

Each audit log entry is displayed with the following columns:

| Column | Description |
|--------|-------------|
| **Timestamp** | Date and time of the event (e.g., "Feb 13, 10:28:22 AM") |
| **Event Type** | Category badge (e.g., Guardrail Change, Policy Change) |
| **Actor** | Email of the user or system that performed the action |
| **Action** | Description of what happened (e.g., "Created guardrail for agent") |
| **Result** | Outcome badge — **Success**, **Failed**, **Denied**, **Warning**, **Approved**, or **Allowed** |
| **Details** | Eye icon to view the full event detail |

---

## Event Type Categories

Use the **All Event Types** dropdown to filter by category:

| Category | What It Covers |
|----------|---------------|
| **Agent Operations** | Agent created, updated, retired, or its runtime status changed |
| **Policy Changes** | OPA policy created, updated, deleted, enabled, or disabled |
| **User Actions** | User added, or members removed |
| **Security Events** | API keys, agent identity, Identity Bridge, and identity provider changes, and audit exports |
| **System Events** | Organization settings, webhook, SSO, and AI Inventory changes |
| **Compliance Events** | Compliance activity and data-retention deletions |

:::note Not in this log
Approval decisions, sign-ins, and Control Library changes are not recorded here. See [Approvals](/approvals) for decisions and **Identity & Access → Audit log** for access changes.
:::

---

## Filtering & Search

### Search

Use the **Search audit events…** bar to perform free-text search across event descriptions, actor emails, and action text.

### Event Type Filter

Click the **All Event Types** dropdown and select a category to narrow results to a specific event type.

### Time Range Filter

Click the time range dropdown to select a window:

- **Last 24 Hours** (default)
- **Last 7 Days**
- **Last 30 Days**

**Custom Range** is listed but has no date fields yet. To get a custom range, use [Export](#export).

---

## Event Detail Modal

Clicking the eye icon on any row opens the **Audit Event Details** modal with full event information and metadata.

### Event Overview

| Field | Description |
|-------|-------------|
| **Timestamp** | Date and time of the event |
| **Result** | Outcome of the action (e.g., success, failed, denied) |
| **Actor** | Email of the user who performed the action |
| **Action** | Human-readable description of what happened |
| **Resource Type** | Type of resource affected (e.g., guardrail, policy, agent) |

### Request Details

Shows the HTTP request that triggered the event:

- **Method and path** — e.g., `PUT /agent/{agent_id}/guardrails/{guardrail_id}`
- **Request Body** — Full JSON payload sent in the request
- **Response** — Full JSON response returned by the server

### Technical Information

| Field | Description |
|-------|-------------|
| **Event ID** | Unique identifier for this audit event |
| **Organization ID** | Organization where the event occurred |
| **Actor ID** | Unique identifier of the user who performed the action |

---

## Export

Click the **Export Log** button in the top-right corner to export audit log data.

1. Click **Export Log**
2. Enter an export name (required)
3. Select a time range (presets: Last 24 Hours, Last 7 Days, Last 30 Days, This Month, or a custom range with start and end dates)
4. Select at least one event type to include. The export offers the six categories above, so events of other types are left out
5. Click **Queue Export**

Exports are processed in the background. The export history lists each export with its status (**Pending**, **Processing**, **Completed**, or **Failed**). A completed export can be downloaded as **CSV** or deleted.

---

## Related

- **[Compliance & Audit](/administration/compliance-and-audit)** — Overview of audit trails and evidence collection
- **[Attestation & Cryptographic Proof](/administration/attestation-and-cryptographic-proof)** — How session events are cryptographically signed
