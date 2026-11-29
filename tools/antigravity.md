---
name: Antigravity
type: tool
category: cli
status: gaining-traction
last_updated: 2026-11-28
---

## What It Is

**Google Antigravity** is Google's agent-first development platform — an **IDE and a CLI sharing one agent harness** ([docs](https://antigravity.google/docs/home/)), plus SDK and desktop surfaces. Google's entry in the coding-agent cohort alongside [[claude-code|Claude Code]] and [[codex|Codex]]. Per its own docs: parallel subagent execution across workspaces, async/scheduled tasks, artifact tracking and verification, MCP servers + custom skills, local execution with granular tool approval; runs on Gemini models.

## Traction Signals

- **2026-11-27/28 — Neon drives a wave of Antigravity use** ([[alexfinn-antigravity-neon-tips-2026-11-27]], [[ainews-coding-data-market-2026-11-27]]). Alex Finn's tips name `/swarm`, `/grill-me`, phone remote control (no mobile app) and Google's open-sourced deep-research skill, which Google says was preferred over no skill in more than 90% of blind evals. Complaints: "always allow" permissions don't generalize across similar commands, and the CLI installs via `curl | bash`. Pichai reported Antigravity tokens per day up 82% in six weeks ([[ainews-gemini-4-neon-frontier-return-2026-11-24]]).
- **2026-11-05 — Cheminformatics Skills from Google DeepMind** ([[deepmind-antigravity-cheminformatics-2026-11-05]]): turns Antigravity into a drug-design workbench. The model plans and reasons; RDKit does every molecular calculation. DeepMind's walkthrough goes from literature search to proposed molecules with synthesis routes in about an hour.
- **2026-06-27** — listed as a cross-compatibility target in the [[google-agents-cli-launch-akshay-pachaar-walkthrough-2026-06-27|google/agents-cli launch]]: *"Works seamlessly with: Antigravity CLI • Claude Code • Codex • and any other coding agent."*
- 9+ text mentions across wiki source pages before this page existed.

## Compared To

- **Vs. [[claude-code|Claude Code]] / [[codex|Codex]]**: same category; Antigravity leads with the IDE surface where the other two lead with terminal/CLI.

## Unverified

Pricing tiers, GA status, and adoption metrics — not checked beyond the official docs page (2026-10-02).

## Resources

- Official docs: https://antigravity.google/docs/home/
- [[google-agents-cli-launch-akshay-pachaar-walkthrough-2026-06-27]] · [[google]] · [[claude-code]] · [[codex]]

> Page history: rewritten 2026-10-02 — the 2026-06-29 version was corrupted with "canonical-" filler from an automated pass.
