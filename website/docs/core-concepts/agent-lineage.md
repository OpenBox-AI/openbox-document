---
title: Agent Lineage
description: "Trace an AI agent from repository changes to registered runtime, governance configuration, sessions, and audit evidence."
llms_description: Code-to-runtime lineage for governed AI agents
tags:
  - agent-management
  - observability
  - governance
---

# Agent Lineage

:::info Rollout
The lineage mechanism described on this page (commit-trailer attribution, path-based commit matching, and governance snapshots) is generally available. The **[Projects](/dashboard/projects)** UI that surfaces this data rolls out per organization; contact OpenBox if you don't see **Projects** in your dashboard sidebar yet.
:::

Agent Lineage connects the code that defines an agent to the OpenBox runtime that governs it. It lets teams answer which repository changes affected an agent, which registered runtime was running that code path, and which governance configuration was active when sessions occurred.

Lineage is a platform concept. It does not replace SDK telemetry, policy enforcement, GitHub, or your deployment system. It adds a provenance layer that correlates those systems into one governed view.

## What Lineage Answers

Use lineage when you need to answer:

- Which dev session or coding-agent commit introduced this change?
- Which repository and paths define this agent?
- Which commits touched the files owned by this agent?
- Which OpenBox runtime and DID are linked to that code path?
- Which branch is the runtime associated with?
- Which policies, guardrails, and behavioral rules were active at a point in time?
- Which sessions ran after a code or governance change?
- Which deploy shipped that commit to the runtime that's now serving traffic?

## Concept Model

| Concept | Description |
|---------|-------------|
| **Project** | A repository-level grouping in OpenBox. One project maps to one connected repository. |
| **Repository Agent** | The logical agent inside a project. In a monorepo, each repository agent is defined by included and ignored paths. |
| **Agent Paths** | Path rules that tell OpenBox which files belong to a repository agent. Commits touching included paths are attributed to that agent unless ignored paths exclude them. |
| **Runtime** | A registered OpenBox agent instance with its own API key and [Agent DID](/core-concepts/agent-identity). A runtime can be linked to a repository agent and branch. |
| **Lifecycle Event** | A code, branch, runtime-link, or governance event that changes the lineage context for an agent. |
| **Governance Snapshot** | A point-in-time record of policy, guardrail, and behavioral-rule version hashes for a runtime. |
| **Session Evidence** | Normal OpenBox session data shown in lineage to connect runtime activity back to code and governance context. |

## How OpenBox Connects the Data

Lineage is built from three data sources:

| Source | What OpenBox Uses |
|--------|-------------------|
| **Repository metadata** | Repository owner, repository name, branches, commits, authors, timestamps, and changed files from the connected Git provider. |
| **Agent registration data** | Runtime identity, DID, API key status, linked project, linked repository agent, and selected branch. |
| **Governance data** | Policy versions, guardrail versions, behavioral-rule versions, sessions, verdicts, approvals, and runtime telemetry already captured by OpenBox. |

OpenBox correlates these sources by repository, path mapping, branch, and runtime identity. The SDK remains responsible for runtime governance and telemetry. Lineage uses the resulting sessions as evidence rather than creating a separate runtime event stream.

## Projects and Repository Agents

A **Project** represents a connected repository. Inside that project, you define one or more **Repository Agents**.

This supports both common repository layouts:

| Repository Layout | Lineage Model |
|-------------------|---------------|
| **One repository, one agent** | Create one project and one repository agent. The repository agent usually includes the agent's source directory. |
| **One repository, multiple agents** | Create one project and multiple repository agents. Each repository agent owns a distinct set of included and ignored paths. |

When a commit arrives, OpenBox checks the changed files against each repository agent's path mapping. Matching commits become lifecycle events for the relevant repository agents.

## Runtime Linking

A runtime is a registered OpenBox agent instance. It becomes part of lineage when it is linked to:

| Link | Why It Matters |
|------|----------------|
| **Project** | Identifies the repository the runtime belongs to. |
| **Repository Agent** | Identifies the logical agent code area inside that repository. |
| **Branch** | Identifies the code stream the runtime is expected to follow. |
| **DID** | Identifies the exact OpenBox runtime instance producing governed sessions. |

If the linked branch is deleted in the repository, OpenBox keeps the runtime linked but raises a warning so operators can choose a valid branch and continue receiving lifecycle updates.

## Shift-Left Governance

When [Claude Code](/getting-started/claude-code) or another governed coding agent is wrapped, lineage extends one hop before a runtime ever starts:

```
Dev Session (Claude Code) → Commit (with trailer) → Deploy → Runtime Agent
```

