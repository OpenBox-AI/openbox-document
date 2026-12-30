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

- **Where it lives.** Everything is stored under `~/.openbox` on your machine: the history store, FinOps data and saved evidence.
- **How long it's kept.** Detailed records are kept for **7 days** by default; change this in **Settings → Privacy**. Summary figures are kept for 400 days.
- **Personal mode.** Your history is not sent to OpenBox. Catalyst still connects to the model you choose (reading goals and rules from your messages, preparing rules, and task naming), downloads updates, models and the public price list, and sends app analytics unless you turn them off.
- **Organization mode.** The **Sent to OpenBox** switches decide what goes to your organization's platform. Content (prompts and commands, with secrets removed), activity and token usage are all **on** by default.
- **Saved evidence.** On a timeline action, choose **Preserve evidence** to keep the evidence for that action past the retention window. Saved evidence has a 1 GB budget and is kept until you delete it. Only you can save or delete evidence; an agent can't.
- **App analytics** are **on by default** on a new install, in both modes. To stop them, switch off **Settings → Privacy → Share app analytics** and choose **Save**, or run `openbox analytics disable` in your own terminal. An update keeps your current setting.

## What app analytics send

The desktop app sends counts to OpenBox, which passes them to Google Analytics:

- app opens and the built-in screens you open
- setup steps, and the type of failure if setup fails
- tours offered, started and finished
- which coding tools are protected, and when a checked session starts
- Security Checks run, decisions answered, and rules created, edited, enabled or disabled
- cost receipts opened and feedback sent

Each count has its time, the app version and a random ID for the install, so the data is pseudonymous, not anonymous. Counts never include prompts, code, commands, file or project names, rule text or costs. The command line without the desktop app sends nothing.

## Backup and restore

- **Export Backup** saves a passphrase-encrypted archive (a `.zip` containing `backup.age`).
- It includes your history, FinOps data, archived sessions, saved evidence, rules and portable settings.
- It never includes credentials, signing keys or pending queues.
- **Restore Backup** shows what will be replaced before you confirm, and lets you keep your current retention setting.
- If a restore would loosen your rules, you have to confirm that separately.
- After restoring, reconnect your coding tools when prompted.
