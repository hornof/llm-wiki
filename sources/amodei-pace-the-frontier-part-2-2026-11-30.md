---
title: "Dario Amodei — We Must Pace the Frontier, Part 2"
type: source
medium: article
url: https://www.darioamodei.com/post/we-must-pace-the-frontier-part-2
ingested: 2026-12-04
local_source: "_raw/amodei-pace-the-frontier-part-2-2026-11-30.txt"
---

## Summary

Amodei's essay of 2026-11-30 (date per Digg, *"In an essay shared on November 30, 2026"*) does two things. It proposes five principles for frontier AI legislation, and it lists voluntary steps Anthropic has already taken toward each. The headline step: **Anthropic delayed pretraining its next model from November to January** for weight security and alignment work. Saved with Digg's write-up (`digg.com/tech/xchcd3k8`, 39 sources incl. Reuters), which matches the essay on every number checked. The essay is a follow-up to his September "We Must Pace the Frontier", which the wiki only knows through the 2026-09-13/15 brief roundups.

## Key Claims / Takeaways

**The five legislative principles**
- **Risk assessments** before training or internal deployment of each frontier model, not only before release, *"since internal models can cause alignment incidents — or be stolen and misused — just as easily as externally released ones."*
- **Mandatory testing and auditing** by government or licensed third parties. The government could *"block both commercial model releases and internal frontier training/deployments"* through a defined administrative process.
- **Embedded evaluators with employee-like access**, required of every frontier company, modelled on bank supervision.
- **A speed limit on full RSI.** A waiting period *"set at perhaps 60 to 90 days initially"* before a significantly more capable model may be used to improve future models' capabilities. Narrow exceptions for safety work (footnote 3).
- **Pacing by capability threshold.** Of the two methods from the September essay, compute limits and blocking models that reach thresholds without matching safety, he is *"currently more enthusiastic about (b)"*. An agency (CAISSI named) would set thresholds.
- **Scope and stance:** frontier companies only. A federal bill should be *"a floor rather than a ceiling"* (states may go further). Regulation must not weaken tort liability. Paired with export controls and anti-distillation. *"no one should trust self-regulation by large tech companies as a complete solution."*

**What Anthropic says it has already done**
- **Pretraining delayed:** *"We therefore delayed the pretraining of our next model by at least six weeks, from November to January"*, mainly for weight security and alignment. Not prompted by an incident: *"This delay was not due to any safety or security incidents or a credible concern that such an incident had occurred"*. Will be extended if progress is unsatisfactory by January. Smaller-scale R&D continues (footnote 8).
- **Release pause:** *"we recently paused the general release of new frontier models (pushing back some model launches) until we can improve our misuse classifiers"*. Also delayed full internal deployment of a frontier model. **Neither model is named.**
- **14-day RSI wait, as an experiment:** *"For the first 14 days after training each model that advances the frontier of capabilities, we will not apply that model to research aimed at improving the capabilities of future AI models"*. Safety work may use it once cleared for internal use.
- **Staff moved:** *"we moved dozens of technical employees, primarily from RL, pretraining, and inference"* to alignment, security, monitoring and safeguards, *"and we are now moving over 100 more."*
- **Security:** restricted compute clusters required for the most sensitive models; *"We have found and fixed over 18,000 security issues in Anthropic’s internal systems."* Replacing third-party dependencies with internally built software.
- **Internal risk assessments** for internal training and deployment, gated by the Responsible Scaling Officer. Footnote 6: *"OpenAI began doing this over the summer."*
- **On OpenAI's yardstick:** *"We applaud the release of a perplexity-based measure by OpenAI as one step towards a capabilities yardstick."*
- **Race context he gives:** US labs *"are rarely more than a few months apart (and rarely more than 6-12 months ahead of Chinese models)."*

**Reading it.** Most steps are labelled *"experiments or individual actions rather than permanent commitments"*. The pretraining delay is the first lab-announced, dated block on a frontier training run in the wiki. The 14-day wait is far below the 60-90 days he proposes for law, and he says so. No outside party verifies any of it yet.

## Pages Updated

- [[frontier-ai-governance]] — new section: two labs publish pacing proposals
- [[recursive-self-improvement]] — the 14-day wait and the 60-90 day proposal
- [[dario-amodei]] — current focus
- [[anthropic]] — pretraining delay, release pause, staff moves
