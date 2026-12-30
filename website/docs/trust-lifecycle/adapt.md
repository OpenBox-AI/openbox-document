---
title: Adapt
description: "Build adaptive trust for AI agents: Automatically adjust policies and permissions based on behavior patterns and changing risk levels."
llms_description: Updating policies based on observed behavior
sidebar_position: 5
tags:
  - trust-scoring
  - hitl
  - policy-authoring
  - observability
---

# Adapt (Phase 5)

The Adapt phase enables trust evolution over time. Review agent-specific approvals and insights to improve governance over time.

Access via **Agent Detail → Adapt** tab.

## Sub-tabs

### Approvals

The **Approvals** sub-tab shows this agent's pending approvals and its decisions from the last 7 days. It updates in real time, and the Adapt tab shows a badge with the number pending.

**Summary Cards**:

- Pending approvals
- Approved (7d)
- Rejected (7d)
- Approval rate

#### Pending Approvals

Pending approval cards show:

- Trust tier
- Semantic action type (for example: `database_delete`, `external_api_call`)
- Triggering rule/reason
- When it was requested and the time left before it expires

Click a card to inspect its input and output.

Actions:
- **Approve** - Allow operation to proceed
- **Reject** - Deny operation. You can also send new input for the workflow ([Patch & Retry](/trust-lifecycle/authorize/patch-and-retry), Temporal only)

If there are no approvals waiting, the page shows an empty state ("No pending approvals found").

#### Approval History

Decisions for this agent from the last 7 days:

| Field | Description |
|-------|-------------|
| **Request** | The operation/request that required approval |
| **Trust Tier** | Trust tier at the time of the request |
| **Decision** | Approved, rejected, or patch requested |
| **Decided By** | User who made the decision |
| **Time** | When the decision was made |

For the organization-wide approval queue, see **[Approvals](/approvals)**.

### Insights

The **Insights** sub-tab summarizes governance learning signals.

**Summary Cards**:

- Violation patterns (last 7 days)
- Tier changes (last 7 days)

The **Policy Suggestions** and **Trust Recovery** cards are not in use yet and show 0. For recovery, see [Trust Recovery Status](#trust-recovery-status).

#### Violation Patterns for This Agent

Aggregated patterns derived from this agent's violations in the last 7 days, including:

| Field | Description |
|-------|-------------|
| **Pattern Name** | Name and type (behavior pattern or guardrail pattern) |
| **Frequency** | How often it occurred |
| **Severity** | Relative severity |
| **Sessions** | Number of sessions involved |
| **Action** | View Details, including links to the affected sessions |

#### Trust Tier History

Trust tier changes for this agent over the last 90 days, including:

- Promotions
- Demotions
- Initial provisioning events with reasons

#### Recent Violations

Shows the most recent violations for this agent, including the event type (for example, `ActivityStarted`), the rule type (for example, `GUARDRAIL`), and the resulting governance decision.

Use **View All Rules** to jump back to Authorize and review the rules that are currently enforcing governance.

#### Trust Recovery Status

Shows how the agent's trust penalties are clearing. Recovery is **session-based, not time-based**: each clean terminal session moves a penalty toward the edge of the rolling window (default: the last 50 terminal sessions) and out of it (see [Trust Scores → Recovery](/core-concepts/trust-scores#recovery)).

Typical indicators include:

- The active penalties, each with its component, amount, impact, and progress
- Sessions until the agent is fully clean

## Next Steps

The Trust Lifecycle is continuous. From here you can:

1. **[Update Governance (Authorize)](/trust-lifecycle/authorize)** - Create or adjust rules
2. **[Re-assess Risk (Assess)](/trust-lifecycle/assess)** - If your agent's capabilities have changed
3. **[Handle Approvals](/approvals)** - Review organization-wide approval queue
