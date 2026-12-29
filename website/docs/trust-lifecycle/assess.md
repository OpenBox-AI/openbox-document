---
title: Assess
description: "Assess AI agent risk before execution: Evaluate behavior, check policy compliance, calculate trust scores in real-time at runtime."
llms_description: Evaluating agent behavior and risk posture
sidebar_position: 1
tags:
  - risk-assessment
  - trust-scoring
  - agent-management
---

# Assess (Phase 1)

The Assess phase establishes baseline trust by evaluating the agent's inherent risk. This is primarily configured at agent creation and can be updated as capabilities change.

Access via **Agent Detail → Assess** tab.

## Risk Profile Configuration

The Risk Profile evaluates risk across three categories:

### Categories

- **Base Security** (5 params, 25%)
- **AI-Specific** (5 params, 45%)
- **Impact** (4 params, 30%)

### Parameters

- Base Security: `attack_vector`, `attack_complexity`, `privileges_required`, `user_interaction`, `scope`
- AI-Specific: `model_robustness`, `data_sensitivity`, `ethical_impact`, `decision_criticality`, `adaptability`
- Impact: `confidentiality_impact`, `integrity_impact`, `availability_impact`, `safety_impact`

## Risk Profiles

Pre-configured profiles simplify Risk Profile setup:

| Preset | Typical use |
|--------|-------------|
| **Level 1 - Minimal Risk** | Read-only access, internal research, no external APIs |
| **Level 2 - Low Risk** | Internal automation, limited writes, monitored external calls |
| **Level 3 - Medium Risk** | Customer data access, external API calls, financial reads |
| **Level 4 - High Risk** | Production admin, financial writes, PII access |

Higher Risk Profile Score = lower inherent risk = higher Trust Score ceiling.

## Viewing Current Assessment

The Assess tab shows:

### Trust Score

The **Trust Score** card displays:

- The current **Trust Score** (0-100) and its Trust Tier: Tier 1 (90-100), Tier 2 (75-89), Tier 3 (50-74), Tier 4 (25-49), or Untrusted (0-24)
- The three components and their weights:
  - BASE (the Risk Profile Score) × 40%
  - Behavioral Compliance × 35%
  - Alignment Consistency × 25%
- When the score was last updated

### Risk Profile Category Breakdown

The **Risk Profile Breakdown** card shows each category's weighted contribution, its risk level as a percentage, and the value chosen for each parameter. A lower contribution means lower risk.

| Category | Weight | Contribution out of |
|----------|--------|---------------------|
| **Base Security**: attack surface and classic security factors | 25% | 5.00 |
| **AI-Specific Risk**: model behavior, sensitivity, and criticality | 45% | 9.00 |
| **Impact Assessment**: confidentiality, integrity, availability, and safety impact | 30% | 6.00 |

### Trust Score Impact

Example for a low-risk agent:

```
Trust Score Calculation:
  BASE (Risk Profile):    98 × 40% = 39.2
  Behavioral Compliance: 100 × 35% = 35.0
  Alignment Consistency: 100 × 25% = 25.0
  ─────────────────────────────────
  Trust Score:            99.2 → Tier 1
```

New agents start with 100% behavioral and alignment scores. Trust tier may decrease based on runtime violations and goal drift.

### Assessment History

A paged table of past evaluations, with a **Refresh** button. Columns:

- Date, Trust Score, and Trust Tier
- BASE, Behavioral, and Alignment component values
- Change from the previous score
- Trigger (what caused the evaluation) and who or what evaluated it

### Trust Score History

A line chart of trust score over time with selectable ranges: 7d, 30d (default), 90d, and 1y.

A legend shows the tier ranges, and hovering a point shows the tier at that time.

### Events Affecting Trust Score

A paged list of score-impacting events. Each entry shows whether the score increased, decreased, or was initialized, the change in points, the score before and after, any tier change, the reason, and the date.

## Re-Assessment

Trigger a re-assessment when:

- Agent capabilities change (new data sources, APIs)
- Business context shifts (more critical role)
- Compliance requirements change
- After significant incidents

To change the risk level, go to **Agent Detail → Settings → Risk Configuration**, select a level, and click **Update Risk Level**.

## Next Phase

Once you've assessed your agent's risk profile:

→ **[Authorize](/trust-lifecycle/authorize)** - Configure guardrails, policies, and behavioral rules to control what your agent can do
