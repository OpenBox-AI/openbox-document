---
title: Error Handling
description: "Handle OpenBox governance errors in LangChain agents: exception types, try/except patterns, and debugging guidance."
llms_description: Error codes and recovery patterns for the LangChain SDK
sidebar_position: 4
tags:
  - sdk
  - reference
  - governance
---

# Error Handling

Governance decisions surface as Python exceptions raised inside your LangChain
agent run. The exception hierarchy lives in `openbox_core.errors` (installed with
the SDK); `openbox_langchain` does not re-export it, so import errors from
`openbox_core.errors`.

## Import

```python
from openbox_core.errors import (
    ApprovalExpiredError,
    ApprovalRejectedError,
    ApprovalTimeoutError,
    GovernanceBlockedError,
    GovernanceHaltError,
    GuardrailsValidationError,
    OpenBoxAuthError,
    OpenBoxError,
    OpenBoxInsecureURLError,
    OpenBoxNetworkError,
)
```

## Governance Exceptions

| Exception | Raised when | Description |
|-----------|-------------|-------------|
| `GovernanceBlockedError` | Policy verdict is `BLOCK` | A model call, tool call, or hook operation was blocked. |
| `GovernanceHaltError` | Policy verdict is `HALT` | The entire agent session should stop. |
| `GuardrailsValidationError` | Guardrails detect restricted content | PII, toxic content, or other configured guardrail matched. |
| `ApprovalRejectedError` | A reviewer rejects the approval, or `REQUIRE_APPROVAL` arrives on the sync path | The operation did not run. Extends `OpenBoxError`, not `GovernanceHaltError`. |
| `ApprovalExpiredError` | The approval expires before a decision | The operation did not run. Extends `OpenBoxError`, not `GovernanceHaltError`. |
| `ApprovalTimeoutError` | The SDK stops polling: `approval_max_wait_seconds` elapsed, or 60 polls in a row failed | The reviewer's decision is unknown; the operation did not run. Set `approval_max_wait_seconds` in the middleware options to bound the wait. |

All governance exceptions include the human-readable policy or guardrail message
as `str(error)`.

## Handling Patterns

### Wrap agent.invoke()

For synchronous LangChain agents:

```python
from openbox_core.errors import GovernanceBlockedError, GovernanceHaltError

try:
    result = agent.invoke({"messages": [("user", user_input)]})
except GovernanceBlockedError as error:
    logger.warning("OpenBox blocked operation: %s", error)
    result = {"messages": [("assistant", "That action is not permitted.")]}
except GovernanceHaltError as error:
    logger.error("OpenBox halted session: %s", error)
    raise
```

### Wrap agent.ainvoke()

For asynchronous agents:

```python
from openbox_core.errors import GuardrailsValidationError, OpenBoxError

try:
    result = await agent.ainvoke({"messages": [("user", user_input)]})
except GuardrailsValidationError as error:
    logger.warning("Guardrail triggered: %s", error)
    return {"response": "I cannot process that content."}
except OpenBoxError as error:
    logger.warning("OpenBox governance decision: %s", error)
    return {"response": "This request was not allowed."}
```

### Approval Outcomes

If a policy returns `REQUIRE_APPROVAL`, OpenBox creates a human approval request.
When approval is enabled, the middleware polls for the reviewer decision. In the
standard LangChain middleware path, a rejection raises `ApprovalRejectedError`
and an expiry raises `ApprovalExpiredError`. Neither is converted to
`GovernanceHaltError`. If you set `approval_max_wait_seconds` and no decision
arrives in time, the SDK raises `ApprovalTimeoutError`.

```python
from openbox_core.errors import (
    ApprovalExpiredError,
    ApprovalRejectedError,
    ApprovalTimeoutError,
)

try:
    result = await agent.ainvoke({"messages": [("user", user_input)]})
except ApprovalRejectedError as error:
    return {"response": f"A reviewer declined this request: {error}"}
except ApprovalExpiredError as error:
    return {"response": f"No reviewer decided in time: {error}"}
except ApprovalTimeoutError as error:
    return {"response": f"The approval wait timed out: {error}"}
```

