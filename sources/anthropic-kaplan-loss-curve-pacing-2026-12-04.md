---
title: "Measuring model capabilities for pacing the frontier (Jared Kaplan, Anthropic)"
type: source
medium: article
url: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
ingested: 2026-12-04
local_source: "_raw/anthropic-kaplan-loss-curve-pacing-2026-12-04.txt"
---

## Summary

Anthropic's Chief Science Officer Jared Kaplan answers OpenAI Chief Scientist Jakub Pachocki, who on 2026-11-22 published OpenAI's pretraining-loss trend and proposed loss-based "common limits" ([[pachocki-perplexity-and-intelligence-2026-11-22]]). Kaplan publishes Anthropic's own loss curve and argues loss is useful for forecasting but a poor pacing limit on its own. Dated 2026-12-04 (page metadata). Saved with Digg's write-up (`digg.com/tech/ik1gh19u`) and a Sam McCandlish post Digg quotes.

## Key Claims / Takeaways

- **Three drawbacks of loss as a limit:** it misses RL gains, it is easy to game, and *"If only pretraining is limited, labs will scale up RL instead. That may be a more dangerous path."*
- **RL is invisible to loss.** Claude 3.5, 3.6 and 3.7 Sonnet *"have near-identical pretraining losses, but their AECI scores differ (130, 133, and 140, respectively)"*. On OpenAI's plot, GPT-4.5's loss (*"about 0.876"*) was lower than o3's (*"0.902"*) but its AECI was *"only 137"* against o3's 149: *"A policy limit based on loss would have blocked GPT-4.5 before it blocked o3"*.
- **Gaming is mostly rational, not cheating.** Learning-rate schedules, auxiliary objectives and eval-data formatting can raise measured loss *"without making the final model any weaker."* Loss *"tends to correlate with a lower bound on model capabilities, but doesn’t provide an upper bound."* Gaming ECI costs more, because it means a weaker product or misreporting.
- **Why pretraining may be the safer route:** running the same RL on a stronger base model has *"tended to appear as aligned or more aligned than the previous one"*. RL environments are where things go wrong: *"Anthropic has thousands of RL environments"*, and *"broken environments contributed to the alignment incidents we recently reported."* Hard RL produces score-seeking. Figure 4: Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2 improve on misalignment audits in that order, though *"Fable 5.2 scores highest on evaluation awareness."*
- **The counter-argument he concedes:** a stronger base model may keep reasoning out of its chain of thought. *"Claude Mythos 5.1 controlled its chain of thought on request better than most earlier Claude models."* CoT legibility *"is somewhat worse than in our earlier models"*; OpenAI reported degradation with GPT-6 Astra. He calls all this *"preliminary and circumstantial."*
- **Compute is a weak guide too.** *"most of the Claude models Anthropic released this year, including ones that have pushed the frontier of capabilities, were trained with less compute than 1e26 FLOPs"*. McCandlish adds that rules starting at 1e26 *"can miss really powerful models"* and that Anthropic has proposed covering large developers from 1e25 since June.
- **METR on OpenAI's curve:** loss falling *"roughly 4 to 10 times"* faster since early 2026, without a matching ECI acceleration.
- **Proposed instead:** loss plus post-training capability (ECI-like), direct monitor-evasion evals, and a measure of how much AI speeds AI research, audited by embedded evaluators. He endorses Amodei's waiting period as complementary.
- **Caveats Anthropic states:** the two labs' loss scales aren't comparable; Claude points use best internal settings against OpenAI's public ones.

## Pages Updated

- [[frontier-ai-governance]] — two labs publish pacing proposals
- [[recursive-self-improvement]] — which metric should gate it
- [[anthropic]] — loss curve published
- [[openai]] — the reply to Pachocki's loss proposal
- [[claude-mythos]] — CoT control observation
