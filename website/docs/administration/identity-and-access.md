---
title: Identity & Access
description: "How do I manage who can do what in OpenBox: roles, access grants, and the permissions an API key carries?"
llms_description: Roles, access grants, and API-key permissions in Identity & Access
sidebar_position: 2
tags:
  - organization
  - reference
---

# Identity & Access

**Identity & Access** in the sidebar is the console for people, agents, and API keys: who they are, which role each holds, and what access has been granted. What you see depends on the permissions you hold; a section you cannot read is hidden.

| Section | Contents |
|---------|----------|
| **Home** | Counts of users, agent identities, and API keys, plus recent identity and access changes |
| **Identity Provider** | The organization's identity provider and its rollout |
| **Directory** | **People**, **Agent identities**, **API keys**, **Groups**, and **Resources** (links to [AI Inventory](/dashboard/inventory)) |
| **Access** | **Roles**, **Agent roles**, and **Resource Access** |
| **Audit log** | Every identity and access administration change |
| **Integrations** | **Shared Signals**, when enabled (see [Identity Bridge](/administration/identity-bridge)) |

## Roles

A role is a named bundle of permissions assigned to people and groups. **Built-in roles** are read-only. **Custom roles** belong to your organization and need the `manage:role` permission to create or edit.

| Built-in role | What it is for |
|---------------|----------------|
| **Administrator** (`Admin`) | Full control: members, groups, organization settings, billing, API keys, SSO, and identity administration |
| **Developer** | Create and manage agents, projects, AI Inventory resources, and webhooks. Cannot change organization settings or billing |
| **Viewer** | Read-only access to agents, logs, reports, and the catalogs |
| **Security Operations** (`SOC`) | Read access to agents and logs, plus managing authorization configuration, principals, and roles, and acknowledging identity-bridge incidents |
| **Policy Author** (`Policy-author`) | Author groups, role and resource assignments, and AI Inventory resources |
| **Provider Administrator** (`Provider-admin`) | Manage identity-provider configuration and request a provider rollout |
| **Security Approver** (`Security-approver`) | Approve a provider rollout and reset a user's MFA |
| **Release Operator** (`Release-operator`) | Execute an approved provider rollout |

Per-resource Reader, Operator, and Owner grants are described in [Resource Catalog](/dashboard/resource-catalog).

## Granting access

| To give access to | Open | Click |
|-------------------|------|-------|
| **A person** | The person's page under **Directory → People** | **Assign role**, then choose an access role |
| **An agent** | The agent's page under **Directory** | **Attach role**, then choose an agent role |
| **A group** | The group's **Roles** tab | **Assign role** |

Every grant and revocation is recorded in the **Audit log**.

An API key is the exception: its permissions are set on the key itself (below), not through a role.

## Agent roles and Resource Access

**Agent roles** and **Resource Access** control what an agent may reach at runtime. **Resource Access** entries are reusable allow and deny rules for [AI Inventory](/dashboard/inventory) resources; you attach them to an agent role, and an agent holding that role gets that access. You find them under **Identity & Access → Resource Access** and on the role's **Resource Access** tab. How the runtime check works is described in [Agent IAM Gate](/trust-lifecycle/authorize/agent-iam-gate).

## API-key permissions

A platform API key (prefix `obx_key_`) authenticates calls to OpenBox's management API. It carries an explicit list of permissions instead of a role. See [Platform Operations](/administration/platform-operations#api-keys-platform-management-api) for how platform keys differ from an agent's own key.

| Field | Rule |
|-------|------|
| **Name** | Required, up to 255 characters |
| **Permissions** | Required, at least one |
| **Description** | Optional, up to 1000 characters |
| **Valid From**, **Expires At** | Optional. Expiry must be after the start |
| **IP allow-list** | Optional, up to 50 IPv4, IPv6, or CIDR entries |

Limits on what a key can hold:

- **You can only grant permissions you hold yourself.** This is checked when the key is saved, and not again later.
- **API-key management and SSO cannot be granted to a key**: `create:api_key`, `read:api_key`, `update:api_key`, `delete:api_key`, and `manage:sso` are excluded, which prevents a key from minting more access for itself.
- **IAM administration through a key** (`manage:iam_via_api_key`) can only be granted by an organization Admin.
- If a key already holds a permission only an Admin can change, a non-Admin cannot edit that key's permissions.

:::warning A key outlives its creator's access
A key keeps its permissions when the person who created it loses a role, is disabled, or is removed. When someone's access changes, review the keys they created and deactivate or delete the ones that should stop.
:::

The full key is shown **once**, when it is created. Copy it then; only a hash is stored.

## Related

- **[Organization](/administration/organization)**: Settings, audit log, webhooks, and security
- **[Platform Operations](/administration/platform-operations)**: Platform API keys and webhooks
- **[Billing & Plans](/administration/billing-and-plans)**: Billing permissions (`read:billing`, `write:billing`)
