---
title: Agent Identity
description: "How does an OpenBox agent prove its governance requests are genuine? Workload identity is the default for every new agent."
llms_description: Workload identity for new agents; legacy DID and unsigned agents
sidebar_position: 8
tags:
  - agent-management
  - cryptography
---

# Agent Identity

An agent has two separate credentials:

- The **API key** (`obx_live_*` / `obx_test_*`) authenticates the HTTP call.
- The **identity** proves *which agent* made it. If an API key leaks, an attacker can reach OpenBox but cannot act as the agent without the identity's private key.

## Workload identity (new agents)

Every new agent uses **workload identity**. It is the default and the only choice when you create an agent; there is no DID to provision.

| Step | What happens |
|------|--------------|
| **Create** | In **Agents → Add Agent**, choose **New Agent Identity**. Your browser generates an RSA key pair; OpenBox registers only the public half |
| **Save** | The **private key is shown once** after registration and cannot be recovered. It is printed with the API key as three environment variables |
| **Runtime** | The SDK uses the private key to exchange a signed assertion for a short-lived token, then sends it on every governance call in the `X-OpenBox-Workload-Token` header alongside the API key |
| **Verify** | OpenBox checks the token against the agent's registered identity before evaluating anything. A missing or mismatched token is rejected with `401` |

The three variables the dashboard prints:

```bash
OPENBOX_API_URL=https://core.openbox.ai
OPENBOX_API_KEY=obx_live_...
OPENBOX_WORKLOAD_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----...-----END PRIVATE KEY-----"
```

Save these lines in a `.env` file; the key is printed with `\n` escapes that a `.env` loader expands inside double quotes but a shell `export` does not. Do not paste the key into an interactive shell, where it stays in your history. Use the block exactly as the dashboard shows it; the URL is the one for your organization's environment.

### Linking an existing provider identity

If your organization's active identity provider is Okta or Microsoft Entra ID, the form offers the identities already synchronized from that provider instead of **New Agent Identity**. Choosing one registers the agent with that identity; OpenBox does not receive its private key, so the key stays with your provider credentials. Okta identities now link as workload identities, the same as new ones.

## Agents created before workload identity

Three older methods remain for agents that already exist. You cannot choose them for a new agent.

| Method | How it works | Runtime variables |
|--------|--------------|-------------------|
| **OpenBox DID** | A DID of the form `did:aip:<uuidv5>` and an Ed25519 key sign each request. The DID is stable across key rotation | `OPENBOX_AGENT_DID`, `OPENBOX_AGENT_PRIVATE_KEY` |
| **Legacy unsigned** | The API key alone authenticates the request | `OPENBOX_API_KEY` |
| **Okta (legacy)** | An Okta-issued key signs an assertion | `OPENBOX_OKTA_AGENT_PRIVATE_KEY` |

For a DID agent, **Settings → Identity & Credentials** still offers provisioning a DID, rotating the key, and enforcing signed requests; see [Agent Settings](/dashboard/agents/agent-settings#identity--credentials).

## Which SDKs support it

The Python and TypeScript base SDKs, LangGraph and Mastra read `OPENBOX_WORKLOAD_PRIVATE_KEY`. Temporal does not read the environment: pass the key as `workload_private_key=`. Integrations that cannot use workload identity yet (Deep Agents, LangChain, CrewAI, CopilotKit, n8n, OpenRouter) work only with agents created before it; their pages say so.

## Your responsibilities

- **Store the private key in your secrets manager.** It is shown once.
- **Never commit it or share it between agents.** Each agent has its own identity.
- **If it is exposed**, first use **Rotate Key** on the agent's API key, which stops the old API key at once. Then replace the identity in [Workload Authentication](/dashboard/agents/agent-settings#workload-authentication). A new identity is only a candidate: **the exposed key keeps working until you click Activate identity**.
- **If it is lost**, replace the identity the same way and redeploy with the new key once it is active.

## Related

- **[Registering Agents](/dashboard/agents/registering-agents)**: The create flow and credentials dialog
- **[Identity & Access](/administration/identity-and-access)**: People, roles, and API-key permissions
