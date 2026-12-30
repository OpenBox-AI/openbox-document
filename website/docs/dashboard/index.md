---
title: Dashboard
description: "Monitor all your AI agents in one dashboard: View trust scores, active sessions, policy violations, and real-time alerts."
llms_description: Trust overview and organization-wide monitoring
sidebar_position: 3
tags:
  - agent-management
  - observability
---

# Dashboard

The Dashboard provides a real-time overview of your organization's AI governance health. Access it from the sidebar by clicking **Dashboard**.

![Dashboard](/img/Dashboard.webp)

## Navigation

The sidebar navigation includes (items depend on your permissions and plan):

- **Dashboard** - Organization overview (this page)
- **Agents** - Manage and monitor agents
- **Projects** - Repository-to-runtime lineage for governed agents
- **AI Inventory** - Org-wide registry of agents, models, tools, and integrations, including unregistered callers (Gated)
- **Approvals** - Human-in-the-loop queue (shows pending count badge)
- **[Today](/dashboard/today)** - Last 24 hours of safety blocks across developers' coding agents
- **[Protection](/dashboard/protection)** - Devices, coverage map, safety settings, and block lists
- **[Control Library](/dashboard/control-library)** - Shared guardrails, policies, and behavioral rules for your agents
- **[Constraints](/trust-lifecycle/authorize/constraints)** - Written rules for developer agents
- **[Identity & Access](/administration/identity-and-access)** - Roles, access grants, and API-key permissions
- **Organization** - Settings, audit log, webhooks, and security
- **[Billing](/administration/billing-and-plans)** - Plan, evaluations, seats, and spending cap

## Hero Stats

The top of the dashboard displays four key performance indicators for the last 30 days:

| Metric | Description |
|--------|-------------|
| **Total Agents** | Number of registered agents, with how many were added in the last 30 days |
| **Active Sessions** | Sessions in the period, with the change against the average |
| **Violations** | Policy violations in the period, compared with the previous 30 days |
| **Total Cost** | Estimated token and API cost for the last 30 days, compared with the previous 30 days |

When lineage data exists, a second row shows deploys in the last 30 days, the share of deploys that trace to a signed commit, the share of sessions that reach a deployed commit, and the deploy gate pass rate. See [Agent Lineage](/core-concepts/agent-lineage#lineage-view).

## Trust and Enforcement

The cards below the hero stats are described in [Trust Overview](/dashboard/trust-overview):

- **Policy Activity** - Allowed, blocked, and halted rates
- **Governance Feed** - The latest 20 governance events
- **Trust Score** - Org-wide score, tier distribution, and 7-day change
- **Violation Density** - BLOCK and HALT events by day and hour
- **Halted Sessions** - Shown when sessions have halted

## Operations Cards

| Card | What it shows |
|------|---------------|
| **Agent Health Matrix** | Per agent over the last 30 days: success rate, P95 latency, invocations, errors, and cost. Select a row to open the agent. |
| **Agents by Engine** | Donut chart of agents grouped by agent type; agents with no type are listed as **Unknown** |
| **Invocations**, **Token Usage & Cost**, **Sessions Trend** | 30-day charts |

## Adding Agents

Click the **Add Agent** button (top right) to register a new agent.

The agent creation form includes:

- **Groups** and **Icon** selection
- **API Key Generation** (copy once)
- **Initial Risk Assessment** (**[Risk Profile](/trust-lifecycle/assess)**)
- **Attestation** (**[Execution Evidence](/administration/attestation-and-cryptographic-proof)**)

See **[Registering Agents](/dashboard/agents/registering-agents)** for a field-by-field walkthrough.

## Next Steps

From the Dashboard, you'll typically:

1. **[View Agents](/dashboard/agents)** - Click an agent to see its details and configure trust controls
2. **[Review Projects](/dashboard/projects)** - Connect repositories and inspect agent lineage across code, runtime, sessions, and governance snapshots
3. **[Handle Approvals](/approvals)** - Review pending HITL requests when the badge shows pending items
4. **[Add a New Agent](/dashboard/agents/registering-agents)** - Register another agent to bring under the trust layer
