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

When an agent needs you, its request lands in **Decisions** (and in a notification, if you left notifications on).

- **Show:** **Waiting** or **Resolved**. Filter by agent. Requests are grouped by project and session.
- Each decision shows what the agent tried, why it was stopped, and a reference code. The same code appears in the agent's chat, so you can match the two. Use **Copy** to copy it.

## Answering

- **Allow Once** lets that exact call through once. The agent retries it.
- **Keep Blocked**.
- For goal drift: **Allow Once** or **Open Session** (to clarify or edit the goal).

Allowing is a **single-use grant** for that exact call. Who can give it depends on **Settings → General → Let my agent decide**:

| Setting | Who can allow a held action |
|---|---|
| **Off** (default) | You, in the app or with a numbered reply in the agent's chat, such as `Action 1: Allow once` |
| **On** | The agent that was stopped can allow **one retry by itself**, without asking you. It can still leave the decision to you |

The agent can never release a rule set to **Block**, a protected file, a self-protection hold, or an organization approval. Some hard blocks also need a system confirmation outside the chat before you can release them. If an action breaks a rule from your chat and has a critical effect, such as publishing or deleting data, Catalyst still asks you.

Leave the setting off if a person must decide every held action.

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
