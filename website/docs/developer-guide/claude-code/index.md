---
title: Claude Code and Codex (Catalyst)
description: "Developer reference for governing Claude Code and Codex with OpenBox Catalyst: how hooks, local checks, and organization verdicts fit together."
llms_description: "Catalyst reference for Claude Code and Codex governance"
sidebar_position: 1
tags:
  - sdk
  - claude-code
  - codex
  - catalyst
---

# Claude Code and Codex (Catalyst)

OpenBox Catalyst governs Claude Code and Codex through each tool's own hooks. There is no SDK to install and no hook command to write: `openbox init` installs the hooks, registers the tool as an agent (Organization mode), and verifies them.

:::note Use the latest release
Download the release marked **Latest** from the public [releases page](https://github.com/OpenBox-AI/catalyst/releases). Commands and screens can change between releases.
:::

| Guide | Description |
|-------|-------------|
| **[Configuration](/developer-guide/claude-code/configuration)** | Modes, safety checks, organization locks, hook locations, files, and credentials |
| **[Integration Walkthrough](/developer-guide/claude-code/integration-walkthrough)** | End-to-end Organization setup for Claude Code and Codex |
| **[Troubleshooting](/developer-guide/claude-code/troubleshooting)** | Diagnose hooks, sign-in, blocked actions, and recovery |

## How It Fits Together

```mermaid
flowchart LR
    T["Claude Code or Codex"] -->|hook| E["Catalyst engine on your machine"]
    E --> L["Local checks: safety, goal, rules"]
    L -->|Personal| D["Decision"]
    L -->|Organization| P["OpenBox platform verdict"]
    P --> D
    D --> T
    E --> H["Local history"]
    P --> R["Dashboard, approvals, audit"]
```

- The **engine and hooks** live in administrator-owned locations the agent cannot edit, so it cannot switch the checks off.
- **Local checks** run first, on your machine, including a local model that scores rules and goal alignment. Some features, such as goal extraction and rule compilation, use your configured model provider.
- In **Organization mode** each gated prompt or tool call also needs a platform verdict. Only a platform HALT latches later calls in the run, and the next run starts with a fresh check.
- A call whose delivery to the platform fails is denied.

## Philosophy

- **No session changes.** Keep using Claude Code and Codex as you do today.
- **Warn before block.** A fresh install warns on every safety check and blocks nothing. A blocking rule created with the CLI starts in probation; in the app it takes effect at once while **Enforce now** is on.
- **Local first.** Personal mode keeps governance records off the platform entirely.
- **Humans own protection.** Commands that weaken oversight (`init`, `config set`, rule and safety changes) run only from your own terminal.

## Next Steps

- [Set up Catalyst](/getting-started/claude-code/wrap-an-existing-session)
- [Catalyst app guide](/catalyst)
