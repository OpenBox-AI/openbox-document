---
title: Getting Started with Citadel
description: "How do I add OpenBox governance to Citadel, 4142's agent engine: install the SDK, set the agent's identity, and govern tool calls and model calls?"
llms_description: "Citadel SDK quickstart: install, identity, middleware, verdicts"
sidebar_position: 5
tags:
  - getting-started
  - citadel
  - python
---

# Getting Started with Citadel

The OpenBox SDK for Citadel, 4142's LangGraph and CrewAI agent engine, governs Citadel's tool calls once you connect it to the tool loader. Model calls are governed only where you [wrap them](#govern-model-calls). The SDK is open source: **[OpenBox-AI/openbox-citadel-sdk-python](https://github.com/OpenBox-AI/openbox-citadel-sdk-python)**.

## Install

The package is **not published on PyPI** yet, so `pip install openbox-citadel-sdk-python` does not resolve. Install it from the repository. It needs Python 3.13 or later and pulls in the base OpenBox Python SDK.

```bash
pip install "git+https://github.com/OpenBox-AI/openbox-citadel-sdk-python.git"
```

## Set the Agent's Identity

Register the agent in the dashboard first (see [Registering Agents](/dashboard/agents/registering-agents)). Citadel supports every agent identity type. A **new agent** has a workload identity, so set three values from the dashboard, from your secret store, never exported in a shell:

| Variable | Value |
|----------|-------|
| `OPENBOX_API_URL` | Core API, for example `https://core.openbox.ai` (the default) |
| `OPENBOX_API_KEY` | The agent's API key. Required. The SDK refuses to start without it |
| `OPENBOX_WORKLOAD_PRIVATE_KEY` | The workload private key. Paste it as the dashboard shows it (quoted, on one line, with `\n`) or as a normal multi-line PEM |

The SDK picks the Core API route from the credentials you set, so it works with an agent created before workload identity too:

| Agent identity in the dashboard | Set |
|---|---|
| Workload identity | `OPENBOX_WORKLOAD_PRIVATE_KEY` |
| OpenBox DID (existing agents) | `OPENBOX_AGENT_DID` and `OPENBOX_AGENT_PRIVATE_KEY` |
| Okta AI Agent | `OPENBOX_OKTA_AGENT_PRIVATE_KEY` |
| API key only (legacy) | none of the above |

See [Agent Identity](/core-concepts/agent-identity).

## Connect the Tool Loader

Citadel's `bind()` has no `mw` argument, so add it first. In `engine/tools/loader.py`:

```diff title="engine/tools/loader.py"
         include_disabled: bool = False,
+        mw: Any = None,
     ) -> list[BoundTool]:
@@
             call = self._make_callable(decl)
+            if mw is not None:
+                call = mw.govern(decl, call)
             bound.append(
```

Keep Citadel's own `guarded()` wrapper outermost, so a call that Citadel refuses never reaches OpenBox. If you call `bind()` through a helper such as `bind_tools()`, pass `mw` through it too. The SDK's [integration guide](https://github.com/OpenBox-AI/openbox-citadel-sdk-python/blob/main/docs/integration.md) has every edit, including how a halt must cancel a campaign run.

## Wrap Each Turn

Create the middleware once at startup. Wrap each turn with `before_turn` and `after_turn`, and bind your tools through it.

```python title="startup and turn"
from openbox_citadel import create_openbox_citadel_middleware
from engine.tools.guard import ToolAccessDenied

mw = create_openbox_citadel_middleware(deny_exc=ToolAccessDenied)  # once, at startup

await mw.before_turn(workflow_type="chat", goal=user_message)
try:
    tools = loader.bind(agent, ctx, mw=mw)   # governance inside guarded()
    ...                                      # the turn
finally:
    await mw.after_turn()
```

`deny_exc` makes a refusal raise Citadel's own exception type, so no OpenBox type enters your engine code. Not creating the middleware is the off switch: nothing is governed.

## Govern Model Calls

The steps above govern tool calls only. To evaluate a model call, wrap it with `mw.govern_call(...)`, or `mw.govern_stream(...)` for a streamed response. A policy on model calls never fires for a call you do not wrap.

## What Happens to Each Verdict

| Verdict | Result |
|---------|--------|
| `allow`, `monitor`, `constrain` | The action proceeds |
| `block` | The action is refused and `deny_exc` is raised. If Core sent a remediation patch, it is carried on the error |
| `halt` | Stops everything. Raises `halt_exc` if you pass one, otherwise `deny_exc` |
| `require_approval` | The tool call waits for a human decision in [Approvals](/approvals). No decision yet means pending, never allow |

The approval wait defaults to 75 seconds (`approval_max_wait_seconds`). When it runs out, the call does not proceed. A rejected credential (401 or 403) fails the run.

## Next Steps

- [Citadel developer guide](/developer-guide/citadel) for configuration, ordering, and approvals
- [Approvals](/approvals) to decide pending requests