:::note Sync agents
`agent.invoke()` cannot wait for a reviewer on a tool or model verdict.
`REQUIRE_APPROVAL` on those raises `ApprovalRejectedError` at once. Use
`agent.ainvoke()` for a real wait. HTTP, database, and file calls made inside a
tool are different: on the sync path they do wait for the decision, and a
rejection or expiry raises `GovernanceBlockedError`.
:::

## Configuration Exceptions

These exceptions are raised when creating the middleware, before the agent run
starts.

| Exception | Cause |
|-----------|-------|
| `OpenBoxAuthError` | Invalid or missing OpenBox API key |
| `OpenBoxNetworkError` | OpenBox Core cannot be reached during startup validation |
| `OpenBoxInsecureURLError` | Non-localhost OpenBox URL uses HTTP instead of HTTPS |
| `OpenBoxError` | Base class for all SDK errors |

```python
from openbox_core.errors import (
    OpenBoxAuthError,
    OpenBoxInsecureURLError,
    OpenBoxNetworkError,
)
from openbox_langchain import create_openbox_langchain_middleware

try:
    middleware = create_openbox_langchain_middleware(
        api_url=os.environ["OPENBOX_URL"],
        api_key=os.environ["OPENBOX_API_KEY"],
        agent_did=os.environ["OPENBOX_AGENT_DID"],
        agent_private_key=os.environ["OPENBOX_AGENT_PRIVATE_KEY"],
        agent_name="SupportAgent",
    )
except OpenBoxInsecureURLError:
    raise RuntimeError("OPENBOX_URL must use HTTPS outside localhost")
except OpenBoxAuthError:
    raise RuntimeError("Invalid OPENBOX_API_KEY")
except OpenBoxNetworkError as error:
    raise RuntimeError(f"Cannot reach OpenBox Core: {error}") from error
```

## DID Configuration Errors

DID signing is enabled by default for newly registered agents. If signing is
enabled, provide both `OPENBOX_AGENT_DID` and `OPENBOX_AGENT_PRIVATE_KEY`, or
pass both `agent_did` and `agent_private_key` directly.

Supplying only one value fails during SDK configuration. This prevents sending
unsigned or partially identified governance requests for agents that require
cryptographic identity.

## Best Practices

1. **Catch `GovernanceHaltError` separately** — it means the current session should stop (a `HALT` verdict; approval rejection and expiry raise their own errors)
2. **Treat `GovernanceBlockedError` as intentional** — return a safe fallback instead of retrying blindly
3. **Log the exception message** — it contains the policy or guardrail reason
4. **Do not swallow governance exceptions silently** — doing so hides policy decisions from operators
5. **Validate on startup in production** — keep `validate=True` unless you are writing tests
6. **Use `fail_closed` for high-risk agents** — prefer availability with `fail_open` only when appropriate

## Debugging

Enable verbose SDK logging:

```bash
OPENBOX_DEBUG=1 python agent.py
```

Then check the OpenBox Dashboard:

1. Go to **Agents**
2. Open the agent you are testing
3. Open the latest run
4. Review the event timeline and governance decisions

## Next Steps

1. **[Configuration](/developer-guide/langchain/configuration)** — Configure fail policies, identity, and telemetry
2. **[Integration Walkthrough](/developer-guide/langchain/integration-walkthrough)** — Wire and verify an existing LangChain agent
3. **[Event Model](/developer-guide/langchain/event-model)** — Understand the events that trigger governance decisions
4. **[Approvals and Guardrails](/developer-guide/langchain/approvals-and-guardrails)** — Understand verdict and guardrail behavior
5. **[Troubleshooting](/developer-guide/langchain/troubleshooting)** — Diagnose common integration issues
