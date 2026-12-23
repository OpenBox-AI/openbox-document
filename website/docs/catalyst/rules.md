---
title: Rules
description: "Write plain-language rules for a repository or for yourself in OpenBox Catalyst, check how each rule will be evaluated, and stamp agent commits with their session."
llms_description: "Catalyst plain-language rules and commit stamping"
sidebar_position: 7
tags:
  - catalyst
  - policy-authoring
---

# Rules

Write rules in plain language, such as *"Never edit files under `migrations/`"*. A model checks changes against each rule.

## Add a rule

1. Open **Rules**, pick the repository (or **Add Repository…**), then **Add Rule**.
2. Fill in:
   - **Rule**: the rule in plain language.
   - **Only for these files** (optional).
   - **Applies to**: **This Repository** or **Only Me**. You can't change this when editing an existing rule.
   - **When broken**: **Warn** (the default), **Ask Me** or **Block**.
3. Choose **Check Rule**. The **How OpenBox Checks It** card shows how the rule will be checked:
   - **Exact**: compiled to a precise check.
   - **AI-judged**: judged by the model. **AI-judged rules never block**; they warn or ask.
   - **Not Ready**.

   It also shows example changes marked *Would block* or *Would allow*. Use **Wrong?** on any you disagree with.
4. Review the change in the **Review Change** drawer, then **Save File**.

## Where rules are saved

- Repository rules: `.openbox/constraints.yaml` in the repo. Commit it to share the rules with your team.
- Personal rules: `~/.openbox/rules.yaml`.

Use **Recheck** (one rule) or **Recheck All** if a check is unavailable or out of date.

In Organization mode, Rules also shows locked **Organization** and **Your Groups** rules.

## Commit stamping

Commit stamping is automatic. Catalyst installs git hooks when a session starts in a repository, and before an agent's git command. They add an `OpenBox-Session` trailer to commits your agents make, which lets [FinOps](./finops.md) tie commits to tasks. Under Rules, **Commit Stamping** shows **Set Up** only when the hooks are missing, for example with a custom `core.hooksPath`.
