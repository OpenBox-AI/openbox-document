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
4. `LLMCompleted` is evaluated and recorded. Its verdict is **not enforced** in SDK 1.0.0

For tool calls:

1. `ToolStarted` is evaluated before the tool executes
2. Input-side guardrails may apply
3. The tool executes
4. `ToolCompleted` is evaluated and recorded. Its verdict is **not enforced** in SDK 1.0.0

See [Output verdicts are not enforced](#output-verdicts-are-not-enforced).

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
| `LLMCompleted` | `completion` | Recording only: findings appear in OpenBox, the response is not changed or blocked |
| `ToolStarted` | `activity_input` | Tool input restrictions before execution |
| `ToolCompleted` | `activity_output` | Recording only: findings appear in OpenBox, the result is not changed or blocked |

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
- The operation does not run without an approval

Timeout or rejection raises a governance error.

A rejection raises `ApprovalRejectedError` and an expiry raises
`ApprovalExpiredError`. Neither is a `GovernanceHaltError`: both extend
`OpenBoxError` directly, and the middleware does not convert them. Catch them
explicitly, or catch `OpenBoxError` to cover every governance outcome.

SDK 1.0.0 cannot wait for a reviewer on a tool-start or model-start verdict, with
`invoke()` or `ainvoke()`. `REQUIRE_APPROVAL` there raises `ApprovalRejectedError`
immediately, the operation does not run, and a later approval does not resume it.
HTTP, database, and file calls made inside a tool do wait. On the sync path, a
rejection or expiry of those raises `GovernanceBlockedError`.

If you set `approval_max_wait_seconds` and no decision arrives in time, the SDK
raises `ApprovalTimeoutError`. It also raises it after 60 failed polls in a row.

## Output Verdicts Are Not Enforced

:::warning `openbox-langchain-sdk-python` 1.0.0
This release evaluates `LLMCompleted` and `ToolCompleted` but discards the
verdict. `BLOCK`, `HALT`, `REQUIRE_APPROVAL`, and guardrail redaction on model or
tool **output** have no effect: the response or result is returned unchanged. A
`HALT` only stops the next model or tool call of the same run.

Put every rule that must block, redact, or ask for approval on `LLMStarted` or
`ToolStarted`.
:::

## Runtime Errors You Should Expect

| Error | Meaning |
| --- | --- |
| `GovernanceBlockedError` | OpenBox returned a `BLOCK` verdict |
| `GovernanceHaltError` | OpenBox returned a `HALT` verdict |
| `GuardrailsValidationError` | Guardrail validation failed |
| `ApprovalRejectedError` | `REQUIRE_APPROVAL` arrived for a model or tool call, or a reviewer rejected the approval |
| `ApprovalExpiredError` | The approval expired before a decision |
| `ApprovalTimeoutError` | Polling stopped before a decision: `approval_max_wait_seconds` elapsed, or 60 polls in a row failed |

## Production Recommendations

1. Keep approval policy focused on business boundaries.
2. Use `ToolStarted` selectors for tool-input guardrails.
3. Use `LLMStarted` for prompt guardrails. Guardrails on `LLMCompleted` only record findings.
4. Test live guardrails only after confirming policy returns `ALLOW` for that event.
