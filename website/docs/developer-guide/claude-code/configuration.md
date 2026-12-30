---
title: Configuration
description: "How do I configure OpenBox Catalyst for Claude Code and Codex: modes, safety checks, organization locks, hook locations, and credentials?"
llms_description: "Catalyst modes, safety checks, hook locations and credential files"
sidebar_position: 2
tags:
  - sdk
  - reference
  - claude-code
  - codex
  - catalyst
---

# Configuration

Catalyst is configured in the app (**Settings**) or with the CLI from your own terminal. There are no hook commands to edit.

```sh
openbox config schema --json
openbox safety show --json
openbox rules show --local --json
```

## Modes

| Mode | Set by | Notes |
|---|---|---|
| **Personal** | `openbox init --provider <tool> --standalone`, or desktop setup | Records stay local. No account |
| **Organization** | `openbox auth`, then `openbox init --provider <tool>`, or connect an organization in the app's **Settings** | Needs the Developer role |

An organization can lock `mode` to `cloud` in managed settings. A locked mode takes precedence over local configuration, environment overrides, and `--standalone`. The `OPENBOX_MODE` environment variable can only tighten: on a registered Organization install, `OPENBOX_MODE=standalone` is ignored. Leaving Organization mode takes `openbox init --standalone`.

## Safety Checks

**Settings → Safety Checks** lists every check that can stop an agent. Each is **Off**, **Warn**, or **Block**. Presets: **Recommended** (warns, blocks nothing), **Relaxed**, **Lockdown**. Personal mode offers Off and Warn only. Cloud deletion, Database destruction, Infrastructure stack destruction, and Kubernetes deletion and secrets are **Off in every preset**, including Lockdown; turn each one on separately.

```sh
openbox safety set threat_in_prompt enforce
```

A threat or credential found in a **tool result** arrives after the tool has run. At Block, Claude Code and Codex answer the hook with `decision: block` and the reason, so the model is told not to use the result.

Changes that lower protection need confirmation in a system prompt: Touch ID or password on macOS, the OpenBox approval service on Windows. Linux has no equivalent prompt.

## Rules

Rules are plain-language expectations scoped to a repository or to you. A blocking rule created with the CLI starts in **probation**. In the app, a new Block rule takes effect **at once** while **Enforce now** is on; turn it off to start in probation. Replay a draft against recorded history before saving:

```sh
openbox rules test --draft "Do not edit generated files" --since 7d
```

To preview a repository's instruction files as rule candidates, run `openbox rules candidates --provider <claude-code|codex> --repo <absolute-working-directory>`. Enrolling a candidate needs `--confirm <candidate-id>` from your own terminal and a native confirmation. The source files are never edited.

## Where the Hooks Go

Hooks and their engine live in administrator-owned locations that the agent cannot edit, and your own hooks keep working beside them. The per-tool paths for macOS, Linux and Windows are in [How it works](/catalyst#how-it-works).

Catalyst enforces only on machines where it is installed. To require it on every machine, your administrators deploy managed settings to those devices through their device-management tooling.

## Files and Credentials

| Location under OpenBox home | Contents |
|---|---|
| `.env` | Your saved organization login refresh token |
| `<tool>/.env` | That tool's agent API key and workload private key |
| `<tool>/workload-token.json` | Short-lived access token cache |
| `dev.json` and `<tool>/dev.json` | Organization, endpoint, and agent settings |

These files are **plaintext**. On macOS and Linux they have owner-only permissions, but any process running as you, including your coding agent, can read them. On a machine that is already set up, hooks ignore agent credentials from environment variables unless an administrator allows them. On a machine without a stored install, such as a CI runner, environment credentials apply to **every** connected tool, so scope a CI identity to one job. Never paste a credential into chat, a command, an issue, or a diagnostic report. If one reaches a prompt or transcript, rotate it at its issuer.

## Privacy

Content capture and usage reporting default to on. In Organization mode, eligible prompts, replies, commands, tool output, and file content go to the platform after local redaction, which can miss a secret. Turn capture off under **Settings → Privacy**. See [Data and Privacy](/catalyst/data-and-privacy).

## Next Steps

1. [Integration walkthrough](/developer-guide/claude-code/integration-walkthrough)
2. [Troubleshooting](/developer-guide/claude-code/troubleshooting)
