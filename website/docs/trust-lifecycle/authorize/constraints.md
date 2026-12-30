---
title: Constraints
description: "What are Constraints, and how do I manage the written rules that developer agents must follow in my repositories?"
llms_description: Constraint rules for developer agents, scope, status, review
sidebar_position: 8
tags:
  - governance
  - policy-authoring
---

# Constraints

Constraints are written rules for **developer agents** (coding agents), kept in one organization-wide list. A rule is plain text in the author's words, up to 4,000 characters, for example a convention a coding agent must follow in a repository. Manage them under **Constraints** in the dashboard.

:::note
Constraints are separate from the `CONSTRAIN` governance verdict used by [policies](./policies). This page covers the Constraints module only.
:::

## A rule

| Field | Meaning |
|-------|---------|
| Text | The rule itself |
| Scope | Organization, group, or repository (`host/owner/repo`) |
| Paths | Optional repo-relative globs. The rule applies everywhere when absent |
| On violation | What a broken exact check does: `acknowledge` (default), `approve`, or `block` |
| Owner, reference | Who owns it and an optional link |
| Status | `draft`, `active`, `advisory`, `probation`, or `disabled` |

:::warning A rule needs a confirmed check
A rule shown as **Not checked yet** is **not sent to any agent**, even when its status is `active`. The dashboard form does not create the check, and changing a rule's text or paths drops the one it had. Open **Agent effective set** to see what an agent really gets.
:::

Only `active`, `advisory`, and `probation` rules with a confirmed check reach an agent. Every status change is recorded in the rule's status history. A rule can be checked by an exact check or a judged (model-evaluated) check. For judged rules, the owner can record eligibility evidence (tier, sample size, false-positive rate, source) for the rule.

## The Constraints page

| Tab | Shows |
|-----|-------|
| Rules | All rules, filterable by status and scope; create, edit, change status |
| Acknowledgements | Replies developers gave when a rule applied: exception, wrong, or feedback |
| Suppressions | Active suppressions; revoking one needs `manage:constraint` |
| Proposals | Rules proposed by developers, which a manager can promote |
| Agent effective set | The rules that apply to one developer agent, built from its owner, groups, and repository |
| Shared context | Records published for developer agents. A retracted record stays in history but stops being sent |

Rules can also be kept in a repository file, `.openbox/constraints.yaml`, and synced from a connected GitHub repository. Exact and judged checks are stored in `.openbox/constraints.lock.yaml`, so edit the rule text, not the lock file.

## Permissions

| Permission | Allows |
|------------|--------|
| `read:constraint` | View rules, acknowledgements, suppressions, effective sets |
| `manage:constraint` | Create, edit, change status, delete, sync, revoke suppressions |
| `submit:constraint_proposal` | Propose a rule |
| `publish:constraint_context` | Publish shared context |
| `claim:developer_agent` | Claim a developer agent |

## Next Steps

- [Authorize phase](/trust-lifecycle/authorize)
- [Control Library](/core-concepts/control-library)
