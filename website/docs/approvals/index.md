---
title: Approvals
description: "Require human approval for risky AI actions: Build 3-step workflows with automated escalation, Slack notifications, and audit trails."
llms_description: Human-in-the-loop approval workflows
sidebar_position: 5
tags:
  - hitl
  - governance
  - audit
---

# Approvals

The Approvals page is the organization-wide Human-in-the-Loop (HITL) queue. Review and act on pending approval requests.

Access from the sidebar by clicking **Approvals**. The badge shows the number of pending requests.

![Approvals](/img/Approvals.webp)

## Real-Time Updates

The page is socket-driven: new, decided, and expired approvals appear without reloading, and there is no polling fallback. A green indicator shows "Real-time Updates" / "Live". The agent's **Adapt → Approvals** tab updates the same way. **Refresh** is still available to reload the list manually.

## Stats Cards

Five metrics across the top:

| Metric | Description |
|--------|-------------|
| **Pending** | Approval requests awaiting review (orange) |
| **Approved Today** | Requests approved in the last 24h (green) |
| **Rejected Today** | Requests rejected in the last 24h (red) |
| **Expired Today** | Requests that timed out (gray) |
| **Avg Response Time** | Average time to respond with trend indicator |

## SLA Summary

A summary bar shows SLA performance:

- **Within** - Percentage of approvals resolved within SLA target (green)
- **At Risk** - Approaching SLA deadline (orange)
- **Breached** - Exceeded SLA target (red)
- **SLA Target** - Configured target time (default: 5 min)

Click **Analytics** to view detailed SLA analytics.

## Approval Queue

### Status Filter

Use the status dropdown to filter the queue:

- **Pending** - Requests awaiting action
- **Approved** - Recently approved requests
- **Rejected** - Recently rejected requests
- **Expired** - Requests that timed out

### Approval Cards

Each pending approval shows:

| Field | Description |
|-------|-------------|
| **Agent** | Agent name, icon, and Trust Tier badge |
| **Operation** | What the agent is attempting |
| **Rule** | The rule that required approval |
| **Reason** | Why approval was required |
| **Time Pending** | How long it's been waiting |
| **SLA Status** | Within SLA, At Risk, or Breached |

### SLA Indicators

Each card shows SLA status:

- **Green border** - Within SLA target
- **Orange border** - At risk (>80% of SLA time elapsed)
- **Red border** - SLA breached

### Approval Actions

For each pending request:

| Action | Description |
|--------|-------------|
| **View Agent** | Open the agent's **Adapt → Approvals** tab |
| **Details** | View full details of the approval request |
| **Reject** | Reject the operation. Optionally ask the agent to retry with a patched input |
| **Approve** | Allow operation to proceed |

The same decisions are available over the API; see [Decide an Approval (API)](/approvals/decide-api).

## Processing Approvals

### Approving

1. Review the operation details
2. Click **Approve**
3. Confirm
4. The operation resumes

**Result:**
- Activity retries and succeeds
- Event logged in audit trail
- The decision itself does not change the Trust Score

### Rejecting

1. Review the operation details
2. Click **Reject**
3. Optionally tick the patch option and supply a replacement input as JSON (leave it `null` to patch with the original input)
4. Confirm

**Result:**
- Operation is rejected (with the patch option, the agent is asked to retry with your input instead)
- The decision itself does not change the Trust Score; any penalty comes from the triggering rule at evaluation time
- Event logged in audit trail

### When a Request Changes Under You

Your decision applies to the request you were looking at. The dashboard sends the request's expiry time (`approval_expired_at`) back with **Approve**, **Reject**, and a patch. If the request has changed since you opened it, for example the agent asked again and the request was reopened with a new window, nothing is saved and the page shows **"This request changed since you opened it. Review it again."** with a **Dismiss** button. The queue reloads, so review the current request and decide again.

### Decided Requests Stay Decided

A request that has been decided never reappears as **Pending**, and a decided request is not expired afterwards. Decided requests are listed as **Approved** or **Rejected**, and the status filter and the stats cards count each request once, under its own status.

A human approval also holds when the agent reports the second half of the same operation. For example, an agent file write is reported at start and again at completion. If a person approved the start and the same rule would ask again at completion, the approval stands: no second request, no second notification, and the write is not re-approved. A different rule asking at completion opens a new request you can decide. A rejected or expired request is never reopened.

### Timeout

If no action is taken:

- When a [behavioral rule](/trust-lifecycle/authorize/behaviors#approval-timeout) decides the verdict, its **Approval Timeout** sets the expiry (set one on every rule). Approvals raised by a policy, and ties won by the policy, wait the agent's approval wait time (default 30 minutes)
- Request expires and the operation does not proceed
- Appears in "Expired Today" stat

## Filtering

Filter the queue by:

- **Search** - Free text over the agent name and request reason
- **Status** - Pending, Approved, Rejected, Expired
- **Tier** - The agent's Trust Tier at request time
- **Agent** - Specific agent

## Next Steps

1. **[Organization Settings](/administration/organization)** - Manage teams, roles, and organization configuration
2. **[Monitor Sessions](/trust-lifecycle/monitor)** - Review the full session context with [Session Replay](/trust-lifecycle/session-replay) before approving or rejecting
