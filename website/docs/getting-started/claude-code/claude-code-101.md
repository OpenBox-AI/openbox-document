---
title: What Catalyst Checks
description: "What does OpenBox Catalyst check in Claude Code and Codex, how do the two tools differ, and who can answer when an action is held?"
llms_description: "What Catalyst checks in Claude Code and Codex, and who answers holds"
sidebar_position: 1
tags:
  - getting-started
  - claude-code
  - codex
  - catalyst
---

# What Catalyst Checks

Claude Code and Codex plan, read and edit files, run shell commands, and call MCP tools. Catalyst does not change that. It hooks each tool's own extension points, so the tool asks Catalyst before it acts.

## The Check Order

Before an eligible prompt or tool call, Catalyst runs the local checks first, then asks the platform in Organization mode:

```mermaid
flowchart LR
    A["Prompt or tool call"] --> B["Safety checks"]
    B --> C["Session goal and rules"]
    C --> D["Repository and personal rules"]
    D --> E{"Organization mode?"}
    E -->|Yes| F["Organization policy verdict"]
    E -->|No| G["Decision"]
    F --> G
```

| Check | What it covers |
|---|---|
| [Safety checks](/catalyst/safety-checks) | Secrets and personal data, threats in prompts, tool calls and tool results, the organization block list, and OpenBox self-protection |
| [Goal and rules](/catalyst/sessions#goal-and-rules) | The objective and constraints of the session, taken from your prompts |
| [Rules](/catalyst/rules) | Repository and personal rules you wrote in plain language |
| Organization policy | In Organization mode, a verdict from the OpenBox platform for each gated prompt or tool call |

The answer is allow, warn, ask you, block, or halt the session. In Organization mode the platform verdicts are ALLOW, BLOCK, REQUIRE_APPROVAL, and HALT. A warning lets the action proceed. A denial returns the reason to the agent before the action runs.

## Safety Check Modes

Each safety check is **Off**, **Warn**, or **Block**.

| Preset | Behavior |
|---|---|
| **Recommended** (fresh install) | Warns on every check except the four optional ones below, blocks nothing |
| **Relaxed** | Like Recommended, with three noisy checks off |
| **Lockdown** | Blocks every check except the four optional ones below |

:::warning Four checks are off in every preset
**Cloud deletion**, **Database destruction**, **Infrastructure stack destruction**, and **Kubernetes deletion and secrets** stay **Off** in every preset, including Lockdown. Turn each one on yourself in **Settings → Safety checks**.
:::

Personal mode offers Off and Warn only. An organization lock sets a check for you, and its row shows who set it. This replaces the old observe-then-enforce switch: you start at Warn and tighten from there.

## Rules and Probation

A blocking rule created with the CLI starts in **probation**. In the app, a new Block rule takes effect at once while **Enforce now** is on; turn it off to start in probation. In probation, a rule only watches. It records what it would have held. Review the evidence, then **Arm Rule** to enforce it. You can replay a draft against recorded history first with `openbox rules test`.

## Claude Code and Codex Differences

| | Claude Code | Codex |
|---|---|---|
| Where hooks live | Administrator-managed settings | Administrator-owned requirements file |
| Organization approval | Holds the call until an approver decides, and denies it if nobody answers | Same hold and same denial |
| Local Ask rule | Claude Code shows its native question | Codex has no ask prompt, so the call is **blocked** with the question as the reason |
| Tool outcome | Separate success and failure hooks | Hook payloads carry the tool output but no exit code or error flag, so OpenBox cannot tell success from failure |
| Halt | Stops the session at once and refuses later calls in that run. Start a new session, or resume it: `--resume` starts a fresh run that is checked again | A tool-call halt refuses that call. A prompt halt stops the session. Later gated calls in that session are refused too |
| Notice on a gated call | Pre-tool warnings and refusals in the transcript | Notices in the terminal or app hook details. A halt appears as a block |
| API error event | Reported | Not reported |
| Reply and usage at turn end | Reported | Reported |

Codex hosted tools and `write_stdin` can lack a pre-tool hook. A missing hook, model call, or tool result does not prove that nothing happened, and Catalyst never fabricates a success from silence.

## Who Answers a Hold

| Situation | Who can answer |
|---|---|
| Eligible rule, goal, personal-data, or threat denial with **Let my agent decide** on (off by default) | The acting agent reviews the exact action and may revise, stop, or authorize one exact retry |
| **Let my agent decide** off | You answer in the coding chat with the numbered question, for example `Action 1: Allow once` or `Action 1: No` |
| Explicit exact rule blocks | The agent cannot release them. With **Let my agent decide** off, you release one only after a separate system confirmation outside chat |
| Protected-file, self-protection, and organization threat-policy denials | Not releasable by the agent. Stop or change the action |
| Organization approval | An authorized approver on the platform. You cannot approve your own request from the requesting machine |

Native Claude Code and Codex permissions still apply on top of Catalyst's answer. See [Decisions](/catalyst/decisions).

## Identity

In Organization mode the CLI registers each tool as an agent of your organization and creates its workload credentials itself. You never copy an identifier or key out of the dashboard. If you ever handle a credential, for example to move a registered agent to another machine, keep it out of chat.

## Next Steps

- [Set up Catalyst](/getting-started/claude-code/wrap-an-existing-session)
- [Safety checks](/catalyst/safety-checks) and [Rules](/catalyst/rules)
- [Configuration reference](/developer-guide/claude-code/configuration)
