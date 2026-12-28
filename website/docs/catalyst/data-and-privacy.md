---
title: Data and Privacy
description: "Where OpenBox Catalyst stores data, what leaves your machine in Personal and Organization mode, retention, saved evidence, analytics consent, and encrypted backups."
llms_description: "Catalyst local data, retention, analytics and backups"
sidebar_position: 10
tags:
  - catalyst
  - audit
---

# Data and Privacy

:::tip 🆕 New page in this review
Everything on this page is new.
:::

- **Where it lives.** Everything is stored under `~/.openbox` on your machine: the history store, FinOps data and saved evidence.
- **How long it's kept.** Detailed records are kept for **7 days** by default; change this in **Settings → Privacy**. Summary figures are kept for 400 days.
- **What is saved.** Prompts, replies, commands and file text are saved on your machine by default. Turn this off in **Settings → Privacy → Save chat content**. Older records stay.
- **Not encrypted.** Saved records and command line sign-ins can be read by programs that run as you. Catalyst hides recognized secrets and can miss some.
- **Personal mode.** Your history is not sent to OpenBox. Catalyst still connects to the model you choose (goal checks, rule checks and task naming), and to download updates, models and the public price list. If you agree to app analytics, those go to OpenBox.
- **Organization mode.** The **Sent to OpenBox** switches decide what goes to your organization's platform. Content (prompts and commands, with recognized secrets hidden), activity and token usage are all **on** by default.
- **Saved evidence.** On a timeline action, choose **Preserve evidence** to keep the evidence for that action past the retention window. Saved evidence has a 1 GB budget and is kept until you delete it. Only you can save or delete evidence; an agent can't.
- **App analytics** are **opt-in** and off until you say yes. If you agree, the app sends only *app opened*, *onboarding step* and *screen viewed* events.

## Backup and restore

- **Export Backup** saves a passphrase-encrypted archive (a `.zip` containing `backup.age`).
- It includes your history, FinOps data, archived sessions, saved evidence, rules and portable settings.
- It never includes credentials, signing keys or pending queues.
- **Restore Backup** shows what will be replaced before you confirm, and lets you keep your current retention setting.
- If a restore would loosen your rules, you have to confirm that separately.
- After restoring, reconnect your coding tools when prompted.
