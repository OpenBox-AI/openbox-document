---
title: OpenBox Catalyst
description: "OpenBox Catalyst is a desktop app that shows every coding-agent session, asks you when an agent needs a decision, warns about risky actions, stops what your rules forbid, and estimates what each task cost."
llms_description: "Desktop app governing Claude Code, Codex and Muse Code"
sidebar_position: 1
tags:
  - catalyst
  - overview
---

# OpenBox Catalyst

:::tip 🆕 New page in this review
Everything on this page is new.
:::

Your coding agents never stop. OpenBox Catalyst shows you what they did, lets you decide when they need you, warns you about risky actions, stops what your rules forbid, and estimates what each task cost.

**See · Control · Protect · Measure**

| | What you get |
|---|---|
| **See** | Every coding-agent session in one place, with a timeline of every prompt, tool call, model call and file change. |
| **Control** | A goal and rules for each session, taken from your prompts. When an agent drifts off its goal or breaks a rule, you decide in one click. |
| **Protect** | Built-in safety checks for dangerous commands, leaked secrets, sensitive files, malicious packages and agent misbehaviour. Most run before the action does. They warn by default. Coverage depends on the coding tool. |
| **Measure** | Estimated cost and tokens per task, what each task produced (commits, lines changed), and how efficient it was. |

**Works with:** Claude Code, Codex and Muse Code.

**Runs on:** macOS 13 or later, and Windows (per-machine install). On Linux there is no desktop app; use the [`openbox` CLI](./cli.md).

:::note
Some file names, the Windows installer and the CLI say **OpenBox**. They refer to the same product.
:::

## Two ways to run

| Mode | Shown in setup as | Who it is for | Where records go |
|---|---|---|---|
| **Personal** | **Just Me** | One developer, no OpenBox account | On your machine, not encrypted. Your history is not sent to OpenBox. Model checks go to the model you choose. |
| **Organization** | **My Organization** | Teams with an OpenBox platform (hosted or self-hosted) | Each coding tool on the machine is registered as an agent of your organization. Events, organization policy and approvals go to the platform. You sign in once as yourself. |

In both modes, model-assisted features (goal checks, rule checks, FinOps task naming) use **your own coding agent's model**, through the agent you have already signed in to. Catalyst also downloads a public model-price list so it can estimate costs. You can turn that off.

An organization can lock machines to Organization mode, so developers can't switch a tool to Personal.

## How it works

Catalyst installs **hooks** into each coding tool. Before the agent runs a tool call or sends a prompt, the tool asks Catalyst first. Catalyst checks the action against:

1. the built-in [safety checks](./safety-checks.md),
2. the session's [goal and rules](./sessions.md#goal-and-rules),
3. your [repository and personal rules](./rules.md), and
4. in Organization mode, your organization's policy.

The answer is one of: allow, warn, ask you, block, or halt the run.

Everything else, such as model calls, token usage and tool output, is recorded in the background.

Where a tool supports it, the hooks are written to its **administrator-managed settings file**, which needs administrator rights to change. That is why setup asks once for your administrator password.

| Tool | macOS | Windows |
|---|---|---|
| Claude Code | `/Library/Application Support/ClaudeCode/managed-settings.json` | `Program Files\ClaudeCode\managed-settings.json` |
| Codex | `/etc/codex/requirements.toml` | `ProgramData\OpenAI\Codex\requirements.toml` |
| Muse Code | your user settings (Muse has no admin location on macOS) | `Program Files\muse\hooks.json` |

Checks keep running when the app window is closed. The desktop app is a window onto your history, not the thing doing the checking.

## Next steps

- [Install and set up](./install-and-set-up.md)
- [Find your way around](./tour-of-the-app.md)
