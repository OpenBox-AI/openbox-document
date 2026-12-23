---
title: Decide an Approval (API)
description: "How do I approve, reject, or patch a pending human-in-the-loop approval through the OpenBox API?"
llms_description: API reference for approving, rejecting, or patching a pending approval
sidebar_position: 2
tags:
  - hitl
  - reference
---

# Decide an Approval (API)

The dashboard's **Approve** and **Reject** buttons call one endpoint. You can call it directly to wire approvals into your own tooling.

```
PUT /agent/{agentId}/approvals/{eventId}/decide?action=approve|reject|patch
```

The route belongs to the platform API, the same host the dashboard calls, not the SDK-facing Core API.

| Part | Description |
|------|-------------|
| `agentId` | The agent the approval belongs to |
| `eventId` | The approval's ID, as listed on the [Approvals](/approvals) page |
| `action` | `approve`, `reject`, or `patch` |

## Authentication and permission

Authenticate with a dashboard session or a platform API key (`X-API-Key: obx_key_…`). The caller needs the `manage:agent_session` permission; a read-only Viewer cannot decide. See [Identity & Access](/administration/identity-and-access#api-key-permissions) for adding it to a key.

A request without an API key must send the `x-openbox-client` header.

## Request body

Only `patch` takes a body:

```json
{ "patch": { "new_input": { "amount": 100 } } }
```

| Field | Rule |
|-------|------|
| `patch.new_input` | Required for `action=patch`. The only key allowed in `patch`. A string, number, array, object, or `null` (booleans are rejected). `null` reuses the original input |

For `approve` and `reject` the body is ignored.

## Outcome

| `action` | Verdict returned to the agent | Meaning |
|----------|-------------------------------|---------|
| `approve` | `ALLOW` | The operation proceeds. Trust Score unchanged |
| `reject` | `HALT` | The operation does not proceed. Trust Score decreases (see [Trust Scores](/core-concepts/trust-scores)) |
| `patch` | `BLOCK` | The operation is blocked and the agent is asked to retry with `new_input` |

## Errors

| Status | When |
|--------|------|
| 400 | `Approval already decided, expired, or not found`: the approval was already decided, has expired, or the ID is wrong |
| 401 / 403 | Not authenticated, or missing `manage:agent_session` |
| 422 | Invalid `action` or an invalid `patch` body |

Responses use the standard `{ "status", "data" }` envelope.

## Related

- **[Approvals](/approvals)**: The dashboard queue and decision flow
- **[Behavioral Rules](/trust-lifecycle/authorize/behaviors)**: Rules that require approval
