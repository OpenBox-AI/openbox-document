---
title: Configuration
description: "Configure the OpenBox Mastra SDK with environment variables and runtime options for production governance."
llms_description: Mastra SDK configuration reference
sidebar_position: 3
tags:
  - sdk
  - mastra
  - configuration
---

# Configuration

The Mastra SDK can be configured through environment variables or explicit options passed to `withOpenBox()` and `parseOpenBoxConfig()`.

## Configuration Precedence

Configuration is resolved in this order:

1. Explicit options passed in code
2. Environment variables
3. SDK defaults for optional fields

`apiUrl` and `apiKey` are always required from either code or environment.

## Environment Variables

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `OPENBOX_API_URL` | Yes | - | OpenBox Core base URL |
| `OPENBOX_API_KEY` | Yes | - | OpenBox API key |
| `OPENBOX_WORKLOAD_PRIVATE_KEY` | Yes, for new agents | — | Workload private key printed when you create the agent |
| `OPENBOX_AGENT_DID`, `OPENBOX_AGENT_PRIVATE_KEY` | Only for agents created before workload identity | — | DID and base64 Ed25519 seed of a DID agent |
| `OPENBOX_VALIDATE` | No | `true` | Validate the API key at startup |
| `OPENBOX_GOVERNANCE_POLICY` | No | `fail_open` | Behavior when OpenBox is unavailable |
| `OPENBOX_GOVERNANCE_TIMEOUT` | No | `30` | Timeout in seconds for evaluate and approval calls |
| `OPENBOX_HITL_ENABLED` | No | `true` | Enable approval suspension or polling |
| `OPENBOX_HTTP_CAPTURE` | No | `true` | Capture text HTTP bodies and headers |
| `OPENBOX_INSTRUMENT_DATABASES` | No | `true` | Enable supported database instrumentation |
| `OPENBOX_INSTRUMENT_FILE_IO` | No | `false` | Enable file operation capture |
| `OPENBOX_SEND_START_EVENT` | No | `true` | Emit `WorkflowStarted` |
| `OPENBOX_SEND_ACTIVITY_START_EVENT` | No | `true` | Emit `ActivityStarted` |
| `OPENBOX_SKIP_ACTIVITY_TYPES` | No | `send_governance_event` | Skip matching activity types |
| `OPENBOX_SKIP_SIGNALS` | No | empty | Skip matching signal names |
| `OPENBOX_SKIP_WORKFLOW_TYPES` | No | empty | Skip matching workflow or agent workflow types |
| `OPENBOX_DEBUG` | No | `false` | Enable summarized debug logging |

## Core Runtime Options

| Option | Default | Use it to |
| --- | --- | --- |
| `apiUrl` | required | Point the SDK at OpenBox Core |
| `apiKey` | required | Authenticate evaluate and approval calls |
| `workloadPrivateKey` | unset (reads `OPENBOX_WORKLOAD_PRIVATE_KEY`) | Authenticate as the registered agent (workload identity) |
| `agentDid`, `agentPrivateKey` | unset | Only for agents created before workload identity |
| `validate` | `true` | Fail fast on invalid credentials or insecure URLs |
| `onApiError` | `"fail_open"` | Choose availability versus strict enforcement during outages |
| `governanceTimeout` | `30` | Set the API timeout in seconds |
| `hitlEnabled` | `true` | Enable approval handling |
| `httpCapture` | `true` | Capture text HTTP payloads and headers |
| `instrumentDatabases` | `true` | Enable supported DB instrumentation |
| `instrumentFileIo` | `false` | Enable file operation telemetry |
| `sendStartEvent` | `true` | Emit `WorkflowStarted` |
| `sendActivityStartEvent` | `true` | Emit `ActivityStarted` |

## Recommended Production Baseline

| Setting | Recommended value | Why |
| --- | --- | --- |
| `validate` | `true` | Catch bad credentials or insecure URLs during startup |
| `onApiError` | explicit per environment | Avoid accidental fail-open or fail-closed behavior |
| `httpCapture` | `true` unless payload sensitivity blocks it | Preserve request context for policy and troubleshooting |
| `instrumentDatabases` | `true` | Low-friction visibility into data access |
| `instrumentFileIo` | `false` until needed | Reduce noise and sensitive-path exposure |
| `skipSignals` | Do not skip `agent_output` by default | That signal carries agent output and model telemetry |
| `OPENBOX_WORKLOAD_PRIVATE_KEY` | Secret manager only | Prevents agent identity material from being shared or committed |

## Example

```ts
import { withOpenBox } from "@openbox-ai/openbox-mastra-sdk";

await withOpenBox(mastra, {
  apiKey: process.env.OPENBOX_API_KEY,
  apiUrl: process.env.OPENBOX_API_URL,
  workloadPrivateKey: process.env.OPENBOX_WORKLOAD_PRIVATE_KEY,
  validate: true,
  onApiError: "fail_open",
  governanceTimeout: 30,
  hitlEnabled: true,
  httpCapture: true,
  instrumentDatabases: true,
  instrumentFileIo: false,
  sendStartEvent: true,
  sendActivityStartEvent: true,
  skipActivityTypes: ["send_governance_event"],
  skipSignals: [],
  skipWorkflowTypes: []
});
```

## Important Behavioral Notes

### Agent Identity

New agents use workload identity: set `workloadPrivateKey` from `OPENBOX_WORKLOAD_PRIVATE_KEY` (printed with the API key when you create the agent). See [Agent Identity](/core-concepts/agent-identity). Agents created before workload identity can still pass `agentDid` and `agentPrivateKey`.

Set the workload private key:

```bash title=".env"
OPENBOX_WORKLOAD_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----...-----END PRIVATE KEY-----"
```

#### Agents created before workload identity

These agents pass `agentDid` and `agentPrivateKey` (or set the two environment variables) together:

- `OPENBOX_AGENT_DID` must use the `did:aip:<uuid>` format.
- `OPENBOX_AGENT_PRIVATE_KEY` must be the base64 raw 32-byte Ed25519 seed returned by OpenBox.
- Setting only one of the two values fails SDK configuration parsing.
- The SDK never logs the private key.

The private key is returned only when the agent identity is provisioned or rotated. Store it as a per-agent secret and rotate it from OpenBox if it is exposed.

### Validation

Startup validation checks:

- API key format
- OpenBox URL format
- DID and private key are set together, for agents created before workload identity
- live API key validation unless `validate: false`

Use `validate: false` only for tests, local mocks, or fixture servers.

### Failure Policy

`fail_open` keeps the application running if OpenBox is unreachable. `fail_closed` stops governed execution when OpenBox cannot be reached after retries. Choose this intentionally before deployment.

### Skip Lists

Skip lists suppress emission of matching workflow, activity, or signal events. This is useful for reducing noise, but it can also hide telemetry you later expect in the UI.

## Next Steps

- [Event Model](/developer-guide/mastra/event-model)
- [Approvals and Guardrails](/developer-guide/mastra/approvals-and-guardrails)
- [Troubleshooting](/developer-guide/mastra/troubleshooting)
