---
title: FinOps
description: "See what your coding agents cost and produced in OpenBox Catalyst: estimated cost per task, automatic task grouping, task receipts and how prices are estimated."
llms_description: "Catalyst FinOps cost estimates and task receipts"
sidebar_position: 8
tags:
  - catalyst
  - observability
---

# FinOps

:::tip 🆕 New page in this review
Everything on this page is new.
:::

What your agents cost, and what they produced.

:::note
Costs are **API-equivalent estimates from public prices**, not your subscription bill.
:::

- **Period:** Today · This Week (the default) · This Month · Custom Range…
- **Totals:** Estimated cost, Tasks, Commits.
- **Filters:** agent, work type, project, model. You can also search.
- **Cost by:** Work Type · Project · Agent · Model · Activity, with an effort bar alongside.
- **Columns:** Task and Estimated Cost are always shown. Commits and vs. Typical are on by default. Tokens, Re-reading, Rework and Agents are optional.

## Tasks are created automatically

- Every prompt is grouped into a task within a few minutes.
- The default model names the task and labels it with a work type (feature, bugfix, docs, style, refactor, test or general) and activities (investigating, building, testing, documenting, reviewing, reworking).
- The model only sees short summaries, never your source files or transcripts.
- Rename a task, or set its status: *In progress*, *Completed*, *Abandoned* or *Reopened*. Tasks you renamed show **Named by you**.
- Catalyst suggests statuses but never applies them for you: *Ready to close* after 24 hours with no activity, *Idle* after 7 days (with a count of any unmerged commits), *Active again since…*.

## Task receipt

| Card | What it shows |
|---|---|
| **What It Cost** | Sessions, dates, agents, tokens. |
| **What It Produced** | Commits and lines added and removed. |
| **How Efficient** | *Re-reading* (the share of cost spent re-reading cached context) and *Rework*. |
| **Compared with Your Typical** | The cost compared with the median for similar tasks. |

The receipt ends with a tip when re-reading or rework is high, a *Where the Effort Went* bar, and the commits.

## Pricing

- Prices come from the public llm-prices list. Catalyst checks it daily, in both modes.
- An estimate never changes once it's made.
- Usage without a known price shows as **Not priced** or **partial**. Its tokens are still counted.
- Only commits [stamped](./rules.md#commit-stamping) from a governed session count. They are read locally.
