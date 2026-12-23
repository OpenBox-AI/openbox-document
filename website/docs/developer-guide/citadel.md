---
title: Citadel SDK (Python)
description: "Developer reference for the OpenBox Citadel SDK: middleware options, environment variables, verdict handling, approvals, and event ordering."
llms_description: "Citadel SDK reference: options, env vars, verdicts, approvals"
sidebar_position: 12
tags:
  - sdk
  - citadel
  - python
  - reference
---

# Citadel SDK (Python)

`openbox-citadel-sdk-python` governs [Citadel](/getting-started/citadel)'s tool calls and model calls. See the [repository](https://github.com/OpenBox-AI/openbox-citadel-sdk-python) for source. It is not on PyPI yet: install it with `pip install "git+https://github.com/OpenBox-AI/openbox-citadel-sdk-python.git"` (Python 3.13+).

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `OPENBOX_API_URL` | Core API URL. Defaults to `https://core.openbox.ai` |
| `OPENBOX_API_KEY` | API key. Required |
| `OPENBOX_WORKLOAD_PRIVATE_KEY` | Workload identity (new agents) |
| `OPENBOX_AGENT_DID`, `OPENBOX_AGENT_PRIVATE_KEY` | OpenBox DID agents. Set both or neither |
| `OPENBOX_OKTA_AGENT_PRIVATE_KEY` | Okta AI Agent |

A DID and an Okta key together are refused, because they are two different agent identities. The base SDK validates the configuration when you create the middleware, so a bad URL, key, or identity fails at startup and not mid-turn.

## `create_openbox_citadel_middleware`

Every argument is keyword-only.

| Argument | Meaning |
|----------|---------|
| `api_url`, `api_key`, `agent_did`, `agent_private_key`, `workload_private_key`, `okta_agent_private_key` | Override the matching environment variable |
| `agent_name`, `session_id` | Labels for the governed agent and session |
| `governance_timeout` | Seconds for governance calls. Default 30 |
| `validate` | Validate the configuration at construction. Default `True` |
| `deny_exc` | Builds the exception raised on a `block` |
| `halt_exc` | Builds the exception raised on a `halt`, given `(reason, ctx)`. Unset means a halt raises `deny_exc` |
| `approval_max_wait_seconds` | Ceiling on a human approval wait. Default 75. `None` waits as long as Core allows |
| `config` | A `GovernanceConfig` (below) |
| `instrument_http`, `instrument_databases` | Capture real HTTP and database spans. Both default on |

A halt is not a denial: `block` refuses one action and the run carries on, `halt` stops everything. Give `halt_exc` a type your runner treats as "stop here" if a denied step must not let the run continue.

### `GovernanceConfig`

| Field | Default | Meaning |
|-------|---------|---------|
| `send_tool_start_event`, `send_tool_end_event` | on | Report tool start and end |
| `send_llm_start_event`, `send_llm_end_event` | on | Report model calls |
| `send_signal_events` | on | Send the user's message as a signal, which goal-alignment and drift checks compare activity against. Turn it off if the Guardrails service is unavailable, or sessions can end without a terminal event |
| `fail_hard_on_auth_error` | on | A rejected credential (401 or 403) fails the run |
| `hitl.enabled`, `hitl.poll_interval_ms` | on, 5000 | Approval polling |
| `tool_type_map` | none | Tool name to `http`, `database`, `builtin`, or `a2a`, for Python-function tools |

## Approvals

When Core answers `require_approval`, the SDK polls until a person decides in [Approvals](/approvals). A poll with no decision is pending, never approved. Polls use Core's approval ID. If `hitl.enabled` is off, a required approval halts the call. If the wait ceiling passes, the call does not proceed.

## Event Ordering

Core orders a session's events by the timestamp the SDK stamps. The SDK gives every event a strictly increasing timestamp within a run plus a gapless `sequence` number, so parallel tool rounds and clock corrections do not reorder the timeline. Completion is sent from `finally`, on success, exception, denial, and cancellation, so no activity is left unpaired.

## Related

- [Getting Started with Citadel](/getting-started/citadel)
- [Approvals](/approvals)
- [Agent Identity](/core-concepts/agent-identity)
