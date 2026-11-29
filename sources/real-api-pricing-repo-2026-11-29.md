---
title: "Fei-Craft/real-api-pricing"
type: source
medium: github-repo
url: https://github.com/Fei-Craft/real-api-pricing
ingested: 2026-11-29
local_source: "_raw/real-api-pricing-repo-2026-11-29.txt"
---

## Summary

An open dataset, site (realapipricing.com) and CLI that converts AI coding subscriptions into an effective price per million tokens and plots it against public leaderboards. About 1,200 stars (1,216 per the GitHub API on 2026-11-29; created 2026-09-05). Read from the README and the real-price table, snapshot 2026-11-25. Its plan names predate Anthropic's 2026-10-30 rename: "Max 5x" is now Max ($100) and "Max 20x" is Ultra ($200).

## Key Claims / Takeaways

- **Method**: *"Real price = monthly fee ÷ tokens you can actually use in a month."* Dollar pools and API prices are converted with one workload, *"97% cache reads, 2.5% fresh input, 0.5% output"*. *"Subscription prices assume you use the whole allowance. Use half of it and your real price doubles."* Every row carries a confidence rating.
- **Claude caveat**: *"Claude Max (9/14+): estimated permanent allowances from 2026-09-14, not current boosted limits."*
- **Opus 5.5, subscription vs API** (table, $/MTok on that workload, monthly tokens in billions):
  - API: *"Claude Opus 5.5 API Pay-as-you-go Claude Opus 5.5 - 0.419 high"*
  - Pro: *"USD 20 Claude Opus 5.5 3.046 0.00657 high"*
  - Max 5x: *"USD 100 Claude Opus 5.5 18.334 0.00545 medium"*, about 77 times cheaper than the API at full use (0.419 ÷ 0.00545, computed here)
  - Max 20x: *"USD 200 Claude Opus 5.5 31.538 0.00634 medium"*
- **Fable 5.2 on Pro**: *"USD 20 Claude Fable 5.2 0.782 0.02558 medium"*; API *"Claude Fable 5.2 API Pay-as-you-go Claude Fable 5.2 - 0.644 high"*.
- **Others**: Neon on Google AI Ultra, *"USD 199.99 Gemini 4 Neon 14.155 0.01413 medium"*; Neon API *"Gemini 4 Neon API Pay-as-you-go Gemini 4 Neon - 0.2955 high"*; *"GPT-6.2 Sol API Pay-as-you-go GPT-6.2 Sol - 0.197 high"*.
- **Leaderboards kept apart**: the official and Artificial Analysis Terminal-Bench 4.0 runs differ, e.g. *"Grok 4.7 xhigh scores 37.58 on the official board and 25.76 here."*

## Pages Updated

- [[anthropic]]
