---
title: Trust Overview
description: "See your organization's trust health: Aggregate trust scores, compliance rates, and risk trends across all AI agents in one view."
llms_description: Aggregate trust view across all agents
sidebar_position: 1
tags:
  - trust-scoring
  - observability
  - agent-management
---

# Trust Overview

The Trust Overview is the trust and enforcement half of the [Dashboard](/dashboard): the organization **Trust Score** card and the **Policy Activity**, **Governance Feed**, and **Violation Density** cards beside it. All of them cover the last 30 days unless noted.

## Trust Score

The **Trust Score** card is an org-wide score from 0 to 100 built from the **current trust tier** of each agent, not an average of agent scores: agents in higher tiers count more, and a Tier 4 agent counts nothing. The card reads at most 50 agents, best tier first, so in an organization with more than 50 agents the lowest-tier agents are not included. An agent with no tier counts as Tier 2.

| Element | What it shows |
|---------|---------------|
| **Score today** | The org-wide score, out of 100 |
| **vs 7d ago** | Change since seven days ago, up or down |
| **Sparkline** | The score for each of the last 30 days; days with no tier data leave a gap |
| **Distribution bar** | How many agents are in each tier, as a count and a percentage |
| **Insight line** | How many agents improved and how many worsened in the last 7 days, or "Insufficient tier data." |

With no agents, the card reads "No agents yet."

### How an agent's score is built

Each agent's own Trust Score, which decides its tier, combines three components:

```
Agent Trust Score = (Risk Profile Score × 40%) + (Behavioral × 35%) + (Alignment × 25%)
```

| Component | Weight | Source |
|-----------|--------|--------|
| **Risk Profile** | 40% | Initial risk assessment (configured at agent creation) |
| **Behavioral** | 35% | Runtime compliance with policies and rules |
| **Alignment** | 25% | Goal alignment consistency |

See [Trust Scores](/core-concepts/trust-scores) and [Trust Tiers](/core-concepts/trust-tiers).

## Policy Activity

Three gauges for the last 30 days, each with the number of events behind it:

| Gauge | Typical range shown |
|-------|---------------------|
| **Allowed rate** | At least 95% |
| **Blocked rate** | At most 2% |
| **Halted rate** | At most 1% |

A falling allowed rate means governance is interfering with normal agent work more than usual. A high blocked or halted rate is enforcement working, so it is not coloured as bad; the card only notes "above typical". With no events the card says there were none in the window.

## Governance Feed

The latest 20 governance events across the organization. Each row shows the agent, how long ago it happened, the verdict (**Allowed**, **Blocked**, or **Halted**), and the policy and reason when there is one. Deploy decisions and governed dev sessions carry their own **Deploy** and **Dev session** mark. With nothing recent it reads "All clear — no recent governance events".

## Violation Density

A heat map of **BLOCK** and **HALT** events by day of week and hour of day for the last 30 days. Use it to see when enforcement concentrates. Hover a cell for the count.

## Halted Sessions

When any session has halted, a **Halted Sessions** table appears below the charts (it stays hidden when there are none). Each row shows the agent, session ID, type (**Policy**, **Behavioral**, or **3 Strikes**), the halt reason, last event, and time. Select **View Session** to open [Session Replay](/trust-lifecycle/session-replay).

## Next Steps

1. **[View Alerts](/dashboard/alerts)** - See agents that need attention
2. **[Drill into Agents](/dashboard/agents)** - Click any agent to view details and configure trust controls
