---
title: Trust Scores
description: "How do AI agent trust scores work? Real-time risk calculation using 5 behavioral factors, policy violations, and execution history."
llms_description: How OpenBox quantifies agent trustworthiness
sidebar_position: 1
tags:
  - trust-scoring
  - risk-assessment
---

# Trust Scores

The Trust Score is a 0-100 metric representing an agent's trustworthiness based on its configuration and behavior.

## Calculation

```
Trust Score = (Risk Profile Score × 40%) + (Behavioral × 35%) + (Alignment × 25%)
```

| Component | Weight | Source | Range |
|-----------|--------|--------|-------|
| **Risk Profile Score** | 40% | Risk scoring (Assess phase) | 0-100 |
| **Behavioral** | 35% | Policy compliance (Authorize + Monitor) | 0-100 |
| **Alignment** | 25% | Goal consistency (Verify phase) | 0-100 |

## Components

### Risk Profile Score (40%)

Based on the agent's inherent risk profile:

- Configured at agent creation
- 14 parameters across three weighted categories: Base Security (25%), AI-Specific (45%), Impact (30%)
- Produces an **Risk Profile Score (0–100)** and a **Risk Tier (1–4)**
- Static unless re-assessed
- Higher score = lower inherent risk

### Behavioral Score (35%)

Based on runtime compliance:

- Behavioral Compliance component starts at 100 for new agents
- Violations affect the Behavioral Compliance component (35% weight), not Trust Score directly
- Increases with compliant behavior
- Updated continuously

**Factors:**

Penalty to Behavioral Compliance component:

- Minor violation: -5 pts (→ -1.75 pts Trust Score)
- Major violation: -15 pts (→ -5.25 pts Trust Score)
- Critical violation: -25 pts (→ -8.75 pts Trust Score)

### Alignment Score (25%)

Based on goal consistency:

- Starts at 100 for new agents
- Updated per session based on goal alignment checks
- Uses LLM evaluation (configurable)

**Calculation per session:**

```
Session Alignment = avg(operation_alignment_scores)
Overall Alignment = weighted_avg(recent_sessions, decay=0.95)
```

## Score Ranges

| Trust Score | Trust Tier | Label | Description |
|-------------|-----------|-------|-------------|
| **90 – 100** | Tier 1 | Trusted | Long history of compliance, minimal constraints |
| **75 – 89** | Tier 2 | Confident | Generally compliant, standard policies |
| **50 – 74** | Tier 3 | Monitor | New agents or recovering, enhanced controls |
| **25 – 49** | Tier 4 | Restrict | Pattern of non-compliance, strict governance + HITL |
| **0 – 24** | Untrusted | Decommission | Agent suspended, cannot operate |

## Score Display

<div style={{textAlign: 'center'}}>
  <img src="/img/TrustScoreCard.webp" alt="Trust Score Display" width="400" />
  
  *Trust Score card on the Assess tab, showing the score, tier badge, and component breakdown.*
</div>



**Color coding:**

| Tier | Color |
|------|-------|
| Tier 1 (90 – 100) | Green |
| Tier 2 (75 – 89) | Blue |
| Tier 3 (50 – 74) | Orange |
| Tier 4 (25 – 49) | Red |
| Untrusted (0 – 24) | Dark Red |

## Score Evolution

### New Agents

```
Initial Trust Score:
├── Risk Profile: (from risk profile) × 40%
├── Behavioral: 100 × 35% = 35
├── Alignment: 100 × 25% = 25
└── Total: varies by risk profile
```

Behavioral and Alignment components start at 100 for new agents. Overall Trust Score depends on the Risk Profile score.

Example: Risk Profile Score = 98, Behavioral = 100, Alignment = 100
→ Trust Score = (98 × 0.40) + (100 × 0.35) + (100 × 0.25) = 99.2 → TIER 1

### Over Time

The score changes as sessions finish. A violation adds a penalty to the Behavioral component (goal-drift penalties go to Alignment); later clean sessions push that penalty out of the rolling window (see Recovery below), and the score rises again.

### Recovery

Trust recovery is **session-based, not time-based**. Idle time does not raise a score, and no scheduled job adds points.

Each penalty is tied to the session that caused it. OpenBox looks at a rolling window of the agent's most recent terminal sessions (completed, failed, blocked, or halted). A multi-segment conversation counts as one slot. Every new terminal session moves the window forward by one, so a penalty ages toward the edge of the window with each clean session and stops counting once it falls out.

| Setting | Value |
|---------|-------|
| Window size | Last **50** terminal sessions by default |
| Configurable range | **1 – 500** per agent |

A new violation inside the window adds a fresh penalty, so recovery is only as fast as the agent stays clean. The recovery status for an agent reports `next_clearance_in` and `fully_clean_in` **in sessions**: how many more sessions until the next penalty clears, and until all penalties have cleared.

Other inputs still matter for the components themselves: an approval decision itself does not change the score (any penalty comes from the rule that triggered it), and consistent goal alignment keeps the Alignment component high.

## Related

- **[Trust Tiers](/core-concepts/trust-tiers)** - How scores map to trust controls
- **[Assess Phase](/trust-lifecycle/assess)** - Configure the Risk Profile component
- **[Adapt Phase](/trust-lifecycle/adapt)** - Watch trust evolve over time
