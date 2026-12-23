---
title: Safety Checks
description: "The built-in OpenBox Catalyst safety checks for commands, secrets and agent behaviour, the strictness presets, and how to report a check that got it wrong."
llms_description: "Catalyst built-in safety checks and strictness"
sidebar_position: 6
tags:
  - catalyst
  - guardrails
---

# Safety Checks

Built-in checks run on every gated action, before it runs.

| Group | Checks |
|---|---|
| **Secrets and personal data** | Credential-shaped prompt content · Credential-shaped tool arguments · Credential-shaped tool results · Secret in model request · Personal data privacy · Personal data leaving the project |
| **Threats** | Threat in prompt · Threat in tool call · Threat in tool result |
| **Organization and self-protection** | Organization block list · OpenBox self-protection |

## Strictness

Set it in **Settings → Safety Checks**:

- **Relaxed**
- **Recommended** (the default)
- **Lockdown**
- **Custom**, shown when you've changed individual checks.

Each check can be **Off**, **Warn** or **Block**. *Recommended* warns on every check and blocks none. *Relaxed* turns three checks off (credential-shaped tool results, personal data privacy, secret in model request). *Lockdown* blocks every check. Personal mode offers Off and Warn only.

**Changes that lower protection** need your confirmation (Touch ID or password on macOS). An agent can't make them for you.

## When a check gets it wrong

- On a timeline row, choose **This is wrong → Mark as Wrong** (the reason is optional). A check that is marked wrong often enough steps back to Warn.
- On a finding, choose **False alarm**, **Real attack** or **Prevented a mistake**.

## Activity

The **Activity** page shows the history: **Goal Checks** (today or the last 7 days, by agent), **Findings**, and **Rule Activity** (7 or 30 days).
