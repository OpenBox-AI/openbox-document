---
title: Trust Tiers
description: "What are trust tiers, which score ranges do they cover, and how do I use an agent's tier in my policies?"
llms_description: Trust tier score ranges and using tiers in policies
sidebar_position: 2
tags:
  - trust-scoring
  - risk-assessment
  - governance
---

# Trust Tiers

Trust Tiers translate the numeric Trust Score (0-100) into five bands. A tier describes the trust level only. What happens to an agent at a given tier is decided by your organization's [policies](/trust-lifecycle/authorize/policies), which can read the tier.

## Tier Definitions

Tier 1 is the highest trust.

| Tier | Trust Score | In policies |
|------|-------------|-------------|
| **Tier 1** | 90 – 100 | `input.trust_tier == 1` |
| **Tier 2** | 75 – 89 | `input.trust_tier == 2` |
| **Tier 3** | 50 – 74 | `input.trust_tier == 3` |
| **Tier 4** | 25 – 49 | `input.trust_tier == 4` |
| **Untrusted** | 0 – 24 | `input.trust_tier == 0` |

Untrusted is tier `0`, so a check such as `input.trust_tier <= 2` also matches Untrusted agents. Handle it explicitly.

## Tier Transitions

### Downgrade (Immediate)

Agents are immediately downgraded when Trust Score crosses lower bound:

```
Trust Score drops from 76 to 74
→ Immediate downgrade: Tier 2 → Tier 3
→ The agent's tier in policy input changes to 3
```

### Upgrade (Immediate)

Agents are immediately upgraded when Trust Score crosses upper bound.

```
Trust Score rises from 74 to 76
→ Immediate upgrade: Tier 3 → Tier 2
```

Tier changes are pushed to the dashboard in real time. Both directions are symmetric — no stabilization periods or cooldowns. Trust recovery is earned through clean sessions pushing penalties out of the rolling window, not granted by idle time.

## Using Tiers in Policies

The platform adds `trust_tier` (and `risk_tier`, an alias with the same value) and `trust_score` to the top level of the policy input, when available. The activity name is `input.activity_type`.

```rego
package openbox

default result = {"decision": "ALLOW", "reason": null}

# Untrusted agents (tier 0) are blocked.
result := {"decision": "BLOCK", "reason": "Untrusted agent"} if {
  input.trust_tier == 0
}

# Tier 3 and Tier 4 agents need approval for this activity.
# Replace send_payment with your own activity name.
result := {"decision": "REQUIRE_APPROVAL", "reason": "Tier 3-4 need approval"} if {
  input.activity_type == "send_payment"
  input.trust_tier >= 3
}
```

See [Policies](/trust-lifecycle/authorize/policies#policy-input-fields) for every input field.

## Visual Indicators

| Tier | Badge Color | Icon |
|------|-------------|------|
| Tier 1 | Green | Shield with check |
| Tier 2 | Blue | Shield |
| Tier 3 | Orange | Shield with warning |
| Tier 4 | Red | Shield with exclamation |
| Untrusted | Dark Red | Shield with cross |

## Related

- **[Trust Scores](/core-concepts/trust-scores)** - How the 0-100 score is calculated
- **[Governance Decisions](/core-concepts/governance-decisions)** - The verdicts a policy can return
- **[Dashboard](/dashboard)** - View organization-wide tier distribution
