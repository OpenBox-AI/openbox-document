---
title: Control Library
description: "What is the Control Library, and how do I manage guardrails, policies, and behavioral rules once for every agent in my organization?"
llms_description: Org-wide guardrails, policies, behavior rules attached to agents
sidebar_position: 9
tags:
  - governance
  - guardrails
  - policy-authoring
---

# Control Library

The Control Library is where your organization writes its **controls** once and attaches them to agents. A control is one [guardrail](/trust-lifecycle/authorize/guardrails), one [policy](/trust-lifecycle/authorize/policies) (Rego rule), or one [behavioral rule](/trust-lifecycle/authorize/behaviors). Agents do not own rules. An agent's rules are the controls attached to it.

```mermaid
flowchart LR
    Library["Control Library<br/>(org-wide)"] -->|attach| Agent1[Agent A]
    Library -->|attach| Agent2[Agent B]
    Library -->|attach to role| Role[Agent role]
    Role --> Agent3[Agent C]
```

## How controls reach an agent

| Path | Who can change it | Notes |
|------|-------------------|-------|
| Attached directly to an agent | `update:` permission for that control kind | Switch the attachment on or off per agent |
| Attached to a role the agent holds | `manage:role` | Every agent with the role inherits it |

A control an agent already inherits through a role cannot also be attached directly. Manage it on the role instead.

On and off belong to the **attachment**, not the control. The same control can be on for one agent and off for another.

## Ordering

| Kind | Order | Effect |
|------|-------|--------|
| Policies | Priority (higher first) | Set by reordering the list |
| Behavioral rules | Priority (higher first) | Set by reordering the list |
| Guardrails | Position within the processing stage (Pre or Post) | Lower runs first |

New controls are appended at the end. Ordering is a property of the control, so it is the same on every agent and role. Only a reorder changes it.

## Changes and versions

Each control kind is versioned as a set. Every create, edit, reorder, or delete is one immutable commit, and attachments always follow the latest commit. There is no rollback and no per-rule history. If two people edit the same control, the second save is refused with a version conflict instead of overwriting the first.

Names are unique per kind. Deleting a control detaches it from every agent and role.

## Usage and stats

Each control shows how many roles, direct agents, and distinct agents currently use it. The library header shows totals for the kind: controls, in use, attached to roles, and used by agents.

## Permissions

| Action | Permission |
|--------|------------|
| View a kind | `read:agent_policy`, `read:agent_guardrail`, or `read:agent_behavior_rule` |
| Create, edit, reorder, delete | `manage:governance_control` |
| Attach to an agent | `update:` permission for that kind |
| Attach to a role | `manage:role` |

## Organizations not yet moved to the Control Library

Each organization moves to the Control Library in stages. Until yours has moved, per-agent configuration under **Agent → Authorize** keeps working and the **Control Library** navigation item is hidden (opening the page directly reports that it is not enabled). After the move, the per-agent configuration endpoints return `410 Gone` and you attach controls from the library instead.

## Next Steps

- [Control Library in the dashboard](/dashboard/control-library)
- [Authorize phase](/trust-lifecycle/authorize)
- [Glossary](/glossary)
