---
title: Protection and Settings
description: "Manage agent protection in OpenBox Catalyst: verify, scan and diagnose agents, pause and resume protection, and every Settings tab."
llms_description: "Catalyst protection page, pause and settings tabs"
sidebar_position: 9
tags:
  - catalyst
  - configuration
---

# Protection and Settings

:::tip 🆕 New page in this review
Everything on this page is new.
:::

## Protection

| Tab | What it's for |
|---|---|
| **Agents** | Each agent's state (*Protected*, *Not Protected*, *Not Installed*, *Needs Attention*). Actions: **Protect**, **Verify Model**, **Verify Protection**, **Open Session…**, **Settings**. Hooks from an older user-level install show **Move to Administrator Install**. |
| **Scan** | **Scan This Mac** / **Scan This PC** checks your coding tools' configuration for risky setups. Fix what it finds, then **Rescan to verify**. |
| **Diagnostics** | A full health check, with a suggested fix for each problem. |

### Pause and resume

**Settings → General → Pause OpenBox** (or **Pause OpenBox…** in the menu bar). Available on macOS and Windows in Personal mode.

Pausing asks for Touch ID or your password (macOS) or a confirmation dialog (Windows). Your settings, rules and history are kept. A pause lasts until you choose **Resume OpenBox**, including across a relaunch.

## Settings

| Tab | What's in it |
|---|---|
| **General** | **Account:** mode, organization, **Connect…** / **Sign In…**, **Switch to Personal…** (events stop going to your organization). **Appearance** (System, Light, Dark). **Notifications**. **Default Model** and effort, used for FinOps, Work Receipts and rule checks. **Pause / Resume OpenBox**. **Encrypted backup → Export Backup**, **Restore from backup → Restore Backup**. **Uninstall OpenBox**. |
| **One tab per agent** | **Sent to OpenBox** (Organization mode): *Send prompts and command text* (secrets are removed first), *Send activity to OpenBox*, *Send token usage*. **Goal & Session Rules:** *Keep the agent on its goal*; *When the agent goes off its goal* (Warn or Block); the goal-check model. **Advanced:** *Show findings in the session*, *Detect secrets*, *Send without delay*, *Apply organization rules*, *Deny if no one answers in* (seconds). |
| **Safety Checks** | Strictness preset, and per-check Off / Warn / Block (Block only in Organization mode). See [Safety Checks](./safety-checks.md). |
| **Browser Chats** | *Watch Claude and ChatGPT in browsers and desktop apps* routes those chats through a local relay. Turning it on sets the system proxy and trusts the relay's certificate, so it needs your administrator password. |
| **Privacy** | *Keep detailed records for* 1 Week, 1 Month, 3 Months or 1 Year. **Clear All…** FinOps data (you type CLEAR to confirm). **What Leaves This Mac** shows content or metadata only, per agent. **Saved Evidence**. *Share app analytics*. See [Data and Privacy](./data-and-privacy.md). |

Changes wait for you to choose **Save**. If you close the window with unsaved changes, Catalyst asks whether to save, discard or cancel.
