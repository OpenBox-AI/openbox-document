---
title: Alerts
description: "Never miss a policy violation: Set up real-time alerts for trust changes, risky actions, and compliance issues via Slack or email."
llms_description: Configuring and responding to alerts
sidebar_position: 2
tags:
  - observability
  - agent-management
---

# Alerts

The Alerts section highlights agents that need review. Access it from the dashboard's "Agents Requiring Attention" panel.

## Alert Types

### Trust Tier Changes

Triggered when an agent's Trust Score crosses a tier boundary:

- **Downgrade** (e.g., Tier 2 → Tier 3): May indicate policy violations or goal drift
- **Upgrade** (e.g., Tier 3 → Tier 2): Agent demonstrating improved compliance

### Goal Drift Detected

Triggered when the Verify phase detects misalignment:

- Alignment score dropped below threshold (default: 70%)
- Agent actions diverging from stated goals
- Requires investigation in **Agent Detail → Verify** tab

### Policy Violations

Triggered when governance blocks an operation:

- **BLOCK** - Action rejected, agent continues
- **HALT** - Terminates entire agent session
- Review details in **Agent Detail → Adapt → Insights**

### Approval Timeouts

Triggered when HITL requests expire without action:

- Timeout: set per behavioral rule when that rule decides the verdict; when a policy decides the verdict, the agent's approval wait time applies (default 30 minutes). See [Approval Timeout](/trust-lifecycle/authorize/behaviors#approval-timeout)
- Expired approvals result in operation denial
- Review queue in **[Approvals](/approvals)**

### Behavioral Rule Matches

Triggered when multi-step patterns are detected:

- Sensitive data access followed by external API call
- Repeated failed authentication attempts
- Custom patterns defined in behavioral rules

## Alert Actions

For each alert, you can:

| Action | Description |
|--------|-------------|
| **View Agent** | Navigate to agent detail page |
| **Acknowledge** | Mark as reviewed (stays in history) |
| **Create Rule** | Pre-fill a behavioral rule to prevent recurrence |
| **Dismiss** | Remove from active alerts |

## Next Steps

When you see an alert:

1. **[View Agent Details](/dashboard/agents)** - Click the agent to investigate
2. **[Check Goal Alignment (Verify)](/trust-lifecycle/verify)** - If drift is detected
3. **[Review Approvals](/approvals)** - If approvals have timed out
