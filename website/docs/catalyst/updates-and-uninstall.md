---
title: Updates, Feedback and Uninstall
description: "Update OpenBox Catalyst, send feedback from the app, and uninstall it on macOS or Windows, with or without keeping your local data."
llms_description: "Catalyst updates, feedback and uninstall"
sidebar_position: 11
tags:
  - catalyst
  - configuration
---

# Updates, Feedback and Uninstall

:::tip 🆕 New page in this review
Everything on this page is new.
:::

## Updates

Catalyst checks at launch and once a day. When an update is available, choose **Install Update**, **Remind Me Later** or **Skip This Version**, then **Install and Relaunch**. Updates are signature-checked. Catalyst doesn't check for updates until setup is finished.

## Feedback

Use **Help → Send Feedback…** to send a message and up to 5 screenshots.

## Uninstall

- On macOS, use **Settings → General → Uninstall…** and confirm with Touch ID or your password.
- On Windows, use the app menu's **Uninstall OpenBox…** or the Windows uninstaller.

Uninstalling removes the hooks from all three tools, the model-call recorders, the relay and its certificate, all of `~/.openbox`, and the app's preferences.

:::warning
The desktop uninstall deletes your local history. [Export a backup](./data-and-privacy.md#backup-and-restore) first if you want to keep it, or run `openbox uninstall --keep-data` from your own terminal instead.
:::
