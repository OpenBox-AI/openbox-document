---
title: Behavioral Rules
description: "Define allowed AI agent behaviors: Specify permitted actions, data access patterns, API calls, and interaction boundaries per agent."
llms_description: Stateful multi-step pattern detection
sidebar_position: 4
tags:
  - policy-authoring
  - governance
  - hitl
---

# Behavioral Rules

Behavioral rules are stateful authorization rules that detect multi-step patterns across an agent's session, plus continuous goal-alignment scoring that compares what the agent is doing against what it was originally asked to do. Unlike [policies](./policies), behavioral rules track prior actions to identify sequences, frequencies, or combinations that no single-operation check could express.

| Pattern | Example |
|---------|---------|
| **Sequence** | PII access → External API call (without approval) |
| **Frequency** | More than 10 failed auth attempts in 1 minute |
| **Combination** | Database write + File export + External send |

Rules are evaluated in priority order and stop at the first rule that triggers a verdict. Remaining rules are not evaluated.

## Create a Behavioral Rule

Write behavioral rules once in the [Control Library](/core-concepts/control-library) and attach them to agents under **Agent → Authorize → Behavioral Rules**. Organizations not yet moved to the Control Library create them directly on the agent. Rules are created through a 4-step wizard.

### Step 1: Basic Info

- **Rule Name (required):** Human-readable label for the rule.
- **Description:** Optional operator context.
- **Priority (1–100):** Higher priority rules are evaluated first.

### Step 2: Trigger

Select the **Trigger semantic type**. This is the action that will be checked (for example: `file_write`, `database_select`, `llm_completion`, `http_get`).

### Step 3: States (Required Prior States)

Select one or more **Required Prior States**. These semantic types must occur before the trigger. When multiple prior states are selected, **all** of them must have occurred (AND logic) for the prerequisite to be met.

This step defines the **Prior State** prerequisite described below.

### Step 4: Enforcement

- **Verdict:** What to do when the prerequisite is not met.
- **On Reject Message (required):** Message shown/logged when the verdict is applied.
- **Approval Timeout (minutes):** Shown for `REQUIRE_APPROVAL` rules. See [Approval Timeout](#approval-timeout).

Finish by clicking **Create Rule**.

:::info Important
Governance decisions from behavioral rules (and all authorization layers) surface as **exceptions** in your code. You must handle these in your activities to avoid unexpected crashes. See [Error Handling](/developer-guide/temporal-python/error-handling) for the full list of exception types (`GovernanceStop`, `ApprovalPending`, etc.) and how to handle them.
:::

## Verdicts

When a behavioral rule fires, it produces one of the following verdicts:

| Verdict | Description |
|--------|-------------|
| `ALLOW` | Permit and log |
| `CONSTRAIN` | Permit, but under recorded constraints (for example, a tier-3 default requiring isolation on an external send) |
| `REQUIRE_APPROVAL` | Send to HITL queue |
| `BLOCK` | Action rejected, agent continues |
| `HALT` | Terminates entire agent session |

When a rule is configured with `REQUIRE_APPROVAL` and triggered at runtime, the approval request appears in:

- **Approvals** (main sidebar)
- **Adapt** tab (on the agent page)

Both views update in real time; no refresh is needed.

### Approval Timeout

A `REQUIRE_APPROVAL` rule carries its own approval timeout. It is the time a reviewer has to decide before the pending approval expires.

| Where | Unit | Rule |
|-------|------|------|
| Dashboard rule form | Minutes | Whole minutes from 1 to 1440 (24 hours); converted to seconds when you save |
| API field `approval_timeout` | **Seconds** | Integer, 1 or more; no maximum is enforced (the form is stricter: use the API for seconds-level or longer-than-24-hour timeouts) |
| Enforcement | Whole minutes | Rounded **up**: 20 s becomes 1 minute, 61 s becomes 2 minutes |

Core applies a rule's own timeout only when that rule decides the verdict. Always set an explicit timeout on every `REQUIRE_APPROVAL` rule. Approvals raised by a policy, and ties won by the policy, use the agent's approval wait time instead (default 30 minutes). When the wait passes, the approval expires and the operation does not proceed (see [Approvals](/approvals#timeout)).

## Fail-Open by Design

Behavioral rules fail **open** with a circuit breaker: if the behavior-analytics service backing this layer is ever unreachable, operations proceed without that check rather than being blocked, and the SDK stops calling the unreachable service until it recovers. This is the deliberate opposite of how [Policies](./policies) fail closed on outage: analytics outages never block work, so a temporary loss of this layer never halts agent operations. The response is flagged so this fallback path is visible in the event log rather than indistinguishable from a normal ALLOW. See [Authorize → Fail-Safe By Design](./#fail-safe-by-design) for how the layers compare.

## How Prior State and Trigger Work

A behavioral rule has two key fields:

- **Trigger:** the action being checked (example: `llm_completion`)
- **Prior State:** the action(s) that must have happened before the trigger (example: `http_get`)

The prior state acts as a prerequisite. If the prerequisite is met, the action continues. If not, the configured verdict is applied. When a rule has multiple prior states, all of them must have occurred for the prerequisite to be satisfied.

| Result | Outcome |
|--------|---------|
| Prior state happened before trigger | Continue (prerequisite met) |
| Prior state happened after trigger (or never) | Verdict applied (`BLOCK`, `REQUIRE_APPROVAL`, etc.) |

**Example (prerequisite met):**

- Trigger = `llm_completion`
- Prior State = `http_get`
- Verdict = `BLOCK`

Activity sequence: `http_get → file_write → file_read → http_post → llm_completion`

`http_get` happened before `llm_completion` → prerequisite met → continues normally.

**Example (prerequisite not met):**

- Trigger = `http_get`
- Prior State = `llm_completion`
- Verdict = `BLOCK`

`llm_completion` has not happened before `http_get` → prerequisite not met → `BLOCK`.

## Test Examples

Use these two sample rules to make runtime behavior obvious while testing. Enable only one rule at a time.

### Rule 1: `HALT`

- **Rule Name:** `Query Data Before Generating Reports`
- **Trigger:** `file_write`
- **Prior State:** `database_select`
- **Verdict:** `HALT`
- **Priority:** `50`
- **Reject Message:** `File write halted: the agent must have queried the database before generating any file output. Prevent reports built on fabricated data`

Why this matters: a reporting agent skips the database query and goes straight to file generation. The LLM fills in convincing figures from its own knowledge (properly formatted, realistic numbers, but entirely fabricated). This rule ensures the agent has queried real data before producing any file output.

Result in terminal:

`temporalio.exceptions.ApplicationError: GovernanceStop: Governance blocked: Behavioral violation: File write halted: the agent must have queried the database before generating any file output. Prevent reports built on fabricated data`

The chat/session ends immediately after the halt.

### Rule 2: `REQUIRE_APPROVAL`

- **Rule Name:** `Review Payment Before Processing`
- **Trigger:** `http_post`
- **Prior State:** `file_read`
- **Verdict:** `REQUIRE_APPROVAL`
- **Priority:** `50`
- **Reject Message:** `Payment submission paused: the agent has not read the invoice document before attempting payment. Review required before funds are released`

Why this matters: an accounts payable agent attempts to submit a payment without reading the invoice first. A finance controller reviews the payment amount and recipient, and decides whether to approve or reject it.
