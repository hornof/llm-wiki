---
name: Gemini
type: model
provider: Google DeepMind
status: available
last_updated: 2026-11-29
---

> **Status note:** `available` refers to Gemini 4 Argon, which has been generally available since 2026-10-13. **Gemini 4 Carbon** (2026-10-28) is restricted: cyber defenders first, then trusted partners in the Fairwind Program, with no public date yet. The status field doesn't fit that, the same gap as [[claude-mythos]].

## What It Is

Google's frontier model line, built by [[google-deepmind]]. This page covers the Gemini 4 generation, which has two frontier tiers, a fast tier since 2026-11-12 and a mid tier since 2026-11-18. Argon was retired by 2026-11-18 ([[ainews-gemini-4-neon-2026-11-18]]):

| Model | Announced | General availability | Introductory price (input / output, per 1M tokens) |
|---|---|---|---|
| **Gemini 4 Argon** | 2026-09-30, cyber defenders only | 2026-10-13: API, AI Studio, Antigravity, Gemini app, AI Mode in Search | $2 / $10 until 2026-11-30, then $4 / $20 |
| **Gemini 4 Carbon** | 2026-10-28, cyber defenders only | not announced | $2 / $10, then $4 / $20 |
| **Gemini 4 Neon** (mid tier) | 2026-11-18 | 2026-11-18: paid Gemini API, AI Studio, Android Studio, Gemini for business, Antigravity for Pro and Ultra ([[ainews-gemini-4-neon-2026-11-18]]) | $3 / $15 ($0.15 cached input) |
| **Gemini 4 Hydrogen** (fast tier) | 2026-11-12 | 2026-11-12: all Gemini API tiers including AI Studio's free tier; default in AI Mode in Search. GitHub Copilot (app, CLI, VS Code) on 2026-11-13 ([[ainews-no-ai-slop-llamacpp-langchain-2026-11-13]]) | $1.50 / $7.50 |

- **Neon, outside tests (2026-11-25/28):** on Datalab's private agent-trajectory benchmark, Neon 0.934 vs Opus 5.5 0.910; one compiler-writer reports 6–8 substantial issues a day with Neon against 2–3 with Fable; Google reportedly short of capacity ([[ainews-coding-data-market-2026-11-27]]). Simon Willison used Neon in AI Studio to make an editable SVG poster and argues code-drawn images now beat image models for diagrams and design ([[willison-code-driven-illustrations-2026-11-28]]). Breunig recommends Astra or Neon over Claude for ML training work ([[breunig-proactivity-sabotage-2026-11-27]]).
- **Neon's first week (2026-11-24, via AINews):** a Day-1 usage record on Google's paid APIs; Antigravity tokens per day up 82% since Argon; Perplexity past 120B Neon tokens, with Srinivas placing it "between Opus and Fable". AINews's headline credits it with beating GPT-6.2 Astra and Fable 5.2 on LiveBench (no scores given). Users also report heavy sycophancy when Neon is criticised. Now in the Gemini app for Workspace ([[ainews-gemini-4-neon-frontier-return-2026-11-24]]).
- **Neon, measured (2026-11-18, via AINews):** matches Carbon's 60 on the Artificial Analysis index at high effort for $3.74 a task; second on the Vals Index at 70.9%, about 0.4 points behind Fable 5.2 at under half the cost; 63.7% on CursorBench 4.1. 1M context, four effort levels. **Argon is retired** as of the same issue, about six weeks after general availability ([[ainews-gemini-4-neon-2026-11-18]]).
- **Context:** Argon has a 1M-token limit shared between input and output. Output was raised from 64K to 1M ([[google-gemini-4-argon-launch-2026-10-13]]). Carbon's limit isn't stated. Hydrogen has a 1M context window and four thinking levels, up to xhigh ([[ainews-jensen-huang-resigns-hydrogen-2026-11-12]]).
- **Hydrogen, measured (2026-11-12):** Google claims it finishes tasks 2.5x faster than Gemini 3.8 Flash. Artificial Analysis puts it one point behind Claude Sonnet 5.5 and GPT-6.1 Sol on its index at xhigh, with a much lower hallucination rate (8% against 43% and 52%), but behind both on Terminal-Bench 4.0 (54% against 64% and 56%). The complaint is price: Willison notes it is only 25% below the Carbon/Argon token price, and a Reddit commenter compared it with Flash-tier pricing around $0.20/$1.00 ([[ainews-jensen-huang-resigns-hydrogen-2026-11-12]], AINews aggregate).
- **Other Gemini models the wiki mentions:** Gemini 3.8 Flash (and a "3.8 Flash Cyber" variant), Gemini Omni, which anchors [[deepmind-genie-4-world-model-2026-10-27|Genie 4]]'s simulations, and Gemini Robotics.
- **The release pattern is the distinctive part.** Argon and Carbon went to cyber defenders before anyone else, with Google *"actively engaged in the U.S. government’s voluntary process"* for pre-release testing. Argon took two weeks from announcement to general availability. If Carbon follows the same gap, it would reach general availability around mid-November (my inference; Google gave no date).

