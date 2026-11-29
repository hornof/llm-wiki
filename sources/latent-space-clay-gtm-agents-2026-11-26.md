---
title: "How Clay Builds GTM Agents — Jeff Barg, Head of AI"
type: source
medium: podcast-episode
url: https://latent.space/p/how-clay-builds-gtm-agents-jeff-barg-head-of-ai/
ingested: 2026-11-28
local_source: "_raw/latent-space-clay-gtm-agents-2026-11-26.txt"
---

## Summary

Latent Space interview with Jeff Barg, Head of AI at Clay, the go-to-market data platform. Read from the episode write-up, not the transcript. Clay rebuilt its agent as a coding agent running Clay's CLI. It now serves outside harnesses like Claude Code about as much as its own agent, and is about to replace its model selector with an automatic router.

## Key Claims / Takeaways

- **Outside agents are half the usage** (Latent Space): *"Usage is already split close to 50/50 between Clay’s agent and outside harnesses."*
- **Company** (Latent Space): about 600 people; *"In September, Clay raised $115 million at a $7.1 billion valuation."*
- **Tool loop to coding agent**: the first agent, Sculptor, *"was great at adding columns but terrible at booking ten qualified meetings."* It was rebuilt as a coding agent on the Pi harness running the Clay CLI in a cloud sandbox.
- **Customers hate choosing models** (Latent Space): *"Customers complain when they see Clay’s model selector."* An automatic router is coming; power users keep the selector.
- **Classification is nearly free**: scoring all 40 million companies in Clay's database against a customer profile with a classifier like TypeSafe's Jev would cost *"around $1,500"*.
- **When to post-train** (Barg): the mistake is starting before inference spend makes the savings matter; *"Jeff puts that threshold somewhere between $10 million and $100 million."*
- **No orchestration framework**: Clay runs agents on BullMQ, not Temporal or LangGraph.
- **What doesn't work yet**: reading a long agent trace to find where it went wrong. *"Today’s models tend to flag whichever step took a long time, even when the mistake was somewhere else."*

## Pages Updated

- [[ai-native-organizations]]
