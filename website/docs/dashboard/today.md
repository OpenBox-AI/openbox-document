---
title: Today
description: "What did my developers' coding agents get blocked from doing in the last 24 hours, and how do I allow or report a block?"
llms_description: Last 24 hours of safety blocks across coding agents
sidebar_position: 6
tags:
  - catalyst
  - observability
  - guardrails
---

# Today

**Today** is the daily safety check across your developers' coding agents. It covers the last 24 hours of activity reported by devices running [OpenBox Catalyst](/catalyst) and shows what was stopped and why. It is in the sidebar for anyone who can read agents.

## Counts

Four tiles summarize the last 24 hours:

| Tile | Meaning |
|------|---------|
| **Safety blocks** | Actions that were blocked |
| **Held** | Actions held instead of blocked |
| **Watched** | Actions a check flagged while running in watch-only mode: recorded, not blocked |
| **Allowed once** | Blocks a developer overrode for a single action |

## Safety blocks

The table lists the newest blocked and held findings, up to 100 of each. If more exist, the page says it is showing the newest 100 blocked and 100 held. With nothing to show, it reads "Nothing was blocked or held in the last 24 hours."

| Column | What it shows |
|--------|---------------|
| **Time** | When the finding occurred |
| **Outcome** | **Blocked** or **Held** |
| **Rule** | The rule's title and its ID |
| **Check** | The built-in check, or the category for a known-attack rule |
| **Tool** | The tool the agent used |
| **Path** | The file path involved, if any |
| **Device** | A short device ID (hover for the full ID) |
| **Command** | The captured command. Shown only when a device captured content for at least one listed finding |
| **Actions** | **Allow on this device** and **Report** |

### Allow on this device

**Allow on this device** does not change anything from the dashboard. It opens a dialog with an instruction to copy. The command that the dialog names, `openbox safety findings`, is not in current Catalyst releases. Instead, the developer answers the numbered question in the coding chat on that device, for example `Action 1: Allow once`. Allows are applied on the developer's device only. See [Decisions](/catalyst/decisions).

### Report

**Report** (shown to users who can update agents) marks a finding as a **False alarm** or a **Real attack**. A reason is required, 3 to 500 characters. Your label counts toward the rule's false-alarm rate and is audited. The dialog also lists existing marks from the terminal and the dashboard; each can be revoked with a reason.

## Related

- **[Protection](/dashboard/protection)**: Devices, coverage, settings, and block lists
- **[Safety Checks](/catalyst/safety-checks)**: The built-in checks and strictness presets in Catalyst
