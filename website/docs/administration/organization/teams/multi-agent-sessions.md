---
title: Multi-Agent Sessions
description: "Visualize agent activity, handoffs, and governance verdicts for a group's multi-agent runs in one timeline."
llms_description: Per-group multi-agent run visualization
sidebar_position: 6
tags:
  - observability
  - session
  - agent-management
---

# Multi-Agent Sessions

Multi-Agent Sessions reconstruct a single multi-agent run as one interactive timeline — every participating agent, every handoff between them, every governance verdict, and every message exchanged.

It answers questions like:

- Which agent ran when, and for how long?
- Where did one agent hand off to another?
- What did each agent actually say or call?
- Did any activity fail?

## Where to find it

The timeline belongs to a [group](./index.md) (formerly a team), on a page titled **Agent Team Timeline**.

1. Click **Identity & Access** in the sidebar, then **Directory → Groups**
2. Open a group
3. Click **View timeline** in the group header

The button appears only when all of these are true:

- Multi-Agent Sessions is enabled for your organization
- You hold the `read:team` permission (built-in Admin and Developer roles)
- The group is OpenBox-managed or migrated, not provider-managed
- The group has at least two agent members
- At least one run involved two or more of those agents

**Back to group** returns you to the group's **Overview** tab.

## Picking a run

The **Workflow run** dropdown at the top lists the group's 50 most recent multi-agent runs, newest first:

```
Dec 30, 2026, 12:24 AM · 3 agents · Completed
```

Each entry shows the end time (or start time if still running), the number of agents that participated, and the final status (Running, Completed, or Failed).

Selecting a run loads its full timeline. The view is a snapshot — nothing updates in the background while you're watching. Reload the page to see new activity for an in-progress run.

![Run selector dropdown closed, showing the most recent run](/img/multi-agent-sessions/run-selector.webp)

## Header

Above the timeline:

| Element | Meaning |
|---|---|
| **Run name** | The group name |
| **Workflow ID** | Unique identifier for this run, shown below the name |
| **Duration** | Wall-clock time from the run's first session start to its last session completion |
| **Agents** | Number of agents that participated in the run |
| **Status badge** | Running, Completed, or Failed |

## Player bar

Drives playback across the timeline.

- **Play / pause** — animates the timeline cursor forward
- **Speed selector** — `0.5x`, `1x`, `2x`, `5x`, `10x`, `20x`
- **Scrubber** — click or drag to seek to any moment in the run
- **Keyboard** — Space plays or pauses, the left and right arrows step, and Home returns to the start

Both views follow the cursor: active agents and handoffs highlight in the graph, and the selected agent's current bar is outlined in the event stream.

![Run header with group name, ID, duration, agent count, completed status badge, and the player bar below](/img/multi-agent-sessions/header-player.webp)

## Agent graph

A directed graph of the agents in the run.

- **Nodes** — one per agent, labelled with the agent name (truncated with an ellipsis if long). The node border encodes the agent's current state:
  - **Idle** — plain border
  - **Running** — dashed blue border (the agent is active at the cursor position)
  - **Failed** — red border (any activity for this agent failed)
  - **Output** — green border and green fill (shown in the legend but not currently used)
  - **Selected** — blue background fill
- **Edges** — handoffs from one agent to another. Animated balls travel along the edge in playback to show the direction and timing of each handoff. An **Active edge** highlights blue when the handoff is current.

The graph has its own zoom controls — `+`, `−`, and `Fit` buttons in the top right, with the current zoom percentage displayed between them.

Clicking a node selects that agent and populates the detail pane on the right.

![Agent graph with three agents, an active handoff edge in blue from Treasury Agent to Vendor Check Agent, and the legend](/img/multi-agent-sessions/agent-graph.webp)

## Event stream

A canvas-based timeline below the graph, with one row per agent. Each row shows bars for that agent's activities, colour-coded by type:

| Type | Colour | Bar represents |
|---|---|---|
| **LLM** | Green | LLM completion call |
| **Tool** | Amber | Tool invocation (including MCP, HTTP, DB, file calls) |
| **Handoff** | Blue | Transfer of control to another agent |
| **Thinking** | Violet | Internal reasoning step |
| **Signal** | Cyan | Message the agent received or sent |
| **Other** | Grey | Activity type the view doesn't recognise |

Any failed activity renders as a **red bar** regardless of its underlying type. A failed call inside an activity keeps its own colour.

Interactions:

- **Zoom** — hold Ctrl (or Cmd on macOS) and scroll the mouse wheel, or use the `–` / `+` / `Fit` controls in the top right of the stream
- **Pan** — horizontal trackpad scroll (only meaningful when zoomed in)
- **Seek** — drag along the timeline track, or click a bar to jump the cursor to that activity and pin the detail pane to it

![Event stream with three agent rows showing LLM (green), tool (amber), handoff (blue), and signal (cyan) bars](/img/multi-agent-sessions/event-stream.webp)

## Detail pane

The right-hand pane has three tabs.

The pane is anchored on whichever agent or activity is currently selected, with that selection's label shown at the top (for example, `LLM CALL` followed by the model name, or the request URL when the call doesn't report a model).

### Messages

Inbound and outbound messages for the selected agent or activity. Each entry shows a **From:** or **To:** header naming the other party, followed by the message body. Markdown formatting in the body is rendered.

<img src="/img/multi-agent-sessions/detail-messages.webp" alt="Detail pane Messages tab showing a message from Vendor Check Agent to Treasury Agent, rendered as markdown" style={{maxWidth: 400, height: 'auto'}} />

### Metrics

Stats for the selected activity:

- **Status**
- **Duration**
- **Tokens in / Tokens out** with a relative-distribution bar at the bottom
- **Model** — the model set on the agent, blank when none is set
- **Cost** in USD
- **Governance** — the selected agent's most severe verdict in the run: `ALLOW`, `WARN`, or `BLOCK`

The governance value is a label only: the graph and event stream do not highlight a `BLOCK` verdict separately from an `ALLOW`. To investigate blocked operations, open the agent from the [Agents](/dashboard/agents) page.

<img src="/img/multi-agent-sessions/detail-metrics.webp" alt="Detail pane Metrics tab for an LLM call, showing status, duration, tokens, cost, and governance verdict" style={{maxWidth: 400, height: 'auto'}} />

### Raw JSON

The raw payload for the selected activity. The view has three modes — **Tree**, **Pretty**, and **Raw** — plus **Copy raw** and **Copy unwrapped** buttons. Useful for spot-checking what the view is rendering against, or for copying IDs to look up from the [Agents](/dashboard/agents) page.

<img src="/img/multi-agent-sessions/detail-raw-json.webp" alt="Detail pane Raw JSON tab in Tree mode showing the selected activity's payload" style={{maxWidth: 400, height: 'auto'}} />

## Run states

| State | Meaning |
|---|---|
| **Running** | The run is still in progress; new activity may still appear |
| **Completed** | Every session finished, and none failed, was blocked, or was halted |
| **Failed** | A session in the run errored, was blocked, or was halted |

If the run produced more activity than this view can display, an amber alert banner appears below the header: *"This workflow has more activity than can be displayed. Showing the first 5000 events."* Earlier activity still renders; later activity isn't shown.

## Related

- [Groups](./index.md) — manage the group's members
- [Agents](/dashboard/agents) — per-agent sessions and event logs
- [Approvals](/approvals) — reviewing approval requests across all agents (not surfaced in this view)
- [Getting Started](/getting-started) — wiring up an SDK that emits multi-agent runs
