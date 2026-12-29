---
title: Verify
description: "Verify AI agent identity with cryptographic proof: Authenticate every agent before execution using tamper-proof attestation records."
llms_description: Post-hoc verification of agent decisions
sidebar_position: 4
tags:
  - goal-alignment
  - cryptography
  - compliance
  - session
  - audit
---

# Verify (Phase 4)

The Verify phase validates that agents act in alignment with their stated goals. Detect drift, review reasoning traces, and ensure intent consistency.

Access via **Agent Detail → Verify** tab.

The tab shows one session at a time: a session selector, a summary card (goal alignment and integrity), and the execution evidence.

## Session View

### Goal Alignment

The left side of the summary card shows how many of the session's goal checks were aligned. Each check covers one segment of work between user prompts.

| Status | Meaning |
|--------|---------|
| **GOAL ALIGNED** | All checks aligned; the percentage is the share of aligned checks |
| **GOAL DRIFT DETECTED** | At least one check drifted |
| **NOT YET CHECKED** | No checks have run for this session; no score is shown |

When drift is detected, click **Explain Drift** to open the **Reasoning Trace**: each check with its result and reasoning, with shortcuts to **Session Replay** and **Create Rule** (opens the behavioral rules in Authorize).

For drift across all sessions, see the trend and recent drift events on [Monitor](/trust-lifecycle/monitor).

### Conversation Segments

A long conversation can be split into segments, for example after inactivity or at a size limit. The closed segment reads **Sealed**, and the next activity continues in a new segment. Use **Prev** / **Next** to move between segments, or **View conversation** to see them together. To stop a sealed conversation, use **Terminate conversation**; it applies when the agent next becomes active.

### Execution Evidence

Cryptographic attestation for tamper-proof audit trails.

#### Integrity Verified

The right side of the summary card reports the integrity of the selected session, with its event count, Merkle root, hash chain, and signature status. It reads **VERIFICATION PENDING** until the session is sealed, then **INTEGRITY VERIFIED**. **INTEGRITY CHECK FAILED** means a sealed record in this conversation did not verify. Active sessions also offer **Terminate** here.

#### Session Integrity

Each session generates:

- **Session hash** - Merkle root of all events
- **Signature** - Cryptographically signed by OpenBox, via a managed KMS (ECDSA P-256) or your organization's own TEE/HSM signing endpoint
- **Timestamp** - Timestamped via RFC 3161

#### Proof Certificate

The proof recorded for a session includes:

```
Session: ses_a1b2c3d4e5f6
Agent: did:aip:7c3a9b5f-8d2e-5674-9abc-def012345678
Hash: sha256:8a7b...
Session Signature: ecdsa:MIGk...
Timestamp: 2024-01-15T09:14:32Z
TSA: timestamp.openbox.ai
```

:::note
The session signature is OpenBox's attestation over the session, not the agent's per-request identity signature.
:::

Use for compliance audits and legal evidence. For designated operations, the [Proof Engine](/trust-lifecycle/proof-engine) links a second, independently signed record of the actual Executor request/response alongside the governance decision, before this certificate is sealed.

#### Workflow Metadata

Cards above the event log show, with copy buttons:

- **Workflow ID** - Identifier of the Temporal workflow that orchestrated the session
- **Run ID** - Unique execution instance ID (UUID) for this run
- **Task Queue** - Temporal worker queue that processed the session

#### Event Log Timeline

Timeline view provides a table of execution events with timestamp, event type, activity, verdict, Merkle proof status, and duration. Filter by **All Events**, **ActivityCompleted**, **SignalReceived**, or **Workflow Events**.

In the **Details** column, click the **eye icon** to open the event detail modal.

The modal has up to four tabs, depending on the event:

- **Cryptographic Proof** (opens first) - Event index, span count, tree depth, a Merkle tree diagram, and the verification path
- **Input** - Full event input payload
- **Output** - Full event output payload
- **Overview** - Core event metadata

Use Timeline view when you need event-by-event inspection.

#### Workflow Execution Tree

Tree view provides a hierarchical breakdown of workflow and activity execution, including nested calls and parent-child relationships.

Use Tree View when you need execution-path reasoning:

- Follow the order of signals, activity starts, and activity completions
- Expand nodes to inspect how each step led to the next action
- Correlate timing and spans to understand why an execution path was taken

A tool call sent through OpenBox is marked **Secure tool call** when the exchange is signed, or **Relayed** when it was recorded but not signed.

#### Watch Replay

Opens [Session Replay](/trust-lifecycle/session-replay) so you can walk through session execution step by step. It is enabled once the session has ended and its proof is ready.

For sessions with model calls routed through a gateway, a routing panel below the event log shows which provider served each call; see [Routing Integrity](/developer-guide/openrouter/routing-integrity).

### Forensics On A Misbehaving Session

When a session halted or shows repeated drift, the [Cognitive Debugger](/trust-lifecycle/cognitive-debugger) reconstructs the cause from this same sealed evidence and proposes a targeted intervention, rather than requiring a manual walk through the event log.

## Integration with Other Phases

- **Authorize**: Drift patterns can trigger behavioral rules
- **Adapt**: Violation patterns and recent violations surface in Insights
- **Monitor**: Alignment trend and recent drift events appear on the Overview tab

:::note 🆕 Goal alignment is observational today
Alignment scoring here is post-hoc: it scores actions against the stated goal after they happen. Whether continuous alignment scoring becomes a real-time Authorize trigger (capable of a live BLOCK/HALT on drift, rather than a score reviewed afterward) is being decided. If that lands, it will be documented as a behavioral-rule trigger type on the [Authorize](/trust-lifecycle/authorize/behaviors) page, with this page linking to it rather than duplicating the mechanism.
:::

## Next Phase

Based on alignment results and detected patterns:

→ **[Adapt](/trust-lifecycle/adapt)** - Review violation patterns, handle agent-specific approvals, and watch trust evolve over time
