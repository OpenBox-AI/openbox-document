---
title: Decisions
description: "Answer the questions your coding agents are waiting on in OpenBox Catalyst: allow once, keep blocked, goal drift, the native macOS approval and organization approvals."
llms_description: "Catalyst decisions, one-time approvals and outcomes"
sidebar_position: 5
tags:
  - catalyst
  - hitl
---

# Decisions

:::tip 🆕 New page in this review
Everything on this page is new.
:::

When an agent needs you, its request lands in **Decisions** (and in a notification, if you left notifications on).

- **Show:** **Waiting** or **Resolved**. Filter by agent. Requests are grouped by project and session.
- Each decision shows what the agent tried, why it was stopped, and a reference code. The same code appears in the agent's chat, so you can match the two. Use **Copy** to copy it.

## Answering

- **Allow Once** lets that exact call through once. The agent retries it.
- **Keep Blocked**.
- For goal drift: **Allow Once** or **Open Session** (to clarify or edit the goal).

Allowing is a **signed, single-use grant** for that exact call, and needs a confirmation outside the agent's reach. An agent can't approve itself.

**On macOS**, an exact edit can trigger a native dialog: **"Allow this edit once?"** with **Keep Blocked** (Esc) or **Allow Once**. The dialog stays up for up to 20 seconds and the grant lasts 45 seconds.

You can also answer a rule block from the session page: **Goal & Rules → Answer a Block**. Choose *Allow as an exception* or *This block is wrong*, give a reason, and choose **Send Answer**.

Questions the agent asks in its own chat are answered in the coding tool, not in Catalyst.

## Outcomes

**Resolved** shows the outcome:

- *Allowed once*
- *Exception recorded*
- *Task scope updated*
- *Marked wrong*
- *Kept blocked*
- *Closed: goal changed / goal complete / alignment set to Warn / session ended*

## Organization approvals

In Organization mode, approvals go to your organization's platform. The agent waits 20 seconds by default (configurable). If nobody answers in that time, the call is denied.
