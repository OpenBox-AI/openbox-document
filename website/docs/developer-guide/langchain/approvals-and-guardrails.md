---
title: Approvals and Guardrails
description: "How OpenBox verdicts, approvals, and guardrails are enforced at runtime in LangChain."
llms_description: LangChain SDK approvals and guardrails behavior
sidebar_position: 6
tags:
  - sdk
  - langchain
  - governance
  - guardrails
  - hitl
---

# Approvals and Guardrails

OpenBox evaluates governed LangChain middleware boundaries and returns verdicts
that the SDK enforces at runtime.

## Verdicts

| Verdict | Meaning | Runtime effect |
| --- | --- | --- |
| `ALLOW` | Continue normally | Execution proceeds |
| `REQUIRE_APPROVAL` | Human review required | The SDK waits for approval or raises if approval is rejected or expires |
| `BLOCK` | Operation must not continue | Execution raises `GovernanceBlockedError` |
| `HALT` | Agent run must stop | Execution raises `GovernanceHaltError` |

## Enforcement Model

For model calls:

1. `LLMStarted` is evaluated before the model provider is called
2. Prompt-side guardrails may apply
3. The model call executes
4. `LLMCompleted` is evaluated
5. Output-side guardrails may apply
6. Approval may be required on either side

For tool calls:

1. `ToolStarted` is evaluated before the tool executes
2. Input-side guardrails may apply
3. The tool executes
4. `ToolCompleted` is evaluated
5. Output-side guardrails may apply
6. Approval may be required on either side

For agent runs:

- `WorkflowStarted` can stop execution early
- `SignalReceived(user_prompt)` records the initiating prompt
- `WorkflowCompleted` records final output context

## Important Live-Run Behavior

In a standard OpenBox deployment, policy evaluates before guardrails for a given
event.

Operational consequence:

- If policy returns a non-`ALLOW` verdict such as `REQUIRE_APPROVAL`, `BLOCK`, or `HALT`, guardrails for that event may not run.
- If a guardrail UI test passes but the live run shows no guardrail result, inspect the policy verdict first.

## Guardrail Field Selection

Recommended fields:

| Event | Field to check | Example use |
| --- | --- | --- |
| `LLMStarted` | `prompt` | Prompt-side PII, jailbreak, or restricted-topic checks |
| `LLMCompleted` | `completion` | Response-side safety and sensitive output checks |
| `ToolStarted` | `activity_input` | Tool input restrictions before execution |
| `ToolCompleted` | `activity_output` | Tool output restrictions after execution |

Important:

- Agent prompts are also emitted as `SignalReceived(user_prompt)`.
- For live tool guardrails, match on `ToolStarted` whenever possible.

## Approval Handling

When OpenBox returns `REQUIRE_APPROVAL`, the SDK uses the shared OpenBox
governance approval flow.

Typical behavior:

- OpenBox creates an approval request
- The request appears in the [OpenBox dashboard](/approvals)
- A human reviewer approves, rejects, or lets the request expire
- The SDK continues only after approval is granted

Timeout or rejection raises a governance error.

A rejection raises `ApprovalRejectedError` and an expiry raises
`ApprovalExpiredError`. Neither is a `GovernanceHaltError`: both extend
`OpenBoxError` directly, and the middleware does not convert them. Catch them
explicitly, or catch `OpenBoxError` to cover every governance outcome.

`agent.invoke()` (sync) cannot wait for a reviewer on a tool-start or model-start
verdict. A `REQUIRE_APPROVAL` verdict there is rejected immediately with
`ApprovalRejectedError` and the operation does not run. Use `agent.ainvoke()` for
a real approval wait. HTTP, database, and file calls made inside a tool do wait
on the sync path, and a rejection or expiry raises `GovernanceBlockedError`.

If you set `approval_max_wait_seconds` and no decision arrives in time, the SDK
raises `ApprovalTimeoutError`. It also raises it after 60 failed polls in a row.

## Output-Time Approval

:::warning Not enforced in `openbox-langchain-sdk-python` 1.0.0
`LLMCompleted` and `ToolCompleted` can return `REQUIRE_APPROVAL`, but this
release does not act on it. The verdict is evaluated and discarded: the SDK does
not wait for a reviewer and does not raise. Do not rely on output-time approval
to hold back a model response or tool result. Put the approval on the request
(`ToolStarted` / `LLMStarted`) instead.
:::

## Runtime Errors You Should Expect

| Error | Meaning |
| --- | --- |
| `GovernanceBlockedError` | OpenBox returned a `BLOCK` verdict |
| `GovernanceHaltError` | OpenBox returned a `HALT` verdict |
| `GuardrailsValidationError` | Guardrail validation failed |
| `ApprovalRejectedError` | A reviewer rejected the approval, or `REQUIRE_APPROVAL` arrived on the sync path |
| `ApprovalExpiredError` | The approval expired before a decision |
| `ApprovalTimeoutError` | Polling stopped before a decision: `approval_max_wait_seconds` elapsed, or 60 polls in a row failed |

## Production Recommendations

1. Keep approval policy focused on business boundaries.
2. Use `ToolStarted` selectors for tool-input guardrails.
3. Use `LLMStarted` and `LLMCompleted` for prompt and response guardrails.
4. Test live guardrails only after confirming policy returns `ALLOW` for that event.
