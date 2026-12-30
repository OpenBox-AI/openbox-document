---
title: Governance Decisions
description: "See how governance decisions happen in real-time: Policy checks, risk assessment, and automated enforcement before agent execution."
llms_description: The five governance decision types and how they work
sidebar_position: 4
tags:
  - governance
  - policy-authoring
  - hitl
---

# Governance Decisions

When an agent operation is evaluated, OpenBox returns one of five governance decisions.

## Decision Types

| Decision | Effect | Trust Impact |
|----------|--------|--------------|
| **HALT** | Terminates entire agent session | Set by the rule's trust impact (none by default) |
| **BLOCK** | Action rejected, agent continues | Set by the rule's trust impact (none by default) |
| **REQUIRE_APPROVAL** | Operation paused for human review | Neutral (pending) |
| **CONSTRAIN** | Operation proceeds under recorded constraints | Neutral (constrained) |
| **ALLOW** | Operation proceeds normally | None |

See [When a violation lowers the score](/core-concepts/trust-scores#when-a-violation-lowers-the-score).

## ALLOW

The operation is permitted to proceed.

**When returned:**
- Operation matches allowed patterns
- Agent trust tier permits the action
- No policy violations detected

**Effect:**
- Operation executes normally
- Event logged for audit
- Behavioral score slightly improves

## CONSTRAIN

The operation proceeds, but under constraints recorded at evaluation time.

**When returned:**
- A guardrail transformed rather than blocked the input
- Trust tier default requires isolation for this operation type
- A behavioral rule permits continuation only under constraint

**Effect:**
- Operation executes with the recorded constraints applied
- Event logged with the specific constraint applied
- Optionally handed to the Sandbox for isolated execution (Alpha); see [Authorize](/trust-lifecycle/authorize)
- Behavioral score unaffected

## REQUIRE_APPROVAL

OpenBox pauses the operation pending human approval.

**When returned:**
- Policy explicitly requires HITL
- Operation crosses risk threshold
- Agent trust tier mandates review

**Effect:**
- Request appears in the Approvals queue with full context
- The approval card shows the time left before the request expires
- [Session Replay](/trust-lifecycle/session-replay) shows the operation context and decision timeline
- Once a reviewer approves or rejects, the operation proceeds or stops

**Approval flow:**
```
1. Operation triggers REQUIRE_APPROVAL
2. Request appears in dashboard queue
3a. Approved → Operation proceeds
3b. Rejected → Operation blocked
3c. Timeout (the approval wait passes) → Operation expires
```

## BLOCK

OpenBox blocks the specific operation.

**When returned:**
- Policy explicitly blocks this operation
- Trust tier prohibits the action
- Behavioral rule violation detected

**Effect:**
- Operation does not execute
- Event logged with denial reason
- Behavioral score decreases only if the rule has a [trust impact](/core-concepts/trust-scores#when-a-violation-lowers-the-score) and its threshold is passed

## HALT

The entire agent session is terminated.

**When returned:**
- Critical policy violation
- Multi-step threat pattern detected
- Agent trust score critically low
- Explicit termination rule triggered

**Effect:**
- Current activity fails
- Workflow is canceled
- All pending operations abandoned
- Discards any pending patch: HALT always dominates, even over a pending BLOCK-with-Patch retry
- Agent may be blocked from further execution
- Trust score decreases only if the rule has a [trust impact](/core-concepts/trust-scores#when-a-violation-lowers-the-score) and its threshold is passed
- Alert generated
- Feeds trust incidents and identity signals

## Decision Precedence

When multiple policies apply, decisions follow precedence:

```
HALT > BLOCK > REQUIRE_APPROVAL > CONSTRAIN > ALLOW
```

If any policy returns HALT, the agent session is terminated regardless of other policies.

## Decision in Session Replay

[Session Replay](/trust-lifecycle/session-replay) shows decisions at each operation:

```
09:14:32.001  DATABASE_READ     customers.find    ✓ ALLOW
09:14:32.045  LLM_CALL          gpt-4             ✓ ALLOW
09:14:32.560  OUTPUT_GUARDRAIL  mask-pii          ◐ CONSTRAIN (PII masked)
09:14:32.892  EXTERNAL_API_CALL stripe.com        ⏸ REQUIRE_APPROVAL
09:14:45.002  APPROVAL_GRANTED  user: john@co     ✓ APPROVED
09:14:45.123  EXTERNAL_API_CALL stripe.com        ✓ ALLOW (resumed)
09:14:46.001  DATABASE_WRITE    audit.log         ✓ ALLOW
```

## Customizing Decisions

You can tune how the **Authorize** phase produces decisions:

1. **Policies** - Return any of the five decisions for specific operations and conditions.
2. **Behavioral Rules** - Detect multi-step patterns and escalate to `CONSTRAIN`, `BLOCK`, `REQUIRE_APPROVAL`, or `HALT`.
3. **Trust-tier conditions** - Apply stricter decisions for lower-tier agents and relax controls for higher-tier agents.
4. **Approval timeout settings** - Set the **Approval Timeout** on each behavioral rule to control how long its `REQUIRE_APPROVAL` requests can remain pending before expiring, when that rule decides the verdict. See [Approval Timeout](/trust-lifecycle/authorize/behaviors#approval-timeout).

Use policy and behavioral-rule testing before rollout to confirm expected outcomes.

## Related

- **[Authorize Phase](/trust-lifecycle/authorize)** - Configure policies that produce these decisions
- **[Approvals](/approvals)** - Process REQUIRE_APPROVAL decisions
