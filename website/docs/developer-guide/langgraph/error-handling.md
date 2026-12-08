---
title: Error Handling
description: "Handle OpenBox LangGraph SDK errors: governance blocks, guardrail violations, HITL rejections, and network failures."
llms_description: Error codes and recovery patterns for the LangGraph SDK
sidebar_position: 3
tags:
  - sdk
  - reference
  - langgraph
  - governance
---

# Error Handling

Governance decisions surface as Python exceptions. The SDK raises typed exceptions you can catch and handle in your agent code.

## Import

```python
from openbox_langgraph import (
    GovernanceBlockedError,
    GovernanceHaltError,
    GuardrailsValidationError,
    ApprovalRejectedError,
    ApprovalExpiredError,
    OpenBoxConfigError,
)
```

## Governance Exception Hierarchy

| Exception | Cause | Description |
|-----------|-------|-------------|
| `GovernanceBlockedError` | BLOCK verdict | Operation blocked by an OPA/Rego policy |
| `GovernanceHaltError` | HALT verdict, or approval rejected/expired | Entire agent session terminated. The original approval error is in `__cause__`. |
| `GuardrailsValidationError` | Guardrails match | PII, toxic content, or restricted data detected |
| `ApprovalRejectedError` | HITL rejected | A human rejected the request. Usually re-raised as `GovernanceHaltError` |
| `ApprovalExpiredError` | HITL expired | No decision before the server-side deadline. Usually re-raised as `GovernanceHaltError` |

All governance exceptions carry the human-readable decision message from OpenBox as the exception message (`str(e)`).

## Handling Each Type

### GovernanceBlockedError

Raised when a tool call or LLM invocation is blocked by policy. The graph execution stops at the blocked operation.

```python
from openbox_langgraph import GovernanceBlockedError, create_openbox_graph_handler

governed = create_openbox_graph_handler(
    graph=app,
    api_url=os.getenv("OPENBOX_URL"),
    api_key=os.getenv("OPENBOX_API_KEY"),
)

try:
    result = await governed.ainvoke({"messages": [("user", input)]})
except GovernanceBlockedError as e:
    logger.warning(f"Operation blocked by policy: {str(e)}")
    # Return a safe fallback response
    return {"response": "That action is not permitted."}
```

### GovernanceHaltError

Raised when OpenBox issues a HALT verdict — the entire session is terminated, not just a single operation. The handler also raises it when an approval is rejected, expires or times out (the original error is chained as `__cause__`). Treat this as unrecoverable for the current session.

```python
from openbox_langgraph import GovernanceHaltError

try:
    result = await governed.ainvoke({"messages": [("user", input)]})
except GovernanceHaltError as e:
    logger.error(f"Agent session halted: {str(e)}")
    await notify_ops_team(str(e))
    # Do not retry — start a new session if needed
    raise
```

### GuardrailsValidationError

Raised when a guardrail detects a policy violation — PII in a tool output, toxic content in an LLM response, or restricted data patterns.

```python
from openbox_langgraph import GuardrailsValidationError

try:
    result = await governed.ainvoke({"messages": [("user", input)]})
except GuardrailsValidationError as e:
    logger.warning(f"Guardrail triggered: {str(e)}")
    # Optionally inspect which guardrail fired
    return {"response": "I can't process that content."}
```

### ApprovalRejectedError

Raised when a human reviewer rejects the HITL approval request. The operation does not proceed. In most handler paths this is re-raised as `GovernanceHaltError`; it reaches your code unwrapped only on the output-time `LLMCompleted` approval path. Catch `GovernanceHaltError` too.

```python
from openbox_langgraph import ApprovalRejectedError

try:
    result = await governed.ainvoke({"messages": [("user", input)]})
except ApprovalRejectedError as e:
    logger.info(f"Human rejected approval: {str(e)}")
    return {"response": f"Your request was reviewed and declined: {str(e)}"}
```

### ApprovalExpiredError

Raised when no human decision is made before the server-side approval deadline. Like rejection, most paths re-raise it as `GovernanceHaltError`; only the output-time `LLMCompleted` approval path raises it unwrapped.

