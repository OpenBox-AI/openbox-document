---
title: Sessions
description: "Review each coding-agent session in OpenBox Catalyst: the goal and rules taken from your prompts, goal drift, protected files, the timeline and Work Receipts."
llms_description: "Catalyst sessions, goals, drift, timeline, receipts"
sidebar_position: 4
tags:
  - catalyst
  - session
  - goal-alignment
---

# Sessions

:::tip 🆕 New page in this review
Everything on this page is new.
:::

## The session list

- **Show:** All · Waiting on You · On Track · Released
- Filter by agent, or **Search Sessions**.
- Badges: **Waiting on You** (a question is open), **Off Goal** (the agent drifted), **Released**, **Done**. A session running on its goal has no badge.

Open a session to see three tabs: **Goal & Rules**, **Timeline** and **Work Receipts**.

## Goal and rules

Catalyst reads each prompt (with secrets removed) and asks the model to work out the session's **goal**:

- the outcome you asked for;
- **enforced paths**, meaning the part of the codebase the work belongs in;
- **requirements**;
- what's **not in scope**.

Only restrictions you state ("don't…", "never…", "only…") become **rules**. Details you asked for become requirements, not rules.

- The goal is labelled **From your prompt** or **Set by you**. Earlier goals are under **Previous Goals**.
- Rules are labelled **Checked** or **Reminder Only**. Rules from your organization, a group or the repository are locked.
- **Session Actions:** **Edit Goal…**, **Add Rule…**, **Protect Files…**, **Release…**. Releasing stops the goal and rules being checked until your next prompt states a new task.
- **Protected Files:** up to 32 paths inside the project, one per line. The agent can't change them until the session ends. Use **Remove** to unprotect one.

### Goal drift

On each change Catalyst looks for these signs:

- edits outside the goal's area;
- too many files at once (the default limit is 8);
- dependency-manifest changes;
- removed tests.

A model also judges whether the change fits the goal. The **first** time a sign appears, the agent is reminded and carries on. If the **same** sign appears again, Catalyst asks you in [Decisions](./decisions.md).

To make drift block instead of warn, set **Settings → *your tool* → When the agent goes off its goal → Block**. The default is **Warn**.

## Timeline

Every prompt, tool call, model call, goal check and file change in the session, grouped by turn.

**Show:** All · Needs a Look · Blocked · Failed · Changed Files. Or **Search This Session**.

**Filters:**

| Filter | Values |
|---|---|
| Kind | Prompt, Tool, Model call, Goal, Review, Session event, Observation |
| OpenBox decision | Allowed, Warned, Blocked, Held for approval, Halted, Unknown |
| Result | Succeeded, Failed, Cancelled, Not reported, Not observed, Prevented |
| Evidence | Complete, Partial, Unknown |
| Source | Hook, Model, Inference, OpenBox |

**Who decided** is shown as a letter:

| Letter | Who decided |
|---|---|
| **S** | safety check |
| **R** | session rules and goal |
| **O** | organization policy |
| **P** | an approval |
| **A** | the agent itself |
| **C** | the command failed |

Expand a flagged row to see:

- *Decided by*, *Reason*, *What it tried*, *What happened*.
- **Undo it:** **Restore Files…** reverses a destructive local git command, or run `openbox restore <id>` in a terminal.
- **This is wrong** reports a bad call. See [When a check gets it wrong](./safety-checks.md#when-a-check-gets-it-wrong).
- **Change Strictness** or **View Goal & Rules**.
- **Open Full Detail** shows the checks, message and input/output. **Load Full Content** loads the full text where it was recorded.

**Raw Trace** shows the underlying records, with how complete the evidence is. **Back to Log** returns to the timeline.

## Work Receipts

Per session: estimated cost, tokens, the tasks the session worked on, and a **What is recorded** card. That card shows which kinds of data were captured for this session. See [Data and Privacy](./data-and-privacy.md).
