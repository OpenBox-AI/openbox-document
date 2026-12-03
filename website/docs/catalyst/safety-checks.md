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

:::tip 🆕 New page in this review
Everything on this page is new.
:::

Built-in checks run on every gated action, before it runs.

| Group | Checks |
|---|---|
| **Commands** | Dangerous commands · Privilege escalation · Malicious packages · Uploads and metadata addresses |
| **Secrets & Data** | Secret in prompt · Secret in tool call · Secret in tool result · Sensitive files · Personal data |
| **Agent Behavior** | Tool changed after trust · Runaway loop · Powerful step after untrusted input · Destructive step without approval · Self-tamper |

## Strictness

Set it in **Settings → Safety Checks**:

- **Relaxed**
- **Recommended** (the default)
- **Lockdown**
- **Custom**, shown when you've changed individual checks.

Each check can be **Off**, **Watch Only** or **Block**. Some detectors always block, even under Watch Only; the check shows "N always blocked". Under *Recommended*, **Dangerous commands** and **Sensitive files** are watch-only. They block under *Lockdown*.

**Changes that lower protection** need your confirmation (Touch ID or password on macOS). An agent can't make them for you.

## When a check gets it wrong

- On a timeline row, choose **This is wrong → Mark as Wrong** (the reason is optional). A check that is marked wrong often enough steps back to watching only.
- On a finding, choose **False alarm**, **Real attack** or **Prevented a mistake**.

## Activity

The **Activity** page shows the history: **Goal Checks** (today or the last 7 days, by agent), **Findings**, and **Rule Activity** (7 or 30 days).
