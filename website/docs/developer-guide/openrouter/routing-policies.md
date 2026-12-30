---
title: Routing Policies
description: "Write policies that constrain which providers may serve a prompt, approve data regions, and halt a session when the gateway routes outside them."
llms_description: Policy rules for provider allowlists and data residency
sidebar_position: 4
tags:
  - policy-authoring
  - openrouter
  - governance
  - compliance
---

# Routing Policies

A routing policy decides **where a prompt may go, before it goes**. It is an ordinary [policy](/trust-lifecycle/authorize/policies) that reads the routing claim on a model call and either allows it or refuses it.

There are two constraints, and they are not equally strong. A provider allowlist is enforced before the prompt is sent. The region can only be observed afterwards. Read [Proof of Routing](/developer-guide/openrouter/proof-of-routing#what-can-be-enforced-and-what-only-observed) before relying on either.

:::warning A policy cannot redirect a call
OpenBox ignores a `patch` that a policy returns. The call is **blocked, not redirected**. Set the providers you want in the request itself, and use the policy to refuse any call that does not.
:::

## The Routing Claim

With `preflightRouting` on, every model call carries a claim describing where it is about to go. In the policy form, find these fields under **Span - LLM Routing**. Each path starts with `spans[_].attributes.`

:::warning Keep `preflightRouting` on
With it off, the call carries no claim, so the rules on this page that check the request do not match and the call is **allowed**.
:::

| Attribute | Says |
|-----------|------|
| `openbox.routing.declared` | Whether this call named an allowlist at all |
| `openbox.routing.requested_only` | The providers it will accept |
| `openbox.routing.requested_order` | Preference order, which is a preference and not a promise |
| `openbox.routing.requested_models` | The model fallback chain |
| `openbox.routing.allow_fallbacks` | Whether it fails closed |
| `gen_ai.request.model` | The model asked for |

## Require That Routing Is Constrained

The simplest useful rule: no prompt leaves this agent without an allowlist. Decidable before it goes.

| Setting | Value |
|---|---|
| **Match** | Match all |
| **Condition 1** | `openbox.routing.declared` **is** `false` |
| **Decision** | `BLOCK` |

## Allow Only Trusted Providers

Refuse any call that does not limit itself to the provider you trust. Choose **Match any**, so that a call with no allowlist is refused too:

| Setting | Value |
|---|---|
| **Match** | Match any |
| **Condition 1** | `openbox.routing.declared` **is** `false` |
| **Condition 2** | `openbox.routing.requested_only` **does not contain** `["openai"]` |
| **Decision** | `BLOCK` |

Type the brackets and quotes as shown. They make the rule match the whole list, so `["openai", "azure"]` is refused.

A call passes only when its request already names that allowlist, with `provider.only: ["openai"]`. **OpenRouter itself** then refuses rather than falling back to a provider you did not approve.

## Stop After an Unapproved Region

OpenRouter honours `provider.only` but has no region parameter, so a region cannot be enforced before the call. The gateway reports the region afterwards, and a policy can stop the session on it:

| Setting | Value |
|---|---|
| **Match** | Match all |
| **Condition 1** | `gen_ai.upstream.data_region` **is not** `eu` |
| **Decision** | `HALT` |

Enter the region exactly as the gateway reports it. If the gateway reports no region, the rule does not match.

This produces evidence, not prevention: the prompt that broke the rule has already been processed.

### `global` is compared literally

A plain `openai/gpt-4o-mini` call reports `data_region: global` while being served by Azure. `global` means no regional endpoint was used — exactly what an operator who approved only `eu` needs to see fail. If any zone is acceptable, do not use this rule.

## Halt on an Untrusted Provider

The provenance record is a span, so a policy can decide on it directly:

| Setting | Value |
|---|---|
| **Match** | Match all |
| **Condition 1** | `gen_ai.upstream.provider` **does not contain** `anthropic` |
| **Decision** | `HALT` |

The session ends `halted`, with the reason recorded against the model call that broke the rule.

## Catch a Substituted Model

| Setting | Value |
|---|---|
| **Match** | Match all |
| **Condition 1** | `openbox.model.honored` **is** `false` |
| **Decision** | `HALT` |

`openbox.model.honored` is absent — not `false` — for `openrouter/auto`, because choosing the model is the point there. Comparing against `false` therefore never fires on an auto-routed call.

## Choosing Between the Two Ends

| You want to | Write the rule against |
|-------------|------------------------|
| Stop a prompt reaching an untrusted provider | The **routing claim**, pre-flight |
| Halt after the gateway routed outside your rules | The **provenance record**, post-hoc |
| Halt after a model substitution or an unapproved region | The **provenance record**, post-hoc |

## Related Pages

- **[Policies](/trust-lifecycle/authorize/policies)** - How policies are authored and versioned
- **[Routing Attributes](/developer-guide/openrouter/routing-attributes)** - Every field both ends carry
- **[Proof of Routing](/developer-guide/openrouter/proof-of-routing)** - What can be enforced and what only observed
- **[Routing Integrity](/developer-guide/openrouter/routing-integrity)** - Where the outcomes appear
