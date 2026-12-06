---
title: "Daily Brief roundup — 2026-12-05"
type: source
medium: article
ingested: 2026-12-06
local_source: "Daily Briefs/2026-12-05.md"
---

## Summary

Cross-reference index for `Daily Briefs/2026-12-05.md`. Four items are new, and each has its own source page. Most of the rest repeats the 12-04 ingest. The brief's lead story, "Anthropic files S-1", links the 2026-10-26 announcement, not a new filing. No new `_raw` clips arrived since the 12-04 ingest.

## Folded

- **Joint statement: flaws in math, NIST standards unaffected** and **Labs find crypto flaws; migrate by H1 2027** (one story) → [[openai-anthropic-joint-crypto-statement-2026-12-05]]
- **OpenAI lays out limits of alignment measurement** → [[openai-how-we-measure-alignment-2026-12-03]]
- **Dwarkesh: frontier labs should open internal models** → [[dwarkesh-no-internal-external-gap-2026-12-02]]
- **MI6 chief pushes US-China AI crisis hotlines** → [[mi6-metreweli-ai-crisis-hotlines-2026-12-05]]
- **Already ingested:** S-1 ([[anthropic-s1-public-filing-2026-10-26]]; the linked page is dated *"PublishedOct 26, 2026"*), public benefit fund ([[anthropic-public-benefit-fund-2026-10-18]]), Ode ([[latent-space-ode-ai-services-2026-12-04]]), OpenAI at $50B ([[openai-50b-run-rate-stalls-2026-12-04]]), Artificial Analysis v5 and YouTube AI music ([[dailybrief-roundup-2026-12-04]]), Kaplan's loss curve ([[anthropic-kaplan-loss-curve-pacing-2026-12-04]]), Gemini 4 Neon at 100T tokens ([[dailybrief-roundup-2026-12-04]]).

## Folded here

- **AINews 12-04, "Anthropic joins OpenAI and MAI"** (saved as `_raw/ainews-anthropic-pretraining-curve-qwen4-2026-12-04.txt`). The headline recaps Kaplan's curve: *"Anthropic used its own codebase, so you cannot put the two curves on the same scale."* That's already on the Kaplan page. The body is an open-weights week:
  - **Qwen4-35B-A3B** (Alibaba, Apache 2.0): *"35B total and 3B active parameters and a 1M-token native context."* Artificial Analysis counts *"57B parameters in total"* once the n-gram embedding is included, and *"AA scores it 25 on the Intelligence Index"*. That is the best result under 150B total parameters. Locally, *"about 55 tok/s vs 11.5 for Qwen3.8-27B"* on a DGX Spark. Noted on [[qwen]].
  - **MiniMax M4**: *"a 2.74T-total, 66B-active MoE"*. It scores 47 on the AA index, and its weights are closed at launch. Not tracked.
  - **GLM-5.4**: *"The hallucination rate fell from 39% to 12%, largely because the answer rate dropped from 60% to 36%."* Already flagged on [[glm-5-2]]; not folded further.
  - **Amazon Ergo 1.0**: an open-weight model, *"1.1T total parameters, 55B active and 1M context"*. Not folded.
  - **Disclosure gap**: MiniMax, Kimi and Zhipu have stopped reporting total pretraining tokens.
- **China's humanoid-robot consent rules** (Digg): a proposal. Not folded.
- **Microsoft sued over a data center's gas generators** (Vineland residents) and **a predicted Nvidia securities-fraud settlement** (a prediction, not a deal): Digg list only. Not folded.
- **Repos:** eesleyc/research-group-kit, da03/TABLE2LATEX-450K. Not fetched.

## Pages Updated

- [[qwen]] — Qwen4-35B-A3B