| Stage | What OpenBox Records |
|-------|-----------------------|
| **Dev Session** | The governed coding-agent session that produced a change: its own session ID and governance events, tracked the same way a runtime agent session is, including the same [Merkle-sealed](/administration/attestation-and-cryptographic-proof) session evidence |
| **Commit Trailer** | OpenBox appends a trailer to commits produced by a governed dev session (for example `OpenBox-Session: ses_...`), linking the commit back to the session that authored it |
| **Deploy** | A CI action records the deploy event with references to the commit and the dev session that produced it; OpenBox correlates this with the commit's trailer to resolve deploy lineage. Deploy claims can optionally require ownership verification before they're accepted. |
| **Runtime Agent** | The registered runtime now executing that code, linked via [Runtime Linking](#runtime-linking) as usual |

This is an additional source of Lifecycle Events, not a replacement for path-based commit attribution: a commit carrying an OpenBox session trailer is attributed to the dev session that produced it, in addition to whatever repository agent its changed paths match.

## Lineage View

The **Lineage** view starts from deploys and works backward to the coding sessions that produced them. It is reached from the deploy feed, from a commit link, or from a session's **Verify** tab.

| Entry point | What you see |
|-------------|--------------|
| **Deploy feed** | Recent deploys, each with environment and short commit SHA, repository, verdict, attribution status (`attributed` or `unattributed`), how many sessions are verified out of the total (for example `1/2 verified`), and when it was deployed. Select a row to open its chain. |
| **Commit chain** | The full chain for one commit. |
| **Session lineage** | The commits one session authored and the deploys that carried them. If none, the view says the session has not been linked to a deployed commit yet. |

A commit chain shows five hops in order: **Developer → Dev sessions → Commit → Deploy / DID → Production session**. All five always render. A hop that OpenBox cannot evidence is shown as a gap, never hidden; at present the **Production session** hop reads "Not joined yet" because no production runtime link is recorded.

Each hop carries an evidence status:

| Status | Meaning |
|--------|---------|
| **Verified** | Backed by evidence OpenBox can check, for example a signed commit attestation |
| **Inferred** | A claim OpenBox holds but cannot verify, for example one taken from the commit trailer only |
| **Gap** | No evidence recorded for this hop |

Below the chain the view lists:

- **Evidence per hop**: the status and a one-line detail for each hop.
- **This chain answers**: three audit questions (how the commit was produced, what tools were involved, who is accountable), answered from session, span, and attestation evidence. Prompt and file content are never shown, only counts, types, and hashes. The accountable party is the owner of the authoring agent; verified developer identity is not modeled yet.
- **Authoring sessions**: each session with a **Verified** or **Inferred claim** badge, its Merkle root when attested, governance event count, tool-call count, verdict counts, commit attestation (tree SHA and whether it is signed), and a link to [Session Replay](/trust-lifecycle/session-replay).
- **Deploys**: the environments the commit was deployed to.

The main [Dashboard](/dashboard) can also show lineage posture cards: deploys in the last 30 days, the share of deploys that trace to a signed commit, the share of sessions that reach a deployed commit, and the deploy gate pass rate. A card with no data shows "—", not 0%.

## Governance Snapshots

Governance snapshots record which control versions were active for a runtime at a point in time.

Snapshots are created when the runtime lineage context changes, such as:

| Trigger | Snapshot Meaning |
|---------|------------------|
| **Runtime Linked** | Initial policy, guardrail, and behavioral-rule state when the runtime is attached to lineage. |
| **Commit** | Governance state associated with a repository change touching the runtime's repository agent paths. |
| **Policies** | Policy version changed for the runtime's agent. |
| **Guardrails** | Guardrail version changed for the runtime's agent. |
| **Behavior** | Behavioral-rule version changed for the runtime's agent. |

Each snapshot stores the current policy hash, guardrail hash, behavioral-rule hash, timestamp, and trigger. These hashes let auditors and operators connect a session or code change back to the exact governance controls that were active.

## What Lineage Is Not

| Lineage Is | Lineage Is Not |
|------------|----------------|
| A provenance layer for code, runtime, sessions, and governance state | A replacement for GitHub, GitLab, Bitbucket, or your deployment system |
| A way to attribute commits to logical agents in a monorepo | A build system or artifact registry |
| A way to see which runtime DID was linked to which branch | A replacement for [Agent Identity](/core-concepts/agent-identity) |
| A way to inspect governance snapshots over time | A replacement for policy, guardrail, or behavioral-rule enforcement |
| A way to connect governed sessions back to code context | A replacement for [Session Replay](/trust-lifecycle/session-replay) |

## Related Pages

- **[Projects](/dashboard/projects)** - Connect repositories and inspect project-level lineage
- **[Agents](/dashboard/agents)** - Register and manage governed agent runtimes
- **[Agent Settings](/dashboard/agents/agent-settings)** - Update API access, identity, and lineage settings
- **[Agent Identity](/core-concepts/agent-identity)** - Understand runtime DID and signing
- **[Session Replay](/trust-lifecycle/session-replay)** - Inspect individual governed sessions
