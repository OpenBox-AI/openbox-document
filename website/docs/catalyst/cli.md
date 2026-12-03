---
title: The openbox CLI
description: "Use the openbox CLI that ships with OpenBox Catalyst to set up agents without the app and read sessions, decisions, rules, safety and FinOps as JSON."
llms_description: "Catalyst openbox CLI commands and human-only actions"
sidebar_position: 12
tags:
  - catalyst
  - reference
---

# The `openbox` CLI

:::tip 🆕 New page in this review
Everything on this page is new.
:::

Everything Catalyst records is also available from the terminal, and to your agents, as structured JSON. Checks don't depend on the app being open. On Linux, the CLI is the only way to use Catalyst.

| Task | Command |
|---|---|
| Version and health | `openbox version --json`, `openbox status --json`, `openbox doctor` |
| Set up without the app | Personal: `openbox init --provider <claude-code\|codex\|muse> --standalone`. Organization: `openbox auth`, then `openbox init --provider <tool>`. |
| Sessions and timeline | `openbox session show --session-ref <ref> --json`, `openbox timeline --session-ref <ref> --json` |
| Decisions and activity | `openbox attention --state waiting --json`, `openbox activity --since 7d --json`, `openbox today --json`, `openbox review --since 7d --json` |
| Rules and safety | `openbox rules show --json`, `openbox safety show --json`, `openbox scan --json`, `openbox checks report` |
| FinOps | `openbox finops status --json`, `openbox finops summary`, `openbox finops receipt` |
| Undo a destructive git command | `openbox restore <id>` (`--list` and `--dry-run` to preview) |
| Settings | `openbox config schema\|get\|set` |
| Evidence and analytics | `openbox evidence list\|show\|preserve\|delete`, `openbox analytics enable\|disable` |
| Uninstall | `openbox uninstall [--keep-data]` |

## Commands only a person can run

Inside a governed agent session, Catalyst refuses commands that would weaken its own oversight:

- `init`, `setup`
- `analytics`, `relay enable` / `relay disable`
- `config set`
- `evidence preserve` / `evidence delete`
- `restore` (except `--list` and `--dry-run`)
- rule compilation, safety changes, and session goal or rule changes

`auth` also needs a real terminal. Run these yourself.
