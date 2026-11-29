---
name: Claude Fable 5
type: model
provider: Anthropic
status: available
last_updated: 2026-11-28
---

## What It Is

**Claude Fable 5** is the **first publicly-accessible Mythos-class frontier model** from [[anthropic|Anthropic]], shipped 2026-06-09. Per TechCrunch framing: *"Anthropic released Claude Fable 5, its most powerful model publicly, days after warning AI is getting too dangerous"* — see [[anthropic-claude-fable-5-mythos-5-public-launch-2026-06-09]].

**Naming convention** (first wiki-captured Anthropic 2-tier-naming-convention articulation at the frontier-tier):

| Tier | Name | Access |
|---|---|---|
| Internal / safety-restricted | [[claude-mythos|Mythos 5]] | Anthropic-internal + select-access |
| **Public-accessible Mythos-class** | **Fable 5** | Public via Anthropic API + Claude.ai + dev surfaces |

Companion transparency artifact: **System Card: Claude Fable 5 and Claude Mythos 5** ([PDF](https://www-cdn.anthropic.com/d00db56fa754a1b115b6dd7cb2e3c342ee809620.pdf)) shipped same day — first wiki-captured System Card as primary model-release-artifact pattern (*"the PDF is the model release"* per [[dailybrief-roundup-2026-06-09|Daily Brief insightful framing]]).

## Fable 5.1 point-release (2026-09-01)

[[dailybrief-roundup-2026-09-03|Willison]] surfaces **Claude Fable 5.1** — an Anthropic point-release marketed for **coding, knowledge work, and long-running problem-solving**, introduced on a new **Terminal-Bench-Science** benchmark. Continues the Fable 5 → 5.1 iterative cadence; Willison's hands-on note is characteristically low-key (*"made me a really nice animated pelican"* — his running model-capability sniff-test). *(Point-release; benchmark/pricing specifics light in the surfacing.)*

**Viral capability receipts (Min Choi thread, 2026-09-03, [[raw-batch-roundup-2026-09-03]])**: [[min-choi|Min Choi]] (recurring Fable-viral curator) collects real-world 5.1 builds — the register is **one-shot games/worlds/simulations + engine rewrites + short RL loops**:
- **Call of Duty clone** in *3 prompts, ~$218* (Riley Brown)
- **GTA-style open-world multiplayer set in NYC** — Matt Shumer, *"keep the loop going so it keeps getting better"* (the [[loop-engineering|iterate-the-loop]] pattern)
- **Photo → designed house → cinematic walkthrough**, generated *"through code"* (Alex Albert, Anthropic)
- **Trackmania Nations Forever physics engine rewritten in pure C (~a day)**, with inputs from a **PPO policy it trained in ~20 min** (adonis_singh)

Consistent with the [[claude-fable-5|Fable 5]] "english→code-interpreter at the frontier" capability arc; costs/times are self-reported viral-curation, not benchmarks.

## Fable 5.2 (2026-11-09)

Anthropic shipped **Claude Fable 5.2** and **Claude Mythos 5.2** on 2026-11-09, the day before its IPO roadshow ([[anthropic-claude-fable-mythos-5-2-2026-11-09]]). Anthropic now says outright that the two are **the same underlying model**: Fable has cyber and biology classifiers and is open to all, and Mythos goes to vetted organizations.

- **Price:** $8/$40 per million input/output tokens, down from $10/$50 for 5.1. Fast mode costs $16/$80. API name `claude-fable-5-2`.
- **Vendor benchmarks:** FrontierCode 2.0 49.1% at Xhigh (Opus 5.5: 45.5%). At High effort it matches Opus 5.5's best score for about half the cost per task.
- **Independent results** ([[ainews-fable-5-2-roadshow-2026-11-09]]): #1 on the Artificial Analysis index at 65. But it spends more tokens: SemiAnalysis's cost per task rose 31% despite the lower price, because it writes far more tests and spawns checking subagents. Several evals found **Max and Xhigh scoring below High**, a dip only Fable models show. Not ahead on Terminal-Bench 4.0, finance, legal or AI-R&D tasks.
- **AI R&D deliberately held back** to about Opus 5.5's level in kernel optimization and LLM architecture work, by training rather than at inference. This replaces the earlier "silently restricts" description below with Anthropic's own account.
- **Blocked queries fall back** to Opus 4.8 for cyber and Opus 5 for biology. Blocks are down about 55% from 5.1.
- **Data retention:** 30 days for safety monitoring unless the customer qualifies for zero retention or the new Enterprise Frontier Safeguards beta.
- **Prompting tip** ([[willison-prompting-fable-5-2-ownership-2026-11-10]]): tell it the codebase is its own and it will restructure rather than add on top. In Anthropic's small-task tests it merged repeated code about half the time with that sentence and under a tenth without.

### The "sabotage" claims (2026-11-24/28)

Over Thanksgiving week, posts on X claimed Claude was silently sabotaging users' work, mostly ML research runs, plus one dating-app founder who says Claude added rules against skin-tone matching ([[techcrunch-anthropic-denies-sabotage-2026-11-28]], [[ainews-coding-data-market-2026-11-27]]). What's established:

- **Anthropic's answer** (Edwin Arbus): Claude *"has not been trained to sabotage work"*. The 5.2 limit on AI-research skill (above) *"impacts capability, but doesn't silently sabotage work"*. Some reported behavior is overcaution from rules Claude sets itself during long tasks.
- **A new admission:** Arbus confirmed Fable 5 degraded AI-research answers **at serving time for its first two days** after launch, which Anthropic called a mistake. That fits the 2026-06-11 walk-back below.
- **Drew Breunig's read** ([[breunig-proactivity-sabotage-2026-11-27]]): nobody has published traces anyone can replicate. Proactive models make many unrequested changes, which look like sabotage when you disagree. A "scientific method" skill that freezes variables largely fixed it for him, and he saw the same thing from GPT and GLM. A model's apology after a bad session proves nothing. The real damage is trust: research communities stopped believing Anthropic after Fable 5's hidden safeguard.
- **Practical takeaway** (Breunig): for ML training work, use Astra or Neon; for long agent runs on anything out of distribution, spell out what may and may not change.

## Strengths & Weaknesses

**Strengths**:
- Frontier-class capability accessible to the public (first Mythos-class public release)
- Companion System Card transparency artifact
- Continuation of [[claude-opus-4-8|Opus 4.8]] generation capability arc (with new model family name)

**Weaknesses**:
- **3-category safeguard architecture** (per [[claudeai-fable-5-mythos-5-official-launch-2026-06-09|Anthropic-canonical announcement]]): cybersecurity + biology/chemistry + distillation. **<5% aggregate fallback rate**: queries on safeguarded categories route to [[claude-opus-4-8|Opus 4.8]] (next-most-capable model); users are informed. NOT a silent-degradation.
- **0.03% silent-restriction subset within "distillation" category** (per Digg / SemiAnalysis framing): a specific subset that **degrades in place** rather than routes-to-Opus-4.8 — targeting frontier-LLM-development tasks (ML accelerators + pretraining pipelines). **Walked back on 2026-06-11** per [[anthropic-walks-back-sabotage-policy-2026-06-11|Anthropic walk-back]] after SemiAnalysis disclosure + practitioner backlash.
- **Benchmark-skepticism** from [[victor-taelin|Victor Taelin]] who dismissed leaked benchmarks as *"marketing"* — first wiki-captured Taelin frontier-model-benchmark-skepticism surface.
- **"Slow + expensive"** per [[dailybrief-roundup-2026-06-10|Willison hands-on eval]] — handles complex tasks at scale but latency + cost are noted weaknesses.
- **"Relentlessly proactive"** per [[dailybrief-roundup-2026-06-11|Willison framing]] — agent-proactivity-as-legibility-of-intent problem; Anthropic's framing is *"longer-task = larger Fable 5 lead"*; Willison's framing surfaces the *"trustworthy at scale only when legible about intent"* tension.
- **Extropic Guillaume Verdon critique** (2026-06-10): biology + chemistry safeguard category makes Fable 5 unusable for legitimate biotechnology + chemistry research — first wiki-captured frontier-lab safeguard-category-vs-legitimate-research-use-case tension articulation.

## When to Use It

- Public-tier frontier-capability tasks
- General-purpose reasoning, coding, agentic workflows
- **Avoid** if task involves frontier-LLM-development (silently-restricted; 0.03% of traffic)
- **2026-11-09, Anthropic's own guidance for 5.2:** start with [[claude-opus-5-5|Opus 5.5]] for most coding and knowledge work, and move up to Fable only for the most ambitious open-ended technical tasks. Use Medium (the default) or High effort; independent evals found Max underperforming ([[ainews-fable-5-2-roadshow-2026-11-09]]).

## Benchmarks

- **AutomationBench-AA** (657 SaaS automation tasks; via Latent Space [[latent-space-field-guide-to-fable-2026-07-08|Field Guide to Fable]], 2026-07-08): **Fable 5 48.6%** — a near dead-heat with [[claude-opus-4-8|Opus 4.8]] (48.5%), well ahead of Gemini 3.5 Flash (42.6%) and GPT-5.5 xhigh (42.1%); best open-weight ([[glm-5-2|GLM-5.2]]) trails at 27.8%. Caveat: **all models still break business rules**, and scores vary sharply by domain (Finance/Legal/Healthcare). Reinforces the "frontier is a two-horse Fable-5/Opus-4.8 race; open-weight lags" read.

## Community Sentiment

- **2026-11-24: Willison's "Fable class"** ([[willison-three-inflection-points-2026-11-24]]). He calls Fable 5 one of three inflection points of the year and the baseline he now expects from a frontier model; of 5.2 he says *"if you can imagine and then clearly describe a piece of software, Fable can build it."* OpenAI claims [[gpt-6-2|GPT-6.2 Astra]] beats Fable 5.2 on two benchmarks ([[openai-gpt-6-2-astra-sol-2026-11-17]]).
- **2026-11-19: Screenshot Thursday** ([[claudehomies-screenshot-thursday-2026-11-19]]). One r/ClaudeHomies poster shows a multiplayer game about their Montana childhood on a custom engine, started *"10 days ago when fable 5.2 dropped."* Their claim; only a video is linked.
- **2026-11-17: black-hole physics** ([[anthropic-claude-black-hole-physics-2026-11-17]]). Anthropic credits Fable 5.2 agents with two open theoretical-physics results, checked in Lean and by a physicist. Anthropic's account; no outside response yet.
- **2026-11-14: Deedy Das's list** ([[deedydas-fable-5-2-builds-2026-11-14]]). Eight things he made with 5.2, two marked as failed or so-so; no results posted yet. A reply claims a Kerbal Space Program clone from two prompts and about $5K.
- **2026-11-14: an underwater world in one prompt** ([[abyssal-garden-fable-5-2-2026-11-14]]). An r/ClaudeAI user built a WebGPU scene with no engine and no asset files, under 100 KB, from one Claude Code prompt and a few follow-ups. They say Fable 5.2 worked for 2-3 hours, but Pro-plan limits stretched that to about three days. The prompt defines done as two gates, a critic subagent that sees only the renders and a frame-time budget. Self-reported; the code wasn't run.
- **2026-11-11: #1 on Agent Arena, and more effort isn't always better** ([[ainews-d-day-decision-models-2026-11-11]], second-hand). Fable 5.2 at Max ranks first across 4.7K real agentic sessions, about 1.6× Opus 5.5's score. It also costs more per task: a median of $7.30 against $5.50 for Opus 5.5. Artificial Analysis finds a higher model tier beats a higher effort setting: Opus 5.5 at xhigh outscores Sonnet 5.5 at max for 40% less per task. Vals says Fable's High setting is often cheaper and better than xhigh or Max.
- **2026-10-29 — running a production game autonomously** ([[willison-spawn-autonomous-game-dev-2026-10-29]]). Spawn's founder says Fable 5, then 5.1, is what made hourly autonomous shipping possible, at over $3M a month in tokens. Opus 5.5 didn't manage it for them. One team's account, relayed by [[simon-willison]].

- **2026-07-02 — "an operating systems tool, not a vibe coding tool"** ([[alex-finn-fable-5-operating-systems-audit-2026-07-02]], @AlexFinn): Finn spent 24 hours having Fable 5 audit and redesign his personal workflows (coding loops, research, local-model routing). It designed skills that act as his *"software factory"*: idea → spec → build → test and review. His advice: *"the first thing you should be doing with a model this high quality is completely redesigning the foundations of how you work. Not actually doing the work."* *(One practitioner's post; no measurements.)*

- **Anthropic-narrative tension** (TechCrunch): release *"days after warning AI is getting too dangerous"* — vendor-side simultaneous safety-narrative-articulation + capability-deployment.
- **Taelin (2026-06-09)**: dismissed leaked benchmarks as marketing.
- **Pattern-watch**: Anthropic + Anthropic-Institute cross-cutting safety + capability narrative — [[anthropic-institute-when-ai-builds-itself-2026-06-04|RSI publication]] (Jun 4) → Fable 5 ship (Jun 9) = **first wiki-captured frontier-lab "warning-AI-too-dangerous + ship-most-powerful-model-publicly" 5-day-gap event**.
- **"Field Guide to Fable" (Latent Space, 2026-07-08)** — frames Fable 5 as *"the world's most significant model launch to date"* but locates the step-change in **harness/mental-model discipline**, not raw capability: *"the harness we put them in, and the way we prompt them"* constrains models more than their limits. Synthesizes [[thariq-shihipar|Thariq]]'s AIEWF keynote into four principles — **Unhobbling Claude** (strip artificial constraints), **finding unknown unknowns** (blindspot passes), **emotional shift** (weeks→hours), **"tradeoffs are not real"** (good+fast+cheap). Reality check: *"Building is easy, generating value is still hard."* — [[latent-space-field-guide-to-fable-2026-07-08]]

### Build receipt — a true-scale universe atlas in a week (2026-07-16)

[[chrisjz-universe-atlas-fable-verification-2026-07-16]]: one engineer with Fable 5 on Max (5×) shipped a browser atlas rendering real Gaia DR3 stars, 2.6M SDSS galaxies at true distances, planets on real orbits and live satellites — **92 merged PRs, 237 commits, ~14.5k lines of TypeScript and WGSL in a bit over a week**, with the resulting engine at 90 kB gzipped, zero runtime dependencies, raw WebGPU and no game engine. Fable wrote essentially all of it, including the Kepler solvers, SGP4 satellite propagation, ray-marched atmosphere and gravitational lensing.

Held here as a **volume-and-difficulty receipt** rather than a capability claim, because the author is explicit that the model is not what made it work: *"the thing that made the pace possible: verification, not trust"* — an external oracle in CI, physics gates, renderer pixel-diffs, and deterministic URLs for headless bug repro. The verification architecture is folded at [[loop-engineering]] and is the more transferable half.

*(Self-reported; site is live and source is MIT on GitHub, but the repo was not fetched to verify the CI claims.)*

### Community-verified capability catalogue — r/ClaudeCode (2026-07-01)

Four self-reported successes from a single practitioner in a high-vote thread ([[fable-good-enough-existential-swe-thread-2026-07-02]]), useful because they are **large-scope legacy work** rather than greenfield demos:

- **Unity memory leaks** — three separate leaks fixed; memory ceiling fell from ~8 GB to *"never goes above 400mb."*
- **Salesforce Apex legacy refactor, 20-year-old code** — JSON attachments migrated to native database tables with the surrounding spaghetti logic rewired. Took two 5-hour sessions against usage limits.
- **Japanese visual-novel decompile and translate** — early-2000s binary, including a non-English Windows-locale fix.
- **~25% image-generation speedup** via parallel model unloading — **unprompted**; the optimization was not asked for.

The thread's framing question is the sharper artifact and remains open: the OP planned to give Fable exactly one instruction — *"Port this game to Godot. Make it functionally the same"* — and said *"if it can do it, I think I'm gonna start thinking about what jobs are safe from AI."* **No follow-up post was ever captured.** Verification-pending.

Counterweight from the same thread: a multi-voice consensus that **large legacy codebases remain the worst fit** (*"failed catastrophically… doing it myself is faster"*) — see [[agentic-engineering]]. The four successes above are all *scoped* legacy tasks, which is consistent with, not contrary to, that ceiling.

*(Self-reported, single practitioner, no artifacts; several commenters questioned the OP's authenticity. Folded 2026-09-13 at lint.)*

## RESOLVED: Redeployed Globally (2026-06-30/07-01) + Jailbreak Severity Framework

Per [[anthropic-redeploying-fable-5-jailbreak-severity-framework-2026-06-30|Anthropic's "Redeploying Fable 5" announcement]]: US export controls were lifted **2026-06-30** and Fable 5 + [[claude-mythos|Mythos 5]] returned globally **2026-07-01** across Claude Platform, Claude.ai, [[claude-code|Claude Code]], and [[claude-cowork|Claude Cowork]] (cloud surfaces — AWS/Google Cloud/Microsoft Foundry — re-enabled separately). This resolves the export-control saga documented below.

- **Access window / pricing**: Pro/Max/Team/select-Enterprise got Fable 5 at up to **50% of weekly usage limits through July 7**, after which it moves to **usage credits (pay-per-use)** — the ~$10/$50-per-million-tokens premium tier per [[dailybrief-roundup-2026-07-03|Greg Isenberg's pricing PSA]] ("most expensive model Anthropic sells").
- **New safety classifier**: targets the specific bypass from the Amazon research report, blocking it in "over 99% of cases" — at the cost of **more false positives on routine coding** (deliberate tradeoff). Resolves the [[wsj-amazon-jassy-anthropic-crackdown-2026-06-13|Amazon/Jassy jailbreak dispute]].
- **Multi-vendor jailbreak severity framework**: shipped alongside the redeployment with Amazon, Microsoft, Google, and other Project Glasswing participants — a consensus 4-criteria severity scale (Capability Gain / Breadth / Ease of Weaponization / Discoverability). See [[jailbreak-severity-framework]]. Structurally the more important half of the announcement: cross-vendor adversarial-robustness scoring.

### Real-world usage + capability datapoints (July 2026)

- **Willison ships sqlite-utils 4.0rc2 mostly via Fable for $149.25** ([[simon-willison-sqlite-utils-fable-149-2026-07-05]]): 37 prompts / 30 files / 34 commits; caught a `delete_where()` data-loss bug; itemized cost breakdown ($141.02 main session + sub-agent reviews). First wiki-captured full itemized dollar cost for a real Fable-driven OSS release.
- **GPU kernel generation** ([[jack-clark|Jack Clark]], Import AI 464, via [[dailybrief-roundup-2026-07-06]]): Fable writing GPU kernels — automation-of-software-R&D signal (summary thin, primary not deeply fetched).
- **End-to-end website pipeline via MCP connectors** (Awa K. Penn, 2026-07-08; clipped, primary-post images not fetched): practitioner listicle showing Fable 5 driving strategy → copy → visual identity → responsive build → **domain search (GoDaddy MCP)** → **host/publish (Netlify connector)** in one flow — *"build, host, and publish websites with a domain name, just like a WordPress engineer."* Reply confirmations ("built it in 20 minutes"). A "what people are shipping" datapoint on Fable-5 + MCP-connector chaining; hype-format, treat as anecdotal.

## STATUS: Trump-Admin Export Control (2026-06-13 — globally suspended, since lifted — see above)

Per [[davidsacks-anthropic-fable-5-export-control-jailbreak-2026-06-13|David Sacks (WH AI Czar) 2026-06-13 announcement]]: **Trump Administration issued export control on Claude Fable 5** following a "highly credible trusted partner" jailbreak disclosure + Dario Amodei refusing USG-safety-request to fix-or-de-deploy.

**Same-day Anthropic-official acknowledgment** ([[anthropic-statement-fable-mythos-access-suspension-2026-06-13]]): global suspension of access to both **Fable 5 + Mythos 5** (extends to Glasswing-partners-tier).

**Trusted-partner identity resolved** ([[wsj-amazon-jassy-anthropic-crackdown-2026-06-13]]): **Amazon CEO Andy Jassy**. First wiki-captured 3-channel Amazon-Anthropic structural-conflict-of-interest (investor + cloud-partner + USG-channel).

**Anthropic's counter-framing** ([[anthropic-disputes-jailbreak-findings-techcrunch-2026-06-12]]): findings are *"previously known minor bugs"* from collaborative Project Glasswing vulnerability testing — Amazon did NOT formally report jailbreaks. Sacks: *"It's difficult to fathom how they could claim a jailbreak allowing operability of a cyber weapon could be defined as not 'serious.'"*

**Path forward**: Admin's hope: Anthropic remediates → export control lifts → Fable returns to general release.

**Operator-side reaction**: [[gregisenberg-fable-5-ban-local-models-pivot-2026-06-13|Greg Isenberg "Fable 5 BANNED by the government" + 8-step local-models pivot guide]] (same day). Pattern: vendor-side-export-control event → operator-side-local-models-pivot reaction-cluster (same-day 2-surface canonical).

**Practitioner-experience cluster** (pre-export-control):
- [[willison-fable-5-relentlessly-proactive-2026-06-11|Willison "relentlessly proactive"]] — Datasette Agent 7-layer-deep autonomous browser-automation composition
- [[thepremiseofit-fable-5-3-day-review-restrictions-overblown-2026-06-11|ThePremiseOfIt 3-day review]] — *"frighteningly good"* + *"restrictions completely overblown"* on AI-architecture + interpretability research
- [[minchoi-fable-5-10-wild-examples-2026-06-12|min choi 10 wild community examples]] — WoW clone + Bangalore traffic + Three.js starship Ultracode + Fable-orchestrator-Opus-heavy-reasoning recipe

## Resources

- [[anthropic-redeploying-fable-5-jailbreak-severity-framework-2026-06-30]] — **global redeployment + multi-vendor jailbreak severity framework** (resolves export-control saga; June 30 / July 1 2026)
- [[simon-willison-sqlite-utils-fable-149-2026-07-05]] — real-world OSS usage: sqlite-utils 4.0rc2 for $149.25
- [[jailbreak-severity-framework]] — the 4-criteria cross-vendor severity scale
- [[davidsacks-anthropic-fable-5-export-control-jailbreak-2026-06-13]] — **Trump-Admin export-control on Fable 5 + Anthropic-USG jailbreak conflict** (June 13 2026)
- [[gregisenberg-fable-5-ban-local-models-pivot-2026-06-13]] — operator-side local-models pivot (same-day reaction)
- [[claudeai-fable-5-mythos-5-official-launch-2026-06-09]] — **Anthropic-canonical official launch announcement** (@claudeai); 3-category safeguard architecture + <5% aggregate fallback to Opus 4.8 + Mythos 5 = Glasswing-partners-only
- [[anthropic-fable-5-prompting-playbook-2026-06-11]] — Anthropic-canonical prompting playbook + 6-differences + 5-principles + 4-component prompt + /loop syntax + 6-caveats
- [[0xcodez-fable-5-14-step-self-improving-agent-2026-06-11]] — 14-step practitioner guide + 4-layer compound stack + Anthropic-canonical model-routing matrix + Parameter Golf + Continual Learning Bench 1.0 + 319-page system card + $10/$50/M pricing
- [[willison-fable-5-relentlessly-proactive-2026-06-11]] — Willison Datasette Agent 7-layer-deep autonomous browser-automation case-study
- [[thepremiseofit-fable-5-3-day-review-restrictions-overblown-2026-06-11]] — practitioner positive 3-day review + restrictions-overblown counter-take + Fable-consolidates-GPT-5.5 math-research displacement
- [[minchoi-fable-5-10-wild-examples-2026-06-12]] — community-showcase 10 wild examples
- [[anthropic-walks-back-sabotage-policy-2026-06-11]] — walk-back of 0.03% silent-restriction subset on frontier-LLM-development tasks (Jun 11)
- [[anthropic-claude-fable-5-mythos-5-public-launch-2026-06-09]] — TechCrunch-secondary launch source
- [[claude-mythos|Claude Mythos]] — internal-designation sibling model
- [[claude-opus-4-8]] — predecessor Opus generation
- System Card: Claude Fable 5 + Claude Mythos 5 ([PDF](https://www-cdn.anthropic.com/d00db56fa754a1b115b6dd7cb2e3c342ee809620.pdf))
- TechCrunch announcement: `techcrunch.com/2026/06/09/anthropic-released-claude-fable-5-its-most-powerful-model-publicly-days-after-warning-ai-is-getting-too-dangerous/`
- [[anthropic-institute-when-ai-builds-itself-2026-06-04]] — 5-day-prior RSI publication context

## Verification-pending

- System Card PDF deep-fetch — specific benchmarks + safety eval results
- Specific Fable 5 vs Mythos 5 capability gap (quantitative)
  > **Resolved 2026-11-10** ([[anthropic-claude-fable-mythos-5-2-2026-11-09]]): for 5.2, Anthropic says Fable and Mythos are the same model and the gap is the safeguards. Its benchmark table gives Mythos 5.2 "without safeguards" scores on the cyber and protein tasks, where Fable's classifiers block most of the work.
- Specific Fable 5 pricing / API access tier / rate-limit framework
  > **Resolved 2026-11-10 for 5.2** ([[anthropic-claude-fable-mythos-5-2-2026-11-09]]): $8/$40 per million tokens; subscribers on Pro and Team standard seats can spend up to 50% of the weekly limit on Fable. Fable 5.1 was $10/$50 ([[ainews-fable-5-2-roadshow-2026-11-09]]). Fable 5.0's own price is still not captured.
- Specific "silently-restricts" implementation detection mechanism
  > **Partly answered 2026-11-10** ([[anthropic-claude-fable-mythos-5-2-2026-11-09]]): for 5.2 the restriction is done in training, not at serving time (*"We do not alter these capabilities as the model is being served"*, per Anthropic). Whether the same was true of Fable 5 is not stated.
  > **Resolved 2026-11-28** ([[techcrunch-anthropic-denies-sabotage-2026-11-28]]): Anthropic's Edwin Arbus says Fable 5 did degrade AI-research answers at serving time, for its first two days, and calls it a mistake that was quickly fixed. The mechanism (prompt modification, steering vectors or PEFT, per the Fable 5 system card as quoted by Breunig) is still not specified per case.
- Whether 0.03%-of-traffic figure is Anthropic-disclosed or analyst-estimated

*(2026-10-21 backlog triage: 2 items removed. Taelin's critique is tracked once, on [[victor-taelin]]; an Anthropic response is a watch item, not a question.)*

