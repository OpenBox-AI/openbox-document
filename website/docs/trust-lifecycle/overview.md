---
title: Sessions
description: "How do I see an agent's active, completed, failed, and halted sessions, and terminate a running one?"
llms_description: Sessions and agent behavior overview
sidebar_position: 1
tags:
  - session
  - agent-management
  - observability
---

# Sessions

The Sessions tab lists all of an agent's workflow sessions grouped by status — Active, Completed, Failed, and Halted.

Access via **Agent Detail → Sessions** tab. The tab labelled **Overview** is the agent's landing page; see [Monitor](/trust-lifecycle/monitor).

Switch between the four statuses with the selector above the list. Each shows its session count, and the tab opens on the first status that has any sessions. Lists show 10 sessions per page and update in real time.

### Filtering

- **Time range** (24H, 7D, 30D, 90D, or Custom; default 7D) applies to Completed, Failed, and Halted sessions. Active sessions are listed and counted regardless of the range.
- **Search** and, under **More**, **From** / **To** and **Duration** narrow the Completed, Failed, and Halted lists.

Click **Details** on any session card to open it in the [Verify](/trust-lifecycle/verify) tab, where you can view the full execution evidence and event log timeline.

### Active Sessions

| Field | Description |
|-------|-------------|
| **Workflow Name** | Name of the workflow (e.g., `agent-workflow`) |
| **Run ID** | Unique execution instance ID |
| **Intent** | Detected intent for the session |
| **Current Step** | Activity currently executing (e.g., `"agent_toolPlanner"`) |
| **Started** | When the session started (e.g., `3 days ago`) |
| **Duration** | Running time (e.g., `90h 20m`) |
| **Events** | Number of events recorded |

### Completed Sessions

- Workflow name
- Start and end timestamps with duration (e.g., `02/12/2026, 06:29 UTC → 06:32 UTC (3m 31s)`)
- Event count, intent, and result (when recorded)

A long conversation can be split into several segments. Such a card shows its segment number, and a segment closed this way reads **Sealed**; see [Conversation Segments](/trust-lifecycle/verify#conversation-segments).

### Failed Sessions

Sessions that ended with an error. Each card shows the workflow name, timestamp, the step that failed, event count, and root cause.

### Halted Sessions

Sessions terminated by a governance decision. Each card shows:

- Workflow name and run ID
- Time since halt and event count
- Halt type (**Policy** or **Behavioral**) and halt reason
- Intent, last activity, and a suggested fix, when available

### Terminating a Session

Each active session card includes a **Terminate** link alongside the Details link. You can also terminate from the [Verify](/trust-lifecycle/verify) tab.

![Active session card showing the Terminate link](/img/overview/terminate-session-button.webp)

Clicking **Terminate** opens a confirmation dialog warning that this is a **destructive, irreversible action**.

![Terminate Session confirmation dialog](/img/overview/terminate-session-dialog.webp)

Before confirming, you must acknowledge a checkbox confirming that terminating the session will:

- **Permanently stop the agent's execution**
- **Halt all in-progress operations immediately**
- **Be logged for audit purposes**

Click **Terminate Session** to proceed, or **Cancel** to return to the Sessions page. Once terminated, the session moves to the [Halted Sessions](#halted-sessions) section.

### Next Steps

1. **[Assess Your Agent's Risk](/trust-lifecycle/assess)** - Configure the risk profile for this agent
2. **[Understand the Trust Lifecycle](/trust-lifecycle)** - Learn how the 5 phases work together





