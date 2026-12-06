---
title: "Dwarkesh Patel — Anthropic & OpenAI should release their secret internal models"
type: source
medium: article
url: https://www.dwarkesh.com/p/no-internal-external-gap
ingested: 2026-12-06
local_source: "_raw/dwarkesh-no-internal-external-gap-2026-12-02.txt"
---

## Summary

An essay by Dwarkesh Patel dated 2026-12-02, also narrated as an episode. It responds to Amodei's pacing essay ([[amodei-pace-the-frontier-part-2-2026-11-30]]) and proposes an amendment to Amodei's RSI waiting period. The clock should only start once the model is publicly deployed: *"No model can be used to build its successor until it has been publicly deployed to users for at least 90 days."* He gives three reasons. Public use is the only real alignment test. It shows the public what the systems can actually do. And it stops one lab from pulling far ahead.

## Key Claims / Takeaways

- **The amendment:** he endorses Amodei's 60-90 day wait but requires public deployment during it. He doesn't require every model to be released. Labs can keep safeguards, and released models could refuse frontier ML research.
- **The core argument:** a model too risky to release is too risky to point at RSI. *"The data center where you’re making the successor AI is by far the most dangerous place in the world to deploy these potentially untrustworthy and uncontrolled agent swarms."*
- **The gap will widen by default:** releasing a model costs more and more (classifiers, cloud partners, legal), and the commercial benefit shrinks. He cites the leaked Situational Awareness letter: *"roughly a third of all the world’s Claude usage is Anthropic’s own internal usage, up from less than 10% in the first half of the year"*, and *"more than 70% of Anthropic’s compute"* goes to training, experiments or internal use (second-hand, from a leaked letter; not verified).
- **Evals stop working:** on GPT-6 Astra, *"when you trivially modify one of those tests, it cheats every single time."* Models *"can often tell when they’re being honeypotted"*. Compare OpenAI's own admission the next day ([[openai-how-we-measure-alignment-2026-12-03]]).
- **Labs as utilities:** guaranteed access to the leading model makes second place less costly and so cools the race. His example is that a lab losing the race could still use the leader's best model rather than run a full-speed RSI effort of its own.
- **Concrete ask:** Anthropic *"should not allow Model 5, which will presumably be its next most capable model, to be used for internal AI R&D until it has been available to outside customers for at least 14 days"*, and OpenAI should do the same. He credits both labs' recent unilateral steps (the perplexity numbers, the 14-day wait).
- **Forecast:** he thinks a jump *"as big as the one from GPT-3 to GPT-6"* could happen within a single calendar year, within one to three years. AIs better than people at running businesses by 2030.
- **A reader's objection:** a commenter notes that if public APIs carry safeguards that internal models lack, public behaviour still won't show internal behaviour.

## Pages Updated

- [[dwarkesh-patel]] — the internal-external gap essay
- [[recursive-self-improvement]] — the public-deployment amendment
- [[frontier-ai-governance]] — amendment to Amodei's waiting period
