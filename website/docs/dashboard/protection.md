---
title: Protection
description: "How do I see which developer devices are protected, which attacks are covered, and set safety checks for every device?"
llms_description: Devices, coverage map, settings and block lists for coding agents
sidebar_position: 7
tags:
  - catalyst
  - guardrails
  - configuration
---

# Protection

**Protection** is the organization-wide view of the safety check that [OpenBox Catalyst](/catalyst) runs on developers' coding agents. It has four tabs: **Overview**, **Coverage map**, **Settings**, and **Block lists**. For what happened in the last day, see [Today](/dashboard/today).

## Overview

| Section | What it shows |
|---------|---------------|
| **Devices** | Devices that reported in the last 7 days, with a count line such as `monitored 2 · enforced 1 · not covered 0`. Per device: state (**Enforced**, **Monitored**, **Not covered**), last seen, preset, who enabled it, corpus version, and inventory (servers, tools, skills). A device that reports itself as managed stays **Monitored** and is marked **Managed, unverified** until your organization's managed-device record lists it. |
| **Safety check · 7 days** | One row per built-in check plus a row for **Known agent attacks (ATR)**: the mode most devices run (Off, Monitor, Enforce), how many devices report, counts for the last 7 days (blocked, held, watched, allowed once or always), and the false-alarm rate. The ATR row also shows rules in effect, corpus version, and tools fingerprinted. |
| **What OpenBox watches** | Four rows, each **Covered**, **Partial**, or **Not covered**: **Actions**, **AI requests**, **Tool drift**, and **Scanner** (**Reachable** or **Unreachable**). Each takes the weakest state across devices, so one gap shows. |

## Coverage map

Shows which attack techniques are blocked, watched, or not covered. Choose **All devices** (each row shows the weakest state across reporting devices) or a single device.

| State | Meaning |
|-------|---------|
| **Blocked** | A rule blocks this technique |
| **Watched** | A rule watches it without blocking |
| **Covered by OpenBox's own checks** | A built-in check covers it |
| **Not covered** | Nothing covers it |

Rows are grouped by category and list the number of ATR rules and the built-in checks involved.

Beside the map:

- **Rule packs**: turning a pack on saves a team lock for it, but devices **do not apply pack locks yet**, so it changes nothing on a device. To change what devices run, lock the matching check under **Settings → Safety check**. Only users who can write organization settings see the switches.
- **New this week**: rules added in the newest corpus version. Each starts in Monitor.
- **Test your agent against ATR**: shown as a disabled button; the feature comes after the beta.

## Settings

Changes on a device apply there at once. Changes here apply to every device as **team locks**, and a lock can only tighten: it offers its current mode and stronger ones, never **Off**.

- **Presets**: **Apply Relaxed / Recommended / Lockdown as locks**. A confirmation lists each lock it will set. Only checks the preset runs more strictly than the current lock change; nothing is loosened or removed.
- **Safety check**: checks grouped by lane (**Actions**, **Secrets**, **Network**, **Packages**, **AI requests**, **Tools and skills**, **Session**). Each row shows what devices run and the team lock (**None**, **Monitor**, **Enforce**). A check no device evaluates cannot be locked, though a lock left on it can be removed.
- **Goal check**: goal alignment is set per agent, so this section links to the agents list.
- **View as**: switch between **Developer** (read-only) and **Team member** to preview what each sees. Editing needs permission to write organization settings.

## Block lists

Block lists are the known-attack (ATR) rules that devices **may** block on. OpenBox drafts a candidate from observed findings, and devices use a list only after an organization admin signs it off.

:::warning Signing off does not block by itself
What a device does with a signed list depends on its **Organization block list** check. That check is **Warn** in the Relaxed and Recommended presets, so a match only warns. It blocks only in **Lockdown** or where the check is set to **Block**. Set a team lock on the check if the list must block everywhere. Devices in Personal mode do not use the list.
:::

| Status | Meaning |
|--------|---------|
| **Awaiting sign-off** | A draft; devices keep the signed list |
| **Signed** | Used by every organization device once it syncs. Warns or blocks according to the device's **Organization block list** check |
| **Superseded** | Replaced by a newer signed list |
| **Withdrawn** | Withdrawn by the promotion job; cannot be signed off. Hidden unless you tick **Show withdrawn drafts** |

Select **Review** on a version to see its corpus version, who signed it and when, the rules **added** and **dropped** compared with the signed list, the full rule list with pinned pattern hashes, and the promotion parameters and evidence. An admin can **Sign off** a draft; the previous signed version is then superseded. A list over 20 rules cannot be signed off, because a device enforces at most 20.

## Related

- **[Today](/dashboard/today)**: The last 24 hours of blocks
- **[Protection and Settings (Catalyst)](/catalyst/protection-and-settings)**: The same checks from the desktop app
- **[Safety Checks](/catalyst/safety-checks)**: Built-in checks and strictness presets
