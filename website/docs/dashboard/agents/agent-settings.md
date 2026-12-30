---
title: Agent Settings
description: "How do you configure an agent in OpenBox? Use the Settings tab to manage details, credentials, access, trust evaluation, risk level, pausing and deletion."
llms_description: Configure agent identity, access, risk and lifecycle
sidebar_position: 3
tags:
  - agent-management
---

# Agent Settings

The **Settings** tab on an agent's detail page manages an agent after it has been registered. Open it from **Agents → select an agent → Settings**.

A menu on the tab switches between these sections:

| Section | What you manage |
|---------|-----------------|
| [General](#general-settings) | Name, description, teams, tags |
| [Identity & Credentials](#identity--credentials) | API key, identity verification, workload authentication |
| [Access](#access) | Owner, roles, access enforcement |
| [Lineage](#lineage) | Linked repository branch (only when agent lineage is enabled for your organization) |
| [Trust Evaluation](#trust-evaluation) | Trust window and session flag threshold |
| [Risk Configuration](#risk-configuration) | Risk level |
| [Danger Zone](#danger-zone) | Suspend, pause, delete |

Some controls are hidden or disabled when your account lacks the matching permission.

## General Settings

![General settings](/img/agents/settings-general.webp)

| Field | Description |
|-------|-------------|
| **Agent Name** | Display name shown in the dashboard |
| **Description** | Free-text summary of what the agent does |
| **Teams** | The [groups](/administration/organization/teams) the agent belongs to. Add or remove them here |
| **Tags** | Freeform labels. Type a tag and press Enter |

Click **Save Changes** to apply your edits.

## Identity & Credentials

![Identity & Credentials](/img/agents/settings-identity-credentials.webp)

This section has three cards: **API Keys**, **Identity Verification** and **Workload Authentication**.

### API Keys

The API key (`obx_live_*` / `obx_test_*`) authenticates the agent's requests to OpenBox. The card shows the **Primary API Key** fully masked, with an **Active** badge and its **Last used** time.

| Button | What it does |
|--------|--------------|
| **Rotate Key** | After you confirm, issues a new key and invalidates the current one immediately |
| **Revoke Key** | After you confirm, removes the key. Anything using it stops working |
| **Issue New Key** | Shown when the agent has no active key. Issues one |

A new key is shown once, in the **Save Your Agent Credentials** dialog. Store it before you click **I've Saved the Credentials**.

:::warning
Rotating or revoking takes effect immediately. Running agent instances that use the old key fail to authenticate until you give them a new one.
:::

### Identity Verification

The card shows how OpenBox verifies the agent's runtime: the method (**Provider workload identity** for new agents), a status (**Ready**, **Change pending**, **Setup required** or **Access paused**), the active identity and when it was last verified. Expand **Technical details** for the credential in use. When there is history, an **Authority history** table lists earlier assignments. Retained assignments are for diagnosis only and are never used as a fallback.

See [Agent Identity](/core-concepts/agent-identity) for the concepts.

### Workload Authentication

This card shows the service account the runtime uses: **Authority** (OpenBox, Okta or Microsoft Entra ID), **Client ID** and **Key ID**. It shows **Not configured** until an identity is activated.

To change the identity:

1. Click **Manage runtime identity**.
2. Select an unassigned identity from the active identity provider, or create one where the provider allows it. Enter a **Change reason** and click **Prepare candidate**.
3. When the status is **Proof required**, the operator of the agent runtime proves possession of the candidate private key from the runtime. Expand **Runtime proof instructions** on the card for the SDK call.
4. When the status is **Ready to activate**, click **Activate identity**, enter an activation reason and confirm.

The current credential stays active until you activate the new one. Activation switches immediately, and the previous credential stops authenticating. A change expires if you don't activate it in time, and **Cancel change** discards it.

### DID agents

Agents created before [workload identity](/core-concepts/agent-identity#agents-created-before-workload-identity) verify with a `did:aip:` identifier and an Ed25519 key, or with the API key alone. New agents don't use a DID and don't show these controls.

| Button | When it appears | What it does |
|--------|-----------------|--------------|
| **Provision DID** | The agent has no DID | Creates the DID and private key, shown once with `OPENBOX_AGENT_DID` and `OPENBOX_AGENT_PRIVATE_KEY`. Signing is not enforced yet |
| **Change verification method** | Any agent without a workload identity | Moves between the OpenBox DID method and an Okta AI Agent identity |
| **Enable signed requests** | The DID key exists but signing is not enforced | See [Signed requests](#signed-requests) |
| **Rotate DID Key** | The agent has a DID | Issues a new private key, shown once. The current key keeps working until the runtime proves it holds the new one and the change commits |
| **Revoke Identity Key** | The agent has a DID and you have `manage:principal` | After you type the agent name, disables the key immediately and returns the agent to API-key-only authentication. It cannot be undone |

### Signed requests

A newly provisioned DID key is not enforced: the card shows **Key provisioned, signing not enforced**, and OpenBox accepts requests on the API key alone.

Deploy the private key to the agent, then click **Enable signed requests**. The runtime must prove it already holds the key. The change then commits, and every later request must carry a valid signature. Until it commits, the agent keeps working on its API key alone.

:::warning
To stop requiring signatures you have to revoke the identity key. To sign again, provision a new DID key and enable signed requests again.
:::

## Access

![Access settings](/img/agents/settings-access.webp)

| Card | What it shows or does |
|------|-----------------------|
| **Ownership & access** | **Owner**, number of **Groups** and **Access status**. Use **Set user owner** or **Set group owner** to change the owner, or **Resource Access** to open the organization's access grants |
| **Roles** | [Agent roles](/administration/identity-and-access#agent-roles-and-resource-access) the agent holds, directly or through a group. **Attach role** adds one. Only directly attached roles can be detached here |
| **Permission projection** | Read-only health of the organization's signed permission projection |
| **Access enforcement** | How this agent applies Resource Access decisions: **Inherit**, **Monitor** or **Enforce**. Visible with `manage:authorization_config`. **Enforce** cannot be selected while projection health is unavailable, or when the organization's projection is in Enforce and not yet ready |

## Lineage

This section appears when agent lineage is enabled for your organization. For a runtime linked to a [Project](/dashboard/projects), it shows the **Project**, the **Project agent** and the **Version control branch**. An unlinked runtime shows **This runtime is not linked to an OpenBox project yet.**

To move the runtime to another branch, select it and click **Update branch**. **View runtime lineage** opens the runtime's page in the project.

If the linked branch no longer exists, the section menu marks **Lineage** with a warning icon and the section shows:

```
Update linked branch to continue receiving lifecycle updates.
```

## Trust Evaluation

![Trust Evaluation settings](/img/agents/settings-trust-evaluation.webp)

| Field | Range | Default | Description |
|-------|-------|---------|-------------|
| **Trust Window Size** | 1–500 | 50 | Number of recent sessions in the rolling window used to evaluate trust. See [Trust Scores](/core-concepts/trust-scores) |
| **Flag Threshold** | 1–100 | 5 | A session is flagged for review when its rule triggers reach this number |

Click **Save Changes** to apply.

## Risk Configuration

![Risk Configuration](/img/agents/settings-risk-configuration.webp)

Choose one of four risk levels:

| Level | Intended for |
|-------|--------------|
| **Level 1 - Minimal Risk** | Read-only access, internal research, no external APIs |
| **Level 2 - Low Risk** | Internal automation, limited writes, monitored external calls |
| **Level 3 - Medium Risk** | Customer data access, external API calls, financial reads |
| **Level 4 - High Risk** | Production admin, financial writes, PII access |

The **Current** label marks the level that matches the agent's present trust score tier. Select another level and click **Update Risk Level**. This replaces all the [risk profile parameters](/trust-lifecycle/assess) with that level's template and recalculates the trust score.

:::warning
Updating the risk level also resets the behavioral and alignment components of the trust score to 100 and clears violation penalties.
:::

## Danger Zone

![Danger Zone](/img/agents/settings-danger-zone.webp)

### Agent lifecycle

The card shows **OpenBox access** and **Runtime** status.

| Action | Effect |
|--------|--------|
| **Suspend** | Stops runtime processing and removes effective access. **Reactivate** restores both |
| **Pause runtime** (under **Advanced runtime control**) | Pauses only the runtime. Roles, groups and Resource Access are unchanged. **Resume runtime** restores it. Available while access is active |

While an agent is suspended, only Admins can open it on the Agents page.

Suspending needs `manage:principal`. Pausing the runtime needs `manage:authorization_config`.

A developer agent can also be switched off automatically, for example when its owner no longer holds the Developer role. The card then explains why and how to bring it back.

### Delete agent

Click **Delete agent** and confirm. This needs `delete:agent` and cannot be undone:

- The agent's runtime credential is revoked
- Pending sessions are halted and pending approvals are closed
- Sessions, logs and audit history are kept

:::danger
Deletion is permanent. To stop an agent temporarily, use **Suspend** or **Pause runtime**.
:::

## Next Steps

- **[Wrap an Existing Agent](/getting-started/temporal/wrap-an-existing-agent)** - Add the OpenBox trust layer to a Temporal agent
- **[Run the Demo](/getting-started/temporal/run-the-demo)** - Clone the demo repo and see governance in action
- **[Agents](/dashboard/agents)** - View and manage all registered agents
