---
title: "Joint statement from OpenAI and Anthropic on recent advances in cryptography"
type: source
medium: article
url: https://openai.com/index/joint-statement-recent-advances-cryptography
ingested: 2026-12-06
local_source: "_raw/openai-anthropic-joint-crypto-statement-2026-12-05.txt"
---

## Summary

A short statement from both labs, dated 2026-12-05. It confirms what the NSA's 2026-12-02 announcement hinted at: while testing unreleased models, both labs separately found weaknesses in some of the cryptography the internet uses today. It also narrows the 12-04 story in [[ai-cryptanalysis-pqc-nsa-2026-12-04]] in two ways. The weaknesses *"do not affect NIST’s post-quantum standards"*, and they are *"unrelated to Anthropic’s recent papers on lattice cryptography"*. Saved with Digg's write-up (`digg.com/tech/roa18p1t`, 29 sources), which adds nothing beyond the statement.

## Key Claims / Takeaways

- **What was found:** *"while testing unreleased models, researchers at OpenAI and Anthropic separately found weaknesses in some of the cryptography that protects the internet."* The flaws are mathematical and *"have always existed"*. The statement names neither the algorithms nor the models.
- **Scope:** *"These findings do not affect NIST’s post-quantum standards and they aren’t an immediate threat to the public."* The statement doesn't say which pre-quantum schemes are affected. The ECC reading in [[ai-cryptanalysis-pqc-nsa-2026-12-04]] remains reported, not confirmed.
- **Separate from the lattice paper:** the weaknesses *"are also unrelated to Anthropic’s recent papers on lattice cryptography"*. So the NSA advisory and Anthropic's lattice result are two separate stories, not one.
- **Government handling:** both labs reported the weaknesses promptly and have consulted the government *"on what to disclose and when"*. The government referred to the findings in its December 2 announcement.
- **Migration date:** *"OpenAI and Anthropic are aggressively bringing forward the migration of our own systems from several years out to the first half of 2027 with critical systems finishing migration earlier."*
- **Against a research pause:** citing Shafi Goldwasser, *"slowing legitimate research will not prevent adversaries from making similar discoveries."* The labs are also *"not publishing our methods or exact discovery timelines"*. This is their public answer to the reported NSA request to pause cryptography research, though the statement doesn't mention that request.
- **Safeguards:** both are *"increasing safeguards around our commercial and internal models to prevent them from helping to develop new attacks on widely used cryptography."*

**Reading it.** This is the first statement the two labs have published jointly. It moves the open question from "is ML-KEM broken?" (the labs say no) to "which deployed classical schemes are weak, and how badly?", which they won't answer. Everything still rests on the labs' own word.

## Pages Updated

- [[frontier-ai-governance]] — the labs answer the NSA, and the lattice and ECC stories separate
- [[anthropic]] — joint statement and H1 2027 migration
- [[openai]] — joint statement and H1 2027 migration
