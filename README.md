# Research Multi-Agent Skill

A portable, platform-neutral workflow for academic research using a decision lead (A), an executor (B), and an independent evidence verifier (C).

## Contents

- SKILL.md: skill entrypoint and operating protocol
- references/: reusable execution and review templates
- agents/openai.yaml: optional Codex-facing UI metadata

## Install

Copy the research-multi-agent directory into the skills directory supported by your agent platform. Platforms that do not implement the SKILL.md convention can use it as a system or project instruction, or adapt its role briefs to their native agent/task format. Multi-agent behavior requires platform support; otherwise use the documented sequential role simulation and disclose that limitation.

## Adaptation

The protocol does not require a particular vendor or model. Change only platform-specific installation or agent launch steps; preserve role boundaries, evidence requirements, user permissions, and honest reporting of independence.
