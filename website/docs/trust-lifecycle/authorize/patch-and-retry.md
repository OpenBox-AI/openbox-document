---
title: Patch & Retry
description: "How a reviewer can answer an approval with new input, and how the Temporal SDK restarts the workflow with it."
llms_description: A reviewer's patch on an approval restarts a Temporal workflow with new input
sidebar_position: 5
tags:
  - governance
  - policy-authoring
---

# Patch & Retry

A reviewer can answer an approval request with a **patch**: new input for the agent's workflow. OpenBox returns it to the agent as a [BLOCK](/core-concepts/governance-decisions#block) verdict that carries the new input. The **Temporal SDK** then stops the run and restarts the workflow with that input, instead of simply failing.

:::note
Patches come only from a reviewer's **patch** decision on an [approval](/approvals). Guardrails, policies, and behavioral rules never add one by themselves. SDKs other than Temporal do not restart the work: the operation stays blocked.
:::

:::warning Enter input for the whole workflow
The new input replaces the **workflow's** input, not only the input of the blocked step. Steps that already ran can run again, so make them safe to repeat.
:::

## How It Works

```mermaid
flowchart TD
    op["<b>Operation</b>"]
    eval["<b>Reviewer decides<br/>with a patch</b>"]
    block["<b>BLOCK</b><br/>+ patch"]
    apply["Temporal SDK<br/>stops the run"]
    retry["Workflow restarts<br/>with the new input"]
    fail["Operation fails<br/>(no patch, or HALT)"]

    op --> eval --> block --> apply --> retry
    eval -.-> fail
```

1. An operation needs approval. The reviewer chooses **patch** and enters new input, and OpenBox returns `BLOCK` with a `patch` payload.
2. The Temporal SDK stops the current run and restarts the workflow (Continue-As-New) with `new_input` as its input. `null` reuses the original input.
3. The restarted workflow is evaluated again from the start.
4. A workflow restarts at most **3** times by default. Change the limit with `max_patch_restarts`.

A BLOCK verdict without a patch behaves exactly as documented in [Governance Decisions → BLOCK](/core-concepts/governance-decisions#block): the operation fails and the workflow is not restarted.

## HALT Always Wins

A patch only ever rides on `BLOCK`. If a HALT is returned (at any point, including after a restart), the session terminates per [Governance Decisions → HALT](/core-concepts/governance-decisions#halt). Patch & Retry never overrides session termination.

## Patch Shape

A patch has one key:

| Field | Description |
|-------|--------------|
| **new_input** | The workflow's new input: a string, number, array, object, or `null`, up to 64 KiB. `null` reuses the original input |

To send a patch from your own tooling, see [Decide an Approval](/approvals/decide-api).

## Related

- **[Governance Decisions](/core-concepts/governance-decisions)**: Full verdict reference, including BLOCK and HALT
- **[Approvals](/approvals)**: Where a reviewer answers a request
