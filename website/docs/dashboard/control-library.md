---
title: Control Library
description: "How do I create, order, and attach guardrails, policies, and behavioral rules from the Control Library page?"
llms_description: Control Library page for creating and attaching controls
sidebar_position: 8
tags:
  - governance
  - guardrails
  - configuration
---

# Control Library

**Control Library** in the main navigation lists every control your organization has written: guardrails, policies, and behavioral rules. See [Control Library](/core-concepts/control-library) for the model.

If your organization has not moved to the Control Library yet, the navigation item is hidden and you keep configuring controls per agent. Opening the page directly shows "The control library is not enabled for this organization".

## What you can do

| Task | How |
|------|-----|
| Browse a kind | Pick **Guardrails**, **Policies**, or **Behavior**. Only kinds you can read are listed. |
| Create a control | Use the create action for that kind. The fields match the per-agent forms described in [Guardrails](/trust-lifecycle/authorize/guardrails), [Policies](/trust-lifecycle/authorize/policies), and [Behavioral Rules](/trust-lifecycle/authorize/behaviors). |
| Create from a template | Available for guardrails, policies, and behavioral rules. |
| Reorder | Drag rows, or move a row to a position, then confirm. |
| Edit or delete | Open a control. Deleting detaches it from every agent and role. |
| See where it is used | The control page lists the roles and direct agents that use it. |

Creating, editing, reordering, and deleting require `manage:governance_control`.

## Attach a control to an agent

1. Open the agent and go to **Authorize**.
2. Pick **Guardrails**, **Policies**, or **Behavior** and use the attach action (for guardrails, **Attach pre-processing guardrail** or **Attach post-processing guardrail**) to choose a control from the library.
3. Switch the attachment on or off for this agent.

The agent's Authorize tab shows library stats and the order, but you reorder only from the Control Library page.

## Next Steps

- [Control Library concept](/core-concepts/control-library)
- [Authorize phase](/trust-lifecycle/authorize)
