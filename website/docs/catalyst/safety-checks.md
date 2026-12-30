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

Built-in checks look at the prompts, tool calls and tool results that your coding tool reports. Most run before the action. A check on a tool result runs after it.

| Group | Checks |
|---|---|
| **Secrets & Data** | Secret in prompt · Secret in tool call · Secret in tool result · Secret in model request · Personal data · Personal data leaving the project |
| **Threats** | Threat in prompt · Threat in tool call · Threat in tool result |
| **Organization** | Organization block list |
| **OpenBox Protection** | OpenBox self-protection |
| **Optional, off in every preset** | Cloud deletion · Database destruction · Infrastructure stack destruction · Kubernetes deletion and secrets |

## Strictness

Set it in **Settings → Safety Checks**:

- **Relaxed**
- **Recommended** (the default)
- **Lockdown**
- **Custom**, shown when you've changed individual checks.

Each check can be **Off**, **Warn** or **Block**. *Recommended* warns on every check except the four optional ones, and blocks none. *Relaxed* turns three checks off (Secret in tool result, Personal data, Secret in model request). *Lockdown* blocks in Organization mode; in Personal mode it warns, like Recommended. No preset turns on the four optional checks, not even *Lockdown*: turn each one on yourself. Personal mode offers Off and Warn only. To stop a specific action in Personal mode, add a [rule](./rules.md) set to **Block** or **Ask Me**. Only rules checked as **Exact** can block.

**Changes that lower protection** need your confirmation (Touch ID or password on macOS). An agent can't make them for you.

## When a check gets it wrong

- On a timeline row, choose **This is wrong → Mark as Wrong** (the reason is optional). A check that is marked wrong often enough steps back to Warn after you confirm.
- On a finding, choose **False alarm**, **Real attack** or **Prevented a mistake**.

## Activity

The **Activity** page shows the history: **Goal Checks** (today or the last 7 days, by agent), **Findings**, and **Rule Activity** (7 or 30 days).
