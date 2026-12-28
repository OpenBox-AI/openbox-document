---
title: Install and Set Up
description: "Install OpenBox Catalyst, choose your coding agents and a model, turn on background checks and confirm that a chat is recorded."
llms_description: "Catalyst install, first-run setup and verification"
sidebar_position: 2
tags:
  - catalyst
  - getting-started
---

# Install and Set Up

:::tip 🆕 New page in this review
Everything on this page is new.
:::

## Before you start

Know what a fresh Personal install does:

- **It warns.** The Recommended safety preset warns about risky actions and blocks nothing by itself. Rules you set to **Block** or **Ask Me** and files you protect can stop an action. See [Safety Checks](./safety-checks.md).
- **It saves chat content on your device.** Prompts, replies, commands and file text are saved unless you turn off **Settings → Privacy → Save chat content**.
- **Local records aren't encrypted.** Saved history and command line sign-ins can be read by programs that run as you. Catalyst hides recognized secrets, but it can miss some.
- **It uses your agent's model.** Catalyst sends your prompts, with recognized secrets hidden, to the model you choose. See [Data and Privacy](./data-and-privacy.md).

You need Git 2.34 or later.

## Install

Download the app for your system and processor from [Catalyst releases](https://github.com/OpenBox-AI/catalyst/releases).

| System | File |
|---|---|
| Mac with Apple silicon | `OpenBox-arm64.zip` |
| Mac with Intel | `OpenBox-amd64.zip` |
| Windows on ARM | The installer that ends in `windows-arm64-setup.exe` |
| Windows on x64 | The installer that ends in `windows-x64-setup.exe` |

Files that start with `openbox_` contain only the [CLI](./cli.md).

On Windows, the installer is for all users and needs administrator approval. Windows may show **Unknown publisher**. [Check the publisher](https://github.com/OpenBox-AI/catalyst/blob/main/docs/getting-started.md#windows-install-for-all-users) before you approve it.

## First-run setup

### 1. Choose your agents

1. Tick each coding tool you want to use. If one is missing, wait for its download.
2. Choose **Sign in…** and finish in your browser. Look for **Signed in · Ready**.
3. Under **AI check**, choose a model. Open **What is sent?** to see what it receives.
4. Choose **Turn on Catalyst**. Catalyst checks the model now. If the check fails, setup says so before it changes anything.

### 2. Allow background checks

Open **What changes on this Mac?** (or **PC**) to see what setup installs. Choose **Continue** and approve the administrator prompt. **Decline** cancels this step.

Checks keep running when you close the window. The first setup can also download a model that runs on your device.

To connect an organization, open **Settings** after setup. You need the Developer role there.

## Check that it works

1. Open **Agents** and look for **Checks on** beside your tool. Choose **Set up** to add another one.
2. Start a fresh chat in Claude Code, Codex or Muse Code, and ask it to read a file.
3. Find the chat under **Overview → Recent chats** and choose **Open**.

If the chat is missing, choose **Show all** or open **Agents → Open diagnostics**.

## See the tour again

Choose **Help → Tour this page** for a short tour of the page you're on.
