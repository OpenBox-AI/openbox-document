---
title: Billing & Plans
description: "What do the Free, Growth, and Enterprise plans include, and how do evaluations, AI checks, seats, and the spending cap work?"
llms_description: Plans, evaluation and AI-check allowances, seats, spending cap
sidebar_position: 3
tags:
  - organization
  - reference
---

# Billing & Plans

OpenBox is sold in three plans: **Free**, **Growth**, and **Enterprise**. Each plan sets a monthly allowance of **evaluations**, a seat count, and which features are on. Open **Billing** in the sidebar to see your plan, track usage, and change plan. Plan prices and the exact limits for each plan are shown on the **Compare plans** tab, not repeated here.

## Plans

| Plan | Aimed at |
|------|----------|
| **Free** | Build and evaluate: a single-developer sandbox for prototyping agent governance |
| **Growth** | Production governance: teams shipping agents into production |
| **Enterprise** | Scale and assurance: regulated industries with strict compliance and runtime needs |

What each plan includes, as shown on **Compare plans**:

| Capability | Free | Growth | Enterprise |
|------------|:----:|:------:|:----------:|
| Evaluations per month, AI checks per month, agents, developer seats, audit-log retention | Limits set by the plan | Limits set by the plan | Evaluations, AI checks, and developer seats negotiated per contract; other limits set by the plan |
| Multi-agent timeline, webhooks, custom policies | No | Yes | Yes |
| **AI guardrails** | **No** | Yes | Yes |
| Goal alignment | No | Yes | Yes |
| SSO (SAML / OIDC), sandboxed execution, uptime SLA, 24x7 premium support | No | No | Yes |

:::note
**AI guardrails are not available on Free.** Moving to Free switches off AI guardrails and goal alignment, removes the **Developer** role from every member, and shortens how long session history is kept. The role removal and the clean-up run daily, so they can take up to a day. The rule-based guardrails (Ban Words, Regex Match, Secrets Detection, Web Sanitization) are never plan-gated and stay available on every plan.
:::

Subscriptions are billed monthly only; there is no annual price.

### Upgrade with a promo code

A promo code can be used only when you upgrade from **Free** to **Growth**:

1. On **Compare plans**, start the upgrade to Growth
2. Click **Have a promo code?**, enter the code, and click **Apply**
3. Check the discounted amount due today and the monthly charge, then click **Upgrade to Growth**

If you type a code, apply it or clear it before you upgrade. The upgrade button stays off until you do. The discount then appears on your invoices and in the **Next charge** banner.

## Evaluations and AI checks

An **evaluation** is a request for a governance decision. Every metered evaluation counts toward the plan's monthly **Evaluations** allowance, which resets each period.

An **AI check** is a protection that runs an AI model. How many AI checks one evaluation uses depends on the protections you enable on it:

| Uses zero AI checks | Uses one AI check per completed run |
|---------------------|-------------------------------------|
| Permission rules | PII Detection |
| Human approvals | PII — Advanced |
| Ban Words | NSFW Text |
| Regex Match | Toxicity Detection |
| Secrets Detection | Goal-drift detection |
| Web Sanitization | |

Only checks that OpenBox completes count toward the allowance. Applying the same AI protection separately to an input and an output uses two checks.

## What happens at the limit

| Situation | Result |
|-----------|--------|
| Monthly evaluations exhausted | With pay-as-you-go on, further evaluations are served and billed up to your spending cap. Otherwise, on Free and Growth, the request is refused until the next period or an upgrade (HTTP 402, `quota_exceeded`) |
| Monthly AI checks exhausted | With pay-as-you-go on, checks past the allowance are billed. Otherwise, on Free and Growth, the evaluation is refused for any agent that uses AI protections until the next period (HTTP 402, `ai_check_quota_exceeded`) |
| AI guardrails used on a plan without them | Refused (HTTP 403, `ai_checks_not_in_plan`) |
| Goal alignment on a plan without it | Refused (HTTP 403, `feature_not_licensed`) |
| Seat or agent ceiling reached | Refused until you change plan or free a seat (HTTP 402, `seat_limit_exceeded`) |

## Pay-as-you-go and the spending cap

On **Growth**, billing admins can turn on **pay-as-you-go** and set a **monthly spending cap** from the usage tab.

| Setting | Behavior |
|---------|----------|
| **Pay-as-you-go off** | On Growth, usage beyond your allowances is refused and nothing extra is billed |
| **Pay-as-you-go on** | Usage beyond your allowances is billed at the plan's overage rates, up to your cap if you set one |
| **Monthly spending cap** | A limit on your whole monthly bill, including the plan's base fee, so it cannot be set below the base fee. Remove it to bill with no limit |

A change applies to usage about 5 minutes after you save. Pay-as-you-go is only offered on Growth. Only billing admins (permission `write:billing`) can change these settings; everyone else sees the current state.

## Developer seats

The usage tab shows **developer seats** used against your seat count, with an **Over seat count** badge when more people hold the Developer role than the count allows. A billing admin can adjust the seat count (with an optional reason) and review the history. A seat count cannot go below the number of people who currently hold seats, or below the plan's own floor.

## The Billing page

| Tab | What it shows |
|-----|---------------|
| **Usage** | Meters for **Evaluations**, **AI checks**, **Agents**, and developer seats, with the pay-as-you-go and spending-cap card. Select a meter for the evaluation statistics: totals, change against the previous period, share of the monthly allowance, peak day, a daily chart, and a per-agent breakdown. |
| **Compare plans** | Free, Growth, and Enterprise side by side, with upgrade and downgrade, an AI-check explainer, and a cost calculator |
| **Invoices** | Statement history, and a **Next charge** banner for paying subscribers |
| **Reports**, **Licenses** | For self-hosted deployments, which are billed by contract rather than through the dashboard: signed usage reports per period, and license status and downloads |

The sidebar on the Billing page shows your current plan, month-to-date spend, next charge, and payment card. Updating the card always happens inside the dashboard.

## Related

- **[Organization](/administration/organization)**: Settings, audit log, webhooks, and security
- **[Guardrails](/trust-lifecycle/authorize/guardrails)**: The eight guardrail types
- **[Identity & Access](/administration/identity-and-access)**: Roles and permissions, including billing permissions
