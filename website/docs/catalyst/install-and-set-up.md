---
title: Install and Set Up
description: "Install OpenBox Catalyst, choose Personal or Organization mode, download and connect your coding agents, verify a model and protect your agents."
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

## Install

Install the Catalyst package for your operating system. On Windows the installer is a per-machine (all-users) install. Setup also installs the `openbox` CLI at `~/.local/bin/openbox` on macOS.

## First-run setup

Setup has **3 steps in Personal mode** and **4 in Organization mode**. The footer shows "Step N of M".

:::info Private beta
On private-beta builds you first see **Welcome to the OpenBox private beta → Let's Get Set Up**, once.
:::

### Step 1: Welcome

It previews the three milestones: *Pick your agents*, *Two quick settings*, *You're protected*. Choose **Start**.

### Step 2: Which agents should OpenBox protect?

1. At the top, choose **Just Me** (rules and records stay on this machine) or **My Organization**.
2. Tick each coding tool you use.
3. Catalyst downloads **its own verified copy** of each tool you tick. A copy already on your PATH isn't used. Each download is pinned to a known source, size and checksum (and, on macOS, the publisher's signing team). Use **Download**, **Update**, **Repair** or **Retry** as offered, and **Cancel** to stop.
4. Choose **Connect…** to sign in to the tool with its own sign-in. Claude Code may ask you to paste a code: choose **Submit Code**.
5. Choose **Continue**.

### Step 3 (Organization only): Connect your organization

Enter your organization. For a self-hosted platform, tick **Self-hosted** and enter the **Control plane URL** and **Data plane URL** (both must be `https://`).

### Last step: Two quick settings

- **Model.** Pick the default model, then **Verify Model**. Catalyst sends a short test prompt through the tool. **Protect My Agents** stays disabled until the model is verified.
- **Notify me when an agent needs me.** On by default.
- **Share app analytics.** Off by default.

Choose **Protect My Agents**. Approve the administrator prompt. In Organization mode, finish sign-in in the browser (**Open Browser**).

If anything fails, setup **rolls back everything it changed in that attempt**. Choose **Retry Recovery** to try again. The page title tells you where you are: *Protecting your agents → Your agents are protected*, or *Setup needs recovery*. **Uninstall OpenBox…** is in the footer throughout.

## Check that it works

Open **Protection → Agents**, choose **Verify Protection** on an agent, then either:

- **Start Bundled Session**: Catalyst opens a test session with its own copy of the tool, or
- **Use Existing App**: you open the tool yourself.

When Catalyst sees a fresh hook event it shows **Protection verified**. Choose **View Sessions**. If it times out, choose **Try Again** (Muse also offers **Reopen Test Session**), and check **Protection → Diagnostics**.

Then carry on coding in Claude Code, Codex or Muse Code as usual.

## Replay the walkthrough

Use **Help → Show Onboarding** (or **?** in the sidebar) to replay the welcome screens and the full guided tour. It doesn't change your setup. **Tour This Page** gives a short tour of the page you're on.
