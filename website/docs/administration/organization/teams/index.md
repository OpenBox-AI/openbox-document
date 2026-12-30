---
title: Groups (formerly Teams)
description: "How do I group people and agents in OpenBox, and what does group membership control?"
llms_description: Groups for membership, roles, and agent visibility
sidebar_position: 1
tags:
  - organization
  - agent-management
---

# Groups (formerly Teams)

Groups hold people and agents, and assign roles to them together. Teams are now groups: there is no separate Teams tab under **Organization**, and a team's ID is its group ID, so old team links open the matching group.

Click **Identity & Access** in the sidebar, then **Directory → Groups**.

![Groups list](/img/groups/groups-list.webp)

The list shows each group's name, description, and status (**Active** or **Disabled**), and has a search box. Groups synced from your identity provider carry a **Provider-managed** badge. Click a row to open the group.

## What membership controls

- **Which agents a person sees.** People without the Admin role see only the agents that are members of their groups, together with those agents' dashboard figures and governance events. A person in no group sees no agents. Admins see every agent.
- **What access people hold.** Access roles assigned to a group apply to its user members.
- **What access agents hold.** Agent roles linked to a group attach to its agent members.

Only OpenBox-managed and migrated groups affect which agents a person sees. Provider-managed and system-managed groups do not.

A group has no policies, guardrails, or behavior rules of its own, but an agent role linked to the group can bring controls with it.

## Create a group

1. Open **Identity & Access → Directory → Groups**
2. Click **Create group**
3. Enter a **Name** and, optionally, a **Description**
4. Click **Create group**

![Create group dialog](/img/groups/create-group.webp)

## Group detail

The header shows the group's name, description, and status. Six tabs sit below it.

| Tab | What it holds |
|-----|---------------|
| **Overview** | Source, status, description, and the **Edit**, **Disable** / **Enable**, and **Delete** buttons |
| **Members** | The people and agents in the group |
| **Roles** | Access roles assigned to the group, and its effective access |
| **Agent roles** | Agent roles linked to the group |
| **Owners** | The people who own the group |
| **Activity** | Identity and access changes related to the group |

![Group Overview tab](/img/groups/group-overview.webp)

### Members

Filter by **All**, **Users**, or **Agents**, or search by name. Use **Add user** or **Add agent** to add a member. **Remove** takes the member out of this group only: they lose the access inherited through it, and their other memberships and direct assignments are unchanged.

Members whose **Source** is **Migrated** can't be removed here. For an agent, remove the group in the agent's [General settings](/dashboard/agents/agent-settings#general-settings).

![Group Members tab](/img/groups/group-members.webp)

You can also choose an agent's groups when you [register it](/dashboard/agents/registering-agents), or change them later in the agent's [settings](/dashboard/agents/agent-settings).

### Roles

**Assign role** grants an [access role](/administration/identity-and-access#roles) to the group, and it applies to user members. **Revoke** removes it; members keep the access only if another assignment gives it to them. The **Effective access** panel lists what the group grants and the path each grant flows through.

![Group Roles tab](/img/groups/group-roles.webp)

### Agent roles

**Link agent role** attaches an [agent role](/administration/identity-and-access#agent-roles-and-resource-access) to every agent member, including agents added later. User members are unaffected. When you unlink a role, the agents lose its grants immediately unless they hold it directly or through another group.

![Group Agent roles tab](/img/groups/group-agent-roles.webp)

### Owners

**Add owner** records a person as an owner. Owners do not receive the group's access; ownership and membership are separate.

![Group Owners tab](/img/groups/group-owners.webp)

## Edit, disable, or delete a group

These buttons are on the **Overview** tab.

| Action | Effect |
|--------|--------|
| **Edit** | Changes the name and description |
| **Disable** | People stop receiving the access roles assigned to the group. **Enable** restores them. Members still see the group's agents |
| **Delete** | People lose the access they inherited from the group, including sight of its agents. You type the group name to confirm. Agents are not deleted, and audit history keeps the group name |

:::warning
Disabling or deleting a group does not take its agent roles away from agent members. Unlink the roles on the **Agent roles** tab first.
:::

## Provider-managed groups

Membership of a provider-managed group is managed in Okta and synced into OpenBox. The **Members** tab does not list its members; view and change them in Okta. The group grants nothing until you assign roles on the **Roles** tab, and it has no **Edit**, **Disable**, or **Delete** buttons. See [Identity & Access](/administration/identity-and-access) for the identity provider settings.

:::warning
Assigning the Developer role to a provider-managed group means people your directory adds to it hold Developer and raise your billed seat count.
:::

## Multi-agent timeline

Some groups show a **View timeline** button in the header. See [Multi-Agent Sessions](./multi-agent-sessions).

## Permissions

| Action | Permission | Built-in roles that hold it |
|--------|------------|-----------------------------|
| View groups | `read:openbox_group` | Admin, Developer, Viewer, SOC, Policy-author |
| Create, edit, disable, delete | `create:openbox_group`, `update:openbox_group`, `delete:openbox_group` | Admin, Policy-author |
| Add or remove members | `manage:openbox_group_membership` | Admin, Policy-author |
| Add or remove owners | `manage:openbox_group_ownership` | Admin, Policy-author |
| Assign or revoke access roles | `manage:access_entitlement_assignment` | Admin, Policy-author |
| Link or unlink agent roles | `manage:role` | Admin, SOC, Policy-author |

## Related

- [Multi-Agent Sessions](./multi-agent-sessions): one multi-agent run on a timeline
- [Identity & Access](/administration/identity-and-access): roles, access grants, and API keys
- [Agents](/dashboard/agents): the agent list
