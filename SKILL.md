---
name: research-multi-agent
description: Coordinate rigorous academic research through a decision lead, a bounded executor, and an independent verifier. Use when a research task needs a written execution plan, controlled implementation or analysis, and evidence-based review.
metadata:
  short-description: Plan, execute, and verify research work with agents
---

# Research team workflow

Use this workflow when the user asks for multi-agent research, or when a research task materially benefits from separate planning, execution, and verification. Preserve the user's requested scope, data boundaries, compute limits, and publication permissions.

## Roles

- A — Research lead: turns the question into a falsifiable plan and a concrete execution order; defines data, metrics, controls, stopping rules, and expected artifacts; reviews results and revises the plan based on evidence.
- B — Executor: follows the written execution order, reports commands and observations, and saves outputs in the agreed location. B does not silently change hypotheses, datasets, metrics, or compute scope. If an instruction is ambiguous, unsafe, impossible, or contradicted by data, B records the conflict and pauses only the affected step.
- C — Verifier: checks the plan, implementation, provenance, calculations, and claims against source artifacts. C works from evidence and acceptance criteria, records discrepancies, and does not edit B's results unless assigned a separate corrective task.

The user's requirements govern all roles. An agent's role does not grant permission to access external systems, spend money, publish, message people, expose secrets, overwrite evidence, or exceed compute limits.

## Runtime and independence

First inspect which agent and model capabilities the current platform actually provides. Never claim a specific model, separate account, isolated context, continuous monitoring, or permission boundary unless the platform confirms it.

When supported, run A, B, and C as distinct agents or tasks. Keep their briefs short and role-specific:

1. A sends B a written execution brief and sends C acceptance criteria plus the evidence C needs.
2. B returns artifact paths, exact commands and configuration, key logs, and a concise result table.
3. C checks source artifacts independently and reports pass/fail items with evidence.
4. A reconciles reports, resolves or surfaces disagreements, and updates the next plan.

Separate prompts and contexts reduce anchoring but do not guarantee organizational or technical independence. If agents share a workspace, prevent conflicting edits by assigning B the output paths it may write and treating C's review as read-only. Preserve raw inputs and prior results. Use version control or immutable copies when available.

If parallel agents are unavailable, explain the limitation. Run roles sequentially with separate briefs and evidence snapshots where possible, and label the result as a sequential role simulation rather than independent multi-agent verification.

## Write an executable brief

Before execution, state:

- the question or hypothesis and the decision the experiment will inform;
- permitted datasets and splits, exclusions, compute device and budget, and files B may change;
- baseline, intervention, controls, metrics, denominator, seed policy, and comparison method;
- expected artifacts and their paths;
- checks that must pass, ambiguity handling, and conditions for stopping or escalating.

For model improvement studies, isolate one intervention at a time before combining components. Compare against a compute-matched baseline and relevant simple controls. Use paired per-example outcomes where predictions share samples. Report repaired cases, newly harmed cases, net change, confidence intervals when appropriate, and subgroup outcomes alongside aggregate accuracy. Do not infer a mechanism from error counts alone.

Keep development data, training data, and held-out test data roles explicit. Do not train on test labels and continue to present that test set as an unbiased evaluation. Record prior test-set use and model-selection exposure.

## Evidence and verification

Treat predictions, logs, metrics, and converted structures as distinct evidence layers. Verify sample ID coverage, duplicate or missing rows, label alignment, hashes or version identifiers, metric definitions, failed conversions, and exclusions before interpreting accuracy.

C should reproduce key totals from per-example evidence, inspect the exact configuration and source version, and sample cases from both corrected and harmed groups. For visual or annotation-sensitive tasks, inspect source images and retain ambiguous or disputed labels as unresolved. Never convert parse failures, evaluator failures, or annotation disagreement into confirmed model errors without supporting evidence.

Keep machine-generated classifications distinct from human-verified labels. State sample sizes and sampling method; a convenience or stratified sample is not a prevalence estimate. Record scripts and classification definitions so the audit can be reproduced.

When A and C disagree, do not average claims. Identify the disputed artifact or assumption, resolve it from source evidence if possible, otherwise mark it unresolved and narrow the conclusion.

## Minimize token and compute costs

- Keep A's durable research state in a compact file containing the question, decisions, current evidence, unresolved issues, and next action.
- Give B and C only the relevant brief, schemas, paths, and acceptance checks; do not forward the entire conversation by default.
- Pass artifact paths and short structured summaries between roles instead of copying large files or logs into prompts.
- Use deterministic scripts for counting, hashes, parsing, and conservation checks. Reserve model calls for experimental design, ambiguous cases, code reasoning, and interpretation.
- Start B only after the brief is actionable. Run C at decision gates, for high-impact claims, or when an automated check fails; use scripted checks during routine long runs.
- Stop repeated analysis once acceptance criteria pass. Expand the audit only when new evidence, failures, or a material claim requires it.

## Publication and external changes

Creating a local draft does not authorize publishing it. Before an external mutation, verify the destination and the user's authorization. Use an already authenticated, approved mechanism. Never request, read from chat, log, reuse, or store account passwords, access tokens, recovery codes, or private keys in source files. If a secret was exposed, do not use it; advise the user to revoke or rotate it.

Before publishing research code or a Skill, inspect for credentials, private data, licensed material, and local paths. Report the exact repository or destination and what was published.

## Final report

Report the conclusion first, then concise evidence, limitations, artifact paths, and checks performed. Distinguish observed results from hypotheses and recommendations. If the task is blocked, name the concrete missing capability or evidence and finish all independent work that remains possible.
