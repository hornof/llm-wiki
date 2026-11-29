---
name: Matt Pocock
type: person
affiliation: independent (Total TypeScript course; mattpocockuk online)
signal_sources: [twitter, github, youtube]
last_updated: 2026-11-28
---

## Who They Are

Matt Pocock (X handle `@mattpocockuk`) is a well-known TypeScript educator (Total TypeScript course; significant X / YouTube presence). Publishes the **`mattpocock/skills`** GitHub repository — *"Skills for Real Engineers"* — a curated collection of composable prompt-based skills for LLM coding agents (Claude, Codex, etc.) distributed as a shell-installable package via `npx skills@latest`. **The repo sits at 112.1K stars** as of late May 2026 — the **highest-star wiki-captured Claude-Code/Codex-skills artifact**. Pocock has 2 wiki surfaces so far: the repo (substantive, primary content) + a reactive friction post on Claude Code's workflow-trigger-detection behavior.

## Their Current Focus

- **2026-11-24 — others build orchestration on his skills** ([[orkhanfarmanli-orchestrate-skills-2026-11-24]]). A Reddit user's `/orchestrate` runs his spec-to-tickets output through one subagent per ticket, with his tdd, code-review and implement skills inside. In 13 runs about 1,000 review findings were triaged: 173 fixed automatically, 247 left for the human. The discussion's best rule: an agent fixes on its own only when the fix doesn't decide something the spec left open, such as an interface or schema.
- **2026-09-03 — amplifies `/show-me` + the composable review-layer skill cluster** ([[raw-batch-roundup-2026-09-03]]): Pocock calls **`/show-me`** (by **@dexhorthy** / Dexter Horthy, HumanLayer — `humanlayer/skills`) *"a phenomenal skill… a toolbox of nice ways to look at code"* that makes **PR descriptions easy to read** — clarifying it's a **style guide for showing diffs**, not a generator (*"it's up to you how you use it"*). Surfaces his own **`/wait-what`** (readability/verbosity-reduction, aihero.dev) and **`/grill-me`**; a reply composes them (*"/grill-with-mocks = grill-me + show-me"*). Signal: the [[skill-md|SKILL.md]] ecosystem maturing into **composable, single-purpose, attributed review/readability utilities** (not just capability skills). Also drew praise for his **credit-giving norm** (attributing dexhorthy vs silent repackaging). **Create-candidate**: dexter-horthy / `humanlayer/skills`.
- **2026-08-01 — "grill-driven development" (GDD)** ([[raw-batch-roundup-2026-08-02]]): pushes back on his skills being filed under *spec-driven development*. His specs are *"intended to be deleted immediately — not kept around, or treated as source code"*; they're *"just a projection of the decisions made during grilling."* Value is the **interrogation-to-clarity** process, not the artifact; proposes **GDD** (vs. Birgitta Boeckeler's "spec-first," which she keeps under SDD). Sharpens the [[agentic-engineering|spec-clarity]] thread: the durable asset is the decisions, not a persisted spec doc.
- **`mattpocock/skills`** repository ([[mattpocock-skills-repo-2026-05-30]]) — the highest-star wiki-captured cross-vendor Claude-Code/Codex-skills distribution; `npx skills@latest` install model
- **TypeScript-and-AI educator surface** — Total TypeScript course; YouTube; X content
- **Practitioner-friction surfacing** — example: 2026-05-31 frustration post on Claude Code's workflow-trigger-detection ([[dailybrief-roundup-2026-05-31]])

## Notable Takes

- **2026-05-30 — `mattpocock/skills` repository surfaces at 112.1K stars** ([[mattpocock-skills-repo-2026-05-30]]): *"Skills for Real Engineers — a curated collection of composable prompt-based skills for LLM coding agents (Claude, Codex, etc.)."* Distribution mechanism: `npx skills@latest` — significantly more frictionless than the *clone-and-copy* pattern of the [[forrest-chang|forrest-chang]] / [[hassid-cowork-setup-2026-04-07|Hassid]] cohort. **Cross-vendor by default** — practitioner-content-register evidence for the standardization-side of the [[claude-md-pattern#AGENTS.md: vendor-neutral sibling pattern (SQLite adoption, 2026-05-27)|CLAUDE.md vs AGENTS.md namespace-divergence question]].
- **2026-05-31 — Workflow-trigger frustration** ([[dailybrief-roundup-2026-05-31]]): *"So every time I say the word 'workflow' in Claude Code… (let's say, when I'm creating a new GitHub workflow) …it tries to enter 'workflow' mode, spinning up dozens of subagents to complete my task. Stupid fucking thing."* **Practitioner-divergence-on-same-UI-mechanism** vs [[nateherk-dynamic-workflows-2026-05-30|Nate Herk's same-day helpful-framing]] of the rainbow-highlight as an explicit-trigger requirement. Both observations are correct depending on user-intent context.

## Where to Follow

- X: [@mattpocockuk](https://x.com/mattpocockuk)
- GitHub: [github.com/mattpocock](https://github.com/mattpocock) (skills repo at `mattpocock/skills`)
- Total TypeScript: [totaltypescript.com](https://www.totaltypescript.com/)

- **`/wayfinder` skill — greenfield-planning "fog of war" (2026-08-20)** ([[dailybrief-roundup-2026-08-21]], Latent Space): a named [[skill-md|SKILL.md]] workflow for **cutting through the fog of unclear/greenfield projects** — structured planning-mode discovery when the spec doesn't exist yet. Extends Pocock's skills-ecosystem authorship (the 112K-star `mattpocock/skills` repo below) from reusable capabilities into a **planning/orientation** pattern; pairs with his [[agentic-engineering|disposable-spec]] framing (wayfinder is how you *find* the spec worth writing).

## Resources

- [[mattpocock-skills-repo-2026-05-30]] — 112.1K-star `mattpocock/skills` repository; `npx skills@latest` distribution; cross-vendor
- [[dailybrief-roundup-2026-05-31]] — workflow-trigger frustration post
- [[claude-md-pattern]] — namespace-divergence question Pocock's repo is evidence in
- [[claude-code]] — primary target of the skills repo
