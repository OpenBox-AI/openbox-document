---
title: Policies
description: "Build AI governance policies that actually enforce: Define rules once, apply to all agents, block violations before execution."
llms_description: Stateless permission rules built from conditions and a decision
sidebar_position: 3
tags:
  - policy-authoring
  - governance
---

# Policies

Policies are stateless permission checks. You build each one in a form, from **conditions** and a **decision**, and OpenBox runs it on [OPA](https://www.openpolicyagent.org/). Each policy evaluates a single input document at runtime and returns a governance decision. Policies evaluate each operation independently: they don't track prior actions or session history.

Write policies once in the [Control Library](/core-concepts/control-library) and attach them to agents under **Agent → Authorize → Policies**. Organizations not yet moved to the Control Library can create them only through the API.

### When to use policies

Policies give you fine-grained, field-level control over individual operations. Use them when the decision depends on properties of a single request: what tool is being called, what value a field contains, or what trust tier the agent belongs to. Where guardrails validate and transform content, policies answer a different question: "is this specific operation allowed right now?"

## Fail-Closed by Design

If the policy engine is ever unreachable, OpenBox fails closed: an unknown policy state never silently permits an action. During an engine outage, the affected operation resolves to `BLOCK`, and the response is flagged so the fallback path is distinguishable from a normal policy decision. [Behavioral Rules](./behaviors) fail closed the same way; see [Authorize → Fail-Safe By Design](./#fail-safe-by-design) for how the layers compare.

## Create a Policy

In the [Control Library](/dashboard/control-library), open **Policies** and create a rule. You do not write Rego: OpenBox does not accept Rego source.

| Field | What it does |
|---|---|
| **Rule Name**, **Description** | Identify the rule for operators and in audit trails |
| **Conditions** | Each one compares an input field with a value or with another field |
| **Match all / Match any** | Whether every condition must hold, or at least one |
| **Decision** | What happens when the rule matches |
| **Reason** | Shown when the rule matches |
| **Trust impact** | Whether violations lower the [Trust Score](/core-concepts/trust-scores#when-a-violation-lowers-the-score) |

| Decision | Effect |
|---|---|
| `ALLOW` | Permit the operation to proceed normally |
| `CONSTRAIN` | Request sandbox execution for the operation |
| `REQUIRE_APPROVAL` | Pause the operation for human review |
| `BLOCK` | Reject the current operation |
| `HALT` | Terminate the agent session |

If no rule matches, the operation is **allowed**.

See [Governance Decisions](/core-concepts/governance-decisions) for decision handling and [Sandbox Execution](/trust-lifecycle/authorize/sandbox-execution) for sandbox execution requirements.

### How conditions match

- **Operators:** is, is not, contains, does not contain, starts with, `>`, `>=`, `<`, `<=`, exists, does not exist.
- **is** and **is not** compare exact values, including upper and lower case. **contains**, **does not contain** and **starts with** ignore case.
- **Lists:** `[_]` means any item. `spans[_].semantic_type` matches if any span matches. Each condition looks at the list on its own, so two conditions can be met by two different spans.
- **Custom field…** lets you type a path that the list does not offer, such as `activity_output.args.Amount`. Set its value type.

:::warning A missing field never matches
If the input does not contain the field, the condition is not met. This includes **is not** and **does not contain**. A rule that blocks on a missing value needs a **does not exist** condition.
:::

## Runtime Enforcement

At runtime, policies are evaluated against a single input document (`input`).

**Common input concepts:**

- Agent properties (identity and trust score/tier)
- Operation context (what kind of action is happening)
- Activity spans (semantic types detected during execution)
- Request/session context used to decide whether an operation should proceed

## Policy Input Fields

Core builds the policy input from the current governance event and the agent's stored trust data. Optional fields are present only when supplied; the examples below use a Temporal demo agent's payload shape.

| Field | Source | Description |
|---|---|---|
| `event_type` | SDK event | The governance event type, such as `ActivityStarted`, `ActivityCompleted`, or `SignalReceived`. |
| `activity_type` | Agent/SDK | The activity or operation name, when supplied. In the demo agent, `agent_toolPlanner` calls the LLM and returns a structured tool call. |
| `activity_input` | Agent/SDK | The activity input, parsed from JSON when supplied. Its shape is defined by the integration: it can be an object, array, or scalar. |
| `activity_output` | Agent/SDK | The activity output, parsed from JSON when supplied. Its shape is also defined by the integration. |
| `activity_output.tool` | Demo agent | The planned tool name in the demo planner's output, such as `CreateInvoice` or `CurrentPTO`. This nested field is specific to that output schema. |
| `activity_output.args` | Demo agent | The planned tool's arguments in the demo planner's output. The argument names follow the agent's tool schema. |
| `trust_tier` | Platform | The agent's current trust tier (`0` for Untrusted, `1`–`4`), when available. |
| `risk_tier` | Platform | An alias of `trust_tier`, with the same value and availability. |
| `trust_score` | Platform | The agent's current Trust Score (0–100), when available. |
| `spans` | SDK event | Spans supplied with the current event. Omitted when no spans are supplied. Each span has a `semantic_type`, such as `database_select`, `file_read`, or `llm_completion`. |

Match the shape your integration sends. For a list of activity arguments, use `activity_input[_]`; for an object containing a prompt, use `activity_input.prompt`. The demo planner's tool arguments are under `activity_output.args`.

Use **Test Rule** in a rule's menu to run it against a sample JSON input. Test with representative events from your integration, including events where optional input, output, or spans are absent. Prove that each rule stops an operation it should stop, not only that it was saved.

## Examples

### Require approval for invoice creation

When every invoice must go through a human reviewer regardless of amount, a common requirement for newly deployed agents or regulated workflows.

Although behavioral rules can also enforce approvals, policies let you define more customized, field-level approval logic.

:::tip Substitute your own names
This example uses `agent_toolPlanner` (the demo agent's activity type for tool-call decisions) and `CreateInvoice` (a custom tool name from the demo's tool registry). Replace these with your own activity type and tool names.
:::

| Setting | Value |
|---|---|
| **Match** | Match all |
| **Condition 1** | `activity_type` **is** `agent_toolPlanner` |
| **Condition 2** | `activity_output.tool` (custom field, string) **is** `CreateInvoice` |
| **Decision** | `REQUIRE_APPROVAL` |
| **Reason** | Invoice creation requires human approval before proceeding |

An input that matches:

```json
{
  "activity_type": "agent_toolPlanner",
  "event_type": "ActivityCompleted",
  "activity_output": {
    "tool": "CreateInvoice",
    "next": "tool",
    "args": {
      "Amount": 1395.71,
      "TripDetails": "Qantas flight from Bangkok to Melbourne",
      "UserConfirmation": "User confirmed booking"
    },
    "response": "Let's proceed with creating an invoice for the Qantas flight."
  }
}
```

Runtime result:

`temporalio.exceptions.ApplicationError: ApprovalPending: Approval required for output: Invoice creation requires human approval before proceeding`

Approval visibility in OpenBox platform:

- **Approvals** (main sidebar)
- **Adapt → Approvals** (agent page)

### Require approval for high-value invoices only

When low-value operations can proceed automatically but high-value ones need human sign-off, balancing speed with risk control.

Use the same rule with a third condition:

| Setting | Value |
|---|---|
| **Match** | Match all |
| **Condition 1** | `activity_type` **is** `agent_toolPlanner` |
| **Condition 2** | `activity_output.tool` (custom field, string) **is** `CreateInvoice` |
| **Condition 3** | `activity_output.args.Amount` (custom field, number) **>=** `1000` |
| **Decision** | `REQUIRE_APPROVAL` |

The input above matches, because its amount is 1395.71. An invoice for 20 does not match and proceeds. An invoice with no `Amount` does not match either; to catch it, add a separate rule with **does not exist**.

### Trust-tier-driven approvals

Use this pattern to tighten controls based on the agent's current trust tier. `risk_tier` carries the same value as `trust_tier`.

Each span carries a `semantic_type` that describes the kind of operation that occurred. This rule makes Tier 3 agents ask before a database read:

| Setting | Value |
|---|---|
| **Match** | Match all |
| **Condition 1** | `trust_tier` **is** `3` |
| **Condition 2** | `spans[_].semantic_type` **is** `database_select` |
| **Decision** | `REQUIRE_APPROVAL` |

Create one rule for each combination you need, for example:

| Trust tier | Operations that need approval |
|---|---|
| 2 | `internal` |
| 3 | `database_select`, `file_read`, `file_open` |
| 4 | `database_select`, `file_read`, `file_open`, `llm_completion` |
