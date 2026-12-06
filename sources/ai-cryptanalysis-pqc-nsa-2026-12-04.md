---
title: "AI cryptanalysis week: Anthropic's lattice result, the NSA's ECC advisory, and the industry PQC statement"
type: source
medium: article
url: https://digg.com/tech/dlnnxfau
ingested: 2026-12-04
local_source: "_raw/ai-cryptanalysis-pqc-nsa-2026-12-04.txt"
---

## Summary

One story in several pieces, 2026-11-30 to 12-04. Anthropic disclosed a theoretical quantum attack on the lattice maths behind the NIST post-quantum standards; the NSA then advised an immediate PQC transition and reportedly asked OpenAI and Anthropic to pause cryptography research; nine companies endorsed the migration. Bundled: two Digg write-ups (`dlnnxfau` on the lattice result, `sn0z4883` on the NSA request), Anthropic's joint statement (primary, 2026-12-02), AINews's 12-03 recap, an independent blog post arguing the ECC finding is an NSA rediscovery (`an.dywa.ng/ecc.html`), and Anthropic's 2026-10-16 quantum-circuits research page, which the wiki had missed. **Anthropic's lattice paper itself and the NSA advisory (403) were not read.** Treat everything about what was found as reported, not established.

## Key Claims / Takeaways

- **The lattice result** (Digg citing Reuters, Guardian, Kobeissi): a quantum algorithm against the maths behind ML-KEM and ML-DSA. It needs a quantum computer; independent cryptographers call its cost *"galactic"*. Reuters: not tied to RSA-2048. Cryptographer Nadim Kobeissi said it *"seems to have been entirely discovered by prompting Claude."* AINews relays the reading that it is *"faster in theory but far slower at real key sizes"*.
- **The NSA request** (Digg, NYT as the sole source): the NSA *"asked OpenAI and Anthropic to pause cryptography research and limit further work to a small team coordinating closely with the agency."* FT: breakthroughs at both labs, not Anthropic's published papers, prompted the alert, and *"did not compromise RSA-2048"*. **Single-outlet claim; the brief flags it the same way.**
- **The ECC advisory** (per the blog post, quoting the NSA): *"recent discoveries that impact the security of some cryptographic systems currently in use"*, which the post says means elliptic curves, separate from the lattice result. Cloudflare's CEO told users to *"assume anything that uses RSA or Elliptic Curve cryptography is affected"* and Cloudflare moved its full PQ switch from 2029 to 2027 (AINews). Yehuda Lindell: the weaknesses look classical, and this is *"a work and get moving today scenario"*.
- **The industry statement** (primary): Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI and Oracle *"strongly support the guidance issued by the U.S. government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible."*
- **The rediscovery theory** (one independent author, speculative): the ECC weakness is something the NSA knew *"since 2015 at the latest"* and can no longer keep secret *"due to LLMs having demonstrated the ability to reproduce it"*. Its strongest claim is about secrecy itself: *"there are no maths secrets anymore."* An opinion with circumstantial evidence, not a finding.
- **Background the wiki missed** (Anthropic, 2026-10-16, "Designing more efficient quantum circuits with Claude"): Claude Mythos 5, in a closed loop with an automated checker, beat the best published circuits on eight quantum primitives. For elliptic-curve point addition, after *"working for 53 hours with minimal human input"*, it found a design with *"12% more qubits but 17x fewer gates"* than the smallest prior one, and proved the key step in Lean. It also cut a DQI decoder's gates *"by a factor of 12"*. **Elliptic-curve point addition is the core of Shor-style attacks on ECC**, so this October result is the nearest published primary to the December alarm.

**Why it matters here.** It is the first case in the wiki of a government asking labs to stop a research area because of what the models found, with no statute behind the request. It also bears on [[frontier-ai-governance]]'s disclosure question: who decides when a lab-found weakness goes public.

**Update 2026-12-06 (step 5a).** The labs' joint statement ([[openai-anthropic-joint-crypto-statement-2026-12-05]]) confirms the separation this page draws: weaknesses in *"some of the cryptography that protects the internet"*, NIST's post-quantum standards unaffected, and *"unrelated to Anthropic’s recent papers on lattice cryptography"*. It doesn't name the affected schemes, so the ECC reading is still the blog's inference.

## Pages Updated

- [[frontier-ai-governance]] — the NSA request as an extra-legal pause
- [[anthropic]] — lattice result, quantum circuits
- [[claude-mythos]] — 53-hour circuit-design run
- [[ai-for-science]] — quantum circuit design
