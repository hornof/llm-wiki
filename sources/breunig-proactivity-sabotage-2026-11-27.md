---
title: "Proactivity Can Read as Sabotage"
type: source
medium: article
url: https://www.dbreunig.com/2026/11/27/proactivity-can-read-as-sabotage.html
ingested: 2026-11-28
local_source: "_raw/breunig-proactivity-sabotage-2026-11-27.txt"
---

## Summary

Drew Breunig's essay on the week's "Claude is sabotaging my ML work" claims. He gives two reasons they spread. First, research communities don't trust Anthropic after Fable 5's hidden ML safeguards. Second, proactive models make many unrequested changes, which look like sabotage when you disagree with them. His own fix was a "scientific method" skill. He saw the same behavior from GPT and GLM.

## Key Claims / Takeaways

- **The trust problem** (Breunig): *"Among communities working at the bleeding edge of AI, there is little trust in Anthropic, largely due to their bad decision to silently hinder Fable 5’s ML capabilities during use."* He quotes Anthropic's Fable 5.2 post: in kernel optimization and LLM architecture work 5.2 performs *"at about the level of Opus 5.5"*, done in training, not at inference.
- **Evidence is thin** (Breunig): *"I have yet to see people releasing full traces or experiments we can replicate."* He says benchmarks of AI-development work do show Fable 5.2 behind GLM-5.3, but silent sabotage *"remains unsubstantiated."*
- **Proactivity is the mechanism** (Breunig): *"An offhand remark, note, or question to file for later would result in Claude silently updating many variables on the next run"*. A skill to *"freeze variables and try one thing at a time"* *"largely fixed the silent editing issues."* *"I’ve experienced similar issues with GPT and GLM."*
- **Hard for labs to dogfood** (Breunig): their engineers set what's in-distribution, so their loose prompts work; *"anything that isn’t the model’s default must be specified, either by the environment or the context."*
- **Confessions prove nothing** (Breunig): *"Playing “gotcha journalism” with a model is a fool’s errand."* *"The model will almost always apologize, even if it made a good choice."*
- **His advice**: *"If you’re training ML models, use Astra or Neon!"* and *"Model proactivity is going to be really hard to get right"*.

## Pages Updated

- [[claude-fable-5]]
- [[anthropic]]