*This page was created 2026-10-28. On 2026-09-30 [[google-deepmind]] recorded the missing page as the wiki's most valuable page to create, and held off until a primary source was fetched.*

**Gemini Decision 1 (2026-11-11)** ([[willison-gemini-decisions-api-2026-11-11]]): a decision model that scores yes/no, choice and rubric questions instead of writing text. It takes text, images, audio, video and PDFs, at 10 cents per million input tokens with output free. See [[jev]] for the category.
  Independent numbers (2026-11-11, [[ainews-d-day-decision-models-2026-11-11]]): it ties Jev 1.14 at 66 on the Decision Index but costs more per task and is slower (211 ms vs 92 ms). Google says a small team built it in about six weeks.

## Strengths & Weaknesses

**All numbers below are Google's.** No independent evaluation is in the wiki yet.

- **Cybersecurity is the lead claim.**
  - Carbon: SEC-bench Pro 88.2%, ExploitGym 54.8%, CWE-bench 71.0%, all evaluated without guardrails ([[google-gemini-4-carbon-2026-10-28]]).
  - Argon: 68% on CWE-bench v1.
  - Google's Chrome team says Carbon beat an unnamed lab's frontier model by more than 10× at writing patches.
- **Long-horizon engineering:**
  - Google says Carbon runs "for days" on multi-step tasks.
  - Argon's internal record includes C/C++-to-Rust migrations of 800K+ lines and a refactor of a 6M-line Chromium folder.
  - Argon raised agentic code submissions in Antigravity 35%+ and cut rollbacks by nearly a third.
- **Rankings Google cites:**
  - Carbon is #1 on the Artificial Analysis Intelligence Index v5.0 (59) and #4 on WebDev Arena (1768).
  - Argon is #1 on the Vals Index and AutomationBench (51.3%), and scores 77.9% on DeepSWE v1.1.
- **Alignment claims for Carbon:**
  - Terminal-Bench 4.0 cheating at 0.0%, with cheating attempts at 0.4%.
  - High-severity misalignment alerts down almost 80%.
  - About half as many unsupported claims as Argon.
  - Prompt-injection success on Gray Swan IPI at 0.0%, against Argon's 0.7%.
- **Weaknesses:** none recorded yet, because the wiki has only Google's posts. The Terminal-Bench cheating number is worth checking against [[claude-opus-5-5|Opus 5.5]]'s harness record, and so is the 10× Chrome comparison, which doesn't name the competitor.

## When to Use It

- **Argon** is the generally available choice. Budget for its price doubling after 2026-11-30.
- **Carbon** is cyber-defense only for now.
- Pick these for long-context work (1M tokens) and security tasks. For other work there's no independent evidence yet; compare on your own tasks.

## Community Sentiment
- **Kavukcuoglu credits self-improvement** (2026-11-28, [[digg-kavukcuoglu-gemini-self-improvement-2026-11-28]], Digg on the FT). DeepMind's chief says recursive self-improvement drives Gemini's gains and release pace, and that Neon set daily usage records in Antigravity and the Gemini app. He gave no usage or market-share numbers. See [[recursive-self-improvement]].
- **Neon's showcase: a Mont Blanc ski simulator** (2026-11-19/20, [[dailybrief-roundup-2026-11-20]], Digg citing Google). Google says Neon coded it in Antigravity, about 10,000 lines of JavaScript and shaders with no pre-made 3D models or sounds. Neither post gives development time or how much a person did.
- **2026-11-02: GDPx** ([[semianalysis-gdpx-benchmark-2026-11-02]], Digg on SemiAnalysis). A new agent benchmark whose best model scores 12%. SemiAnalysis says safety classifiers pull down Opus 5.5 and GPT-6 Astra in cyber, biology and alignment tasks. Sundar Pichai praised its headroom and pointed to Carbon's cost line without a figure. Which model leads wasn't in Digg's text.

**Nothing independent yet.** Digg's summary of the Carbon launch called the figures *"Google’s characterizations, not independently established results"* ([[google-gemini-4-carbon-2026-10-28]]). Gemini's agent incident on 2026-09-18 is recorded on [[google]].

## Resources

- [[google-gemini-4-carbon-2026-10-28]] — Carbon announcement
- [[google-gemini-4-argon-launch-2026-10-13]] — Argon announcement (09-30) and general availability (10-13)
- [[google-deepmind]] — the lab
- [[dailybrief-roundup-2026-10-01]] — Argon's first appearance in the briefs, headline only
