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

Authenticate with a dashboard session or a platform API key (`X-API-Key: obx_key_…`). The caller needs the `manage:agent_session` permission. Of the built-in roles only Admin and Developer hold it; Viewer, SOC, and Policy Author cannot decide. See [Identity & Access](/administration/identity-and-access#api-key-permissions) for adding it to a key.

A request without an API key must send the `x-openbox-client` header and a valid CSRF token in the `x-csrf-token` header. For your own tooling, use an API key: it needs neither.

## Request body

Only `patch` takes a body:

```json
{ "patch": { "new_input": { "amount": 100 } } }
```

| Field | Rule |
|-------|------|
| `patch.new_input` | Required for `action=patch`. The only key allowed in `patch`. A string, number, array, object, or `null` (booleans are rejected). `null` reuses the original input |

`approve` and `reject` need no `patch`. Every action should carry a binding to the request you reviewed:

```json
{ "expected_approval_expired_at": "2026-12-22T10:15:30.123Z" }
```

| Field | Rule |
|-------|------|
| `expected_approval_expired_at` | **Required once a request has been reopened**; optional before that. The `approval_expired_at` of the approval as returned by the approvals list. An ISO date-time from 1970 to 9999 with a timezone (`Z` or `±hh:mm`); other values are a 422. When set, the decision applies only while the request still has that expiry (compared to the millisecond). If you omit it for an operation that has held more than one approval request, the decision is refused with a 409 |

The dashboard always sends it. Always send it from your own tooling too, so a decision made on a stale view cannot decide a reopened request.

## Outcome

| `action` | Verdict returned to the agent | Meaning |
|----------|-------------------------------|---------|
| `approve` | `ALLOW` | The operation proceeds |
| `reject` | `HALT` | The operation does not proceed |
| `patch` | `BLOCK` | The operation is blocked. The Temporal SDK restarts the workflow with `new_input`; other SDKs leave the operation blocked |

## Errors

| Status | When |
|--------|------|
| 400 | `Approval already decided, expired, or not found`: the approval was already decided, has expired, or the ID is wrong |
| 400 | `action=patch` without a `patch` body |
| 401 / 403 | Not authenticated, or missing `manage:agent_session` |
| 404 | The agent does not exist or is outside your organization or team |
| 409 | `APPROVAL_REQUEST_CHANGED`: `expected_approval_expired_at` no longer matches the request, or was left out for a request that has been reopened. Nothing is written. Reload the approval and decide again |
| 422 | Invalid `action` or an invalid `patch` shape |

The decision itself does not change the Trust Score; any penalty comes from the rule that triggered the approval, at evaluation time.

:::warning Separation of duties
Never give `manage:agent_session` to an API key that the governed agent's own runtime can read. Otherwise the agent could approve its own requests.
:::

A 409 body carries `"code": "APPROVAL_REQUEST_CHANGED"` and the message `The approval request changed since it was loaded. Reload it and decide again.` A mismatch is reported in preference to "already decided or expired", because your view is stale either way.

Responses use the standard `{ "status", "data" }` envelope.

## Related

- **[Approvals](/approvals)**: The dashboard queue and decision flow
- **[Behavioral Rules](/trust-lifecycle/authorize/behaviors)**: Rules that require approval