```python
from openbox_langgraph import ApprovalExpiredError

try:
    result = await governed.ainvoke({"messages": [("user", input)]})
except ApprovalExpiredError as e:
    logger.warning(f"Approval timed out: {str(e)}")
    # Retry or escalate
    return {"response": "Your request is pending review. Please try again later."}
```

### Catching All Governance Errors

For a single catch-all handler, use the `OpenBoxError` base class:

```python
from openbox_langgraph import OpenBoxError

try:
    result = await governed.ainvoke({"messages": [("user", input)]})
except OpenBoxError as e:
    logger.warning(f"Governance decision: {type(e).__name__}: {str(e)}")
    return {"response": "This action was not permitted."}
```

## Configuration Exceptions

These are raised during `create_openbox_graph_handler()` — at initialization time, not during graph execution. Handle them where you set up your handler.

| Exception | Cause |
|-----------|-------|
| `OpenBoxError` | Base class for all SDK errors |
| `OpenBoxAuthError` | Invalid or missing API key |
| `OpenBoxConfigError` | Invalid SDK configuration, including incomplete agent DID identity values |
| `OpenBoxNetworkError` | Cannot reach OpenBox Core |
| `OpenBoxInsecureURLError` | HTTP used for a non-localhost URL |

```python
from openbox_langgraph import (
    OpenBoxAuthError,
    OpenBoxConfigError,
    OpenBoxNetworkError,
    OpenBoxInsecureURLError,
)

try:
    governed = create_openbox_graph_handler(
        graph=app,
        api_url=os.getenv("OPENBOX_URL"),
        api_key=os.getenv("OPENBOX_API_KEY"),
        agent_did=os.getenv("OPENBOX_AGENT_DID"),
        agent_private_key=os.getenv("OPENBOX_AGENT_PRIVATE_KEY"),
    )
except OpenBoxInsecureURLError:
    raise RuntimeError("OPENBOX_URL must use HTTPS in production")
except OpenBoxConfigError as e:
    raise RuntimeError(f"Invalid OpenBox SDK configuration: {e}")
except OpenBoxAuthError:
    raise RuntimeError("Invalid OPENBOX_API_KEY — check your credentials")
except OpenBoxNetworkError as e:
    raise RuntimeError(f"Cannot reach OpenBox Core: {e}")
```

## OpenBox Returns `401 invalid token or agent identity`

This usually means API-key authentication succeeded far enough to reach OpenBox, but the agent identity material did not match the registered agent.

What to verify:

1. The API key belongs to the same OpenBox agent as `OPENBOX_AGENT_DID`.
2. `OPENBOX_AGENT_DID` uses the `did:aip:<uuid>` format.
3. `OPENBOX_AGENT_PRIVATE_KEY` is the base64 raw 32-byte Ed25519 seed returned by OpenBox, not a PEM key or public key.
4. The DID private key has not been rotated since the runtime environment was configured.
5. The runtime clock is synchronized so signature timestamp checks pass.

## Best Practices

1. **Catch `GovernanceHaltError` separately** — it signals session termination; do not retry the same session
2. **Log governance exceptions** — the message comes from your policy and aids debugging
3. **Provide fallback responses** — not every block should surface as an unhandled exception to the user
4. **Clean up resources on HALT** — release connections and notify downstream systems before exiting
5. **Never catch and ignore** — governance exceptions are intentional decisions; swallowing them defeats the purpose

## Debugging

Enable verbose SDK logging to trace governance decisions:

```bash
OPENBOX_DEBUG=1 python agent.py
```

This logs the full event payload sent to OpenBox and the raw verdict received, which helps diagnose unexpected blocks or missing events.

## Next Steps

1. **[Configuration](/developer-guide/langgraph/configuration)** — Configure `on_api_error`, timeouts, and HITL behavior
2. **[Event Model](/developer-guide/langgraph/event-model)** — Understand the semantic event types that trigger governance decisions
3. **[Approvals and Guardrails](/developer-guide/langgraph/approvals-and-guardrails)** — Review and process HITL requests in the dashboard
