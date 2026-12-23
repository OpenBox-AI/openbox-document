---
title: Agent Settings
description: "Configure individual agent settings: Set trust tier, assign policies, adjust monitoring level, and require approvals for specific actions."
llms_description: Configure agent details and risk profile
sidebar_position: 3
tags:
  - agent-management
---

# Agent Settings

The **Settings** tab on an agent's detail page lets you manage every aspect of the agent after it has been registered. Open it by navigating to **Agents → select an agent → Settings**, or by choosing **Settings** from the **⋮** actions menu in the agent table.

Settings is divided into five sections: [General](#general-settings), [Risk Configuration](#risk-configuration), [Lineage](#lineage), [API Access](#api-access), and [Danger Zone](#danger-zone).

## General Settings

![General Settings](/img/agents/settings-general.webp)

Use this section to update the core identity and organizational assignment of the agent.

| Field           | Description                                                                 |
| --------------- | --------------------------------------------------------------------------- |
| **Agent Icon**  | Change the icon from the built-in library or upload a custom image          |
| **Agent Name**  | Editable display name shown throughout the dashboard                        |
| **Description** | Free-text summary of what the agent does                                    |
| **Teams**       | Multi-select dropdown to assign the agent to one or more teams              |
| **Agent DID**   | Only for agents created before workload identity: the read-only [decentralized identifier](/core-concepts/agent-identity#agents-created-before-workload-identity) (`did:aip:...`). Click to copy. Workload-identity agents have no DID |
| **Tags**        | Add freeform tags for filtering and organization                            |

Click **Save Changes** to persist any edits.

:::tip
You can reassign an agent to different teams at any time from this section — you are not limited to the team chosen during [registration](/dashboard/agents/registering-agents).
:::

## Risk Configuration

This section displays the agent's current risk posture as determined by the [Risk Profile](/trust-lifecycle/assess) parameters.

At a glance you can see:

- **Trust Tier badge** — the agent's current tier (e.g. TIER 2)
- **Risk Level label** — human-readable level (e.g. Medium)
- **Trust Score** — the calculated 0–100 score

Expand **View All Parameters** to inspect the full set of Base Security, AI-Specific, and Impact parameter values that produced the current score.

### Recalculate Trust Score

Click **Recalculate Trust Score** to trigger a fresh calculation based on the current parameter values. The panel shows a **Last calculated** timestamp so you can see when the score was last updated.

### Adjust Risk Level

Click **Adjust Risk Level** to modify the underlying risk profile parameters. See the [Assess](/trust-lifecycle/assess) documentation for a full description of each parameter and how it influences the trust score.

## Lineage

The **Lineage** section appears when the agent runtime is linked to a [Project](/dashboard/projects). Use it to inspect and update how the runtime maps back to repository history.

| Field | Description |
|-------|-------------|
| **Project** | Repository project the runtime belongs to. |
| **Repository Agent** | Logical path-mapped agent inside the project. |
| **Linked Branch** | Branch associated with this runtime. |
| **Branch Status** | Whether the linked branch still exists in the connected repository. |

### Update Linked Branch

Use the branch dropdown to move the runtime to another synced repository branch. This is useful when a developer changes feature branches, a runtime moves from development to staging, or the previous branch is deleted.

If the linked branch no longer exists, OpenBox shows a warning in the **Lineage** tab and in this settings section:

```
Update linked branch to continue receiving lifecycle updates.
```

Changing the linked branch affects future lineage attribution only. Existing sessions, governance snapshots, and lifecycle events remain preserved for audit history.

## API Access

![API Access](/img/agents/settings-api-access.webp)

Manage how the agent authenticates with OpenBox. Two independent credentials live here:

- The **API key** (`obx_live_*` / `obx_test_*`) — the bearer token used on every request
- The **agent identity**. New agents use a [workload identity](/core-concepts/agent-identity) (the method shows as **Provider workload identity**); agents created before it use a `did:aip:` DID with an Ed25519 key

The panel shows the API key status and the agent's identity method. The DID, key rotation and signed-request controls below appear only for agents that have a DID.

| Detail              | Description                                              |
| ------------------- | -------------------------------------------------------- |
| **Primary API Key** | Masked key value with an **Active** status badge         |
| **Created**         | Date the key was generated                               |
| **Last used**       | Timestamp of the most recent API call made with this key |
| **Identity method** | **Provider workload identity** for new agents, or **OpenBox DID** for older agents |
| **Agent DID**       | `did:aip:<uuidv5>` for DID agents only |
| **Signed requests** | DID agents only: whether OpenBox rejects governance requests that aren't signed |

### Rotate Key

Click **Rotate Key** to generate a new API key. The previous key is immediately invalidated. Copy the new key when prompted — it is only displayed once.

:::warning
Rotating a key invalidates the old key immediately. Any running agent instances using the old key will fail to authenticate until they are updated with the new key.
:::

### Revoke Key

Click **Revoke Key** to permanently revoke the API key. This is a destructive action — the agent will no longer be able to authenticate and a new key must be generated before it can resume operations.

### Provision DID

For agents created before workload identity. Visible only when such an agent has no DID yet. New agents never need it.

![Provision DID](/img/agents/settings-api-access-provision.webp)

Click **Provision DID** to generate a new Ed25519 keypair and assign the agent a `did:aip:` identifier. The **Save Your Agent Credentials** dialog opens with the new DID, the plaintext private key, and the SDK environment variables (`OPENBOX_AGENT_DID`, `OPENBOX_AGENT_PRIVATE_KEY`) pre-formatted for copy-paste into your agent's secret store.

![Save Your Agent Credentials dialog](/img/agents/settings-api-access-credentials-dialog.webp)

Provisioning does **not** turn on [signed requests](#signed-requests): the agent keeps working on its API key alone until you enable them.

:::warning
The private key is shown **once** in this dialog and is not stored by OpenBox. Copy it (or the env-var block) before clicking **I've Saved the Credentials**. If you lose it, use [Rotate DID Key](#rotate-did-key).
:::

:::warning
Deploy the new private key to the agent before you click **Enable Signed Requests**. Once enabled, requests that are not correctly signed fail.
:::

### Rotate DID Key

Visible once a DID is provisioned (DID agents only).

Click **Rotate DID Key** to issue a fresh signing key for the agent. The DID, API key, and governance history are unchanged. The new private key is shown once; the current key keeps working until you commit.

| What changes | What stays the same |
| --- | --- |
| Private key (update the agent's secret) | DID |
| | API key |
| | Governance history |

:::warning
Deploy the new private key to the agent before you commit. Commit becomes available only after the running agent proves it holds the new key; after commit, the old key stops working.
:::

### Signed requests

A newly provisioned DID key is not enforced: the identity method shows **Unsigned (legacy)**, the card shows that the key is provisioned but signing is not enforced, and OpenBox accepts requests on the API key alone.

While signing is not enforced, click **Enable Signed Requests**. The dialog first proves that the running agent already holds the key, then requires every later governance request to carry a valid signature. Until you commit, the agent keeps working on its API key alone. The button disappears once signing is enforced.

Signing cannot be switched off once enabled. **Revoke Identity Key** (requires the Manage principal permission) disables the key immediately and returns the agent to API-key-only authentication. It cannot be undone: to sign again, provision a new DID key and enable signed requests again.

Agents without a DID don't show these controls.

See [Agent Identity](/core-concepts/agent-identity) for the concept overview.

## Danger Zone

![Danger Zone](/img/agents/settings-danger-zone.webp)

Actions in this section have significant impact on the agent's operational status and cannot always be easily undone.

The current agent status is displayed at the top of the section (e.g. **Active**, **Paused**, or **Revoked**).

### Pause Agent

Temporarily stops the agent from processing requests. While paused:

- The agent cannot start new sessions
- Existing in-flight sessions will complete but no new work is accepted
- The agent can be **resumed** at any time to restore normal operation

### Revoke Agent Access

Immediately revokes all API keys and disconnects any active integrations. This is a permanent action:

- All API keys are invalidated
- Active integrations are disconnected
- The agent's data and history are preserved for audit purposes
- The agent cannot be reactivated — a new agent must be registered to replace it

:::danger
Revoking an agent is irreversible. Use **Pause** if you only need to temporarily disable the agent.
:::

### Recent Administrative Actions

An audit trail at the bottom of the Danger Zone shows a chronological log of key changes made to the agent, including:

- API key rotations and revocations
- Rate limit updates
- Status changes (paused, resumed, revoked)
- Agent creation event

Each entry shows the action, timestamp, and the user who performed it.

## Next Steps

- **[Wrap an Existing Agent](/getting-started/temporal/wrap-an-existing-agent)** — Already have a Temporal agent? Add the OpenBox trust layer
- **[Run the Demo](/getting-started/temporal/run-the-demo)** — Clone the demo repo and see governance in action
- **[Agents](/dashboard/agents)** — View and manage all registered agents
