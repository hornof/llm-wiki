---
title: "I've created three Claude Code skills that run a whole ticket set through subagents and leave me only the decisions (built on Matt Pocock's skills)"
type: source
medium: reddit-post
url: https://www.reddit.com/r/claudeskills/comments/1y4dcni/ive_created_three_claude_code_skills_that_run_a/
ingested: 2026-11-28
local_source: "_raw/I've created three Claude Code skills that run a whole ticket set through subagents and leave me only the decisions (built on Matt Pocock's skills).md"
---

## Summary

An r/claudeskills post by u/orkhanfarmanli sharing three skills that sit on top of Matt Pocock's spec-and-ticket skills: `/orchestrate` runs one fresh subagent per ticket in dependency order and writes anything needing a human to `flags.md`; `/flagman` walks the flags; `/fixer` applies the agreed fixes. The comments are the useful part: where to draw the line on what an agent may fix alone, how to hand a skill to a subagent, and real numbers from 13 runs. Repo: https://github.com/orkhanfarmanli/orchestrate-skills (not fetched).

## Key Claims / Takeaways

- **The flow** (author): each ticket agent implements with TDD, gets a spec review and Claude Code's correctness review, and commits; after the last ticket a whole-run review fixes *"the findings that have one obvious fix"*. *"It never pushes or opens a PR."*
- **Numbers from 13 runs** (author): *"The fix rounds triaged about 1,000 review findings. They fixed 173, dropped 590 as stale, duplicate or not worth a change, and left 247 for me."* *"About 40% of the fixes were logic bugs"*, *"Another 20% were weak tests. Only 3 were code contradicting the spec."*
- **A sharper line for auto-fixes** (u/torvalds75): also ask *"does the fix change something the spec didn't decide?"* Anything touching a public interface or schema goes to a human; *"the expensive part later is not the code, it's not knowing why it was chosen."* The author admitted his fix rounds had added database indexes on their own.
- **Handing skills to subagents** (u/torvalds75): subagents can't expand slash commands, so the orchestrator reads the protocol file and pastes it into the spawn prompt. *"One source of truth, no double install"*.
- **Done means checked** (author): a ticket moves to done only after the orchestrator checks git for a clean tree and a new commit. Models: *"I usually start with Fable as an orchestrator and opus agents doing the changes."*

## Pages Updated

- [[matt-pocock]]
