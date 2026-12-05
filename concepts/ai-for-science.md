---
name: AI for Science
type: concept
maturity: active-research
last_updated: 2026-12-04
---

## Definition
The application of AI systems — particularly deep learning and reinforcement learning — to accelerate or transform scientific discovery. Distinct from general AI applications: the target is generating genuinely new scientific knowledge, not automating existing tasks.

Hassabis frames it as the "meta" approach to his mission: "build the ultimate tool and then come back when that was ready and use it to make breakthroughs in science — things like AlphaFold." — [[hassabis-deepmind-alphafold-agi]]

## Why It Matters
Hassabis's thesis is that AI is uniquely well-suited to scientific domains with high-dimensional, emergent, or data-rich systems where:
- Traditional mathematics lacks expressive power (e.g., biology, complex physical systems)
- Human analysis is bottlenecked by volume of weak signals and correlations
- Control experiments are impossible or unethical in the real world (e.g., economics)

"Machine learning is the perfect description language for biology in the same way maths is for physics." — [[hassabis-deepmind-alphafold-agi]]

## Current State
Google DeepMind is the most prominent institution pursuing AI for science at scale. Key projects:

| Project | Domain | Status |
|---|---|---|
| [[alphafold]] | Structural biology / protein folding | Shipped; Nobel Prize 2024 |
| [[isomorphic-labs]] | Drug discovery / compound design | Active spin-out |
| WeatherNext | Meteorology / climate simulation | Described as most accurate available |
| Virtual cell | Cell biology simulation | In development |

A second pattern emerged in May 2026: [[vibe-physics]], where frontier LLMs (GPT-5.x) are used in iterative dialogue to *derive novel theoretical results*. [[alex-lupsasca]] (OpenAI Science) documented GPT-5.2 deriving novel gluon-amplitude and graviton results that had stumped expert humans for over a year. This is a categorically different mode than AlphaFold-style application: model produces *frontier theoretical conjectures*, not interpolation on a well-defined problem. — [[latent-space-lupsasca-vibe-physics-2026-05]]

**AI-assisted cryptanalysis as a research *methodology* (2026-07-28/30)** ([[dailybrief-roundup-2026-07-30]], via [[simon-willison|Willison]]): Anthropic researchers prompted **Claude to discover mathematical weaknesses** in the post-quantum signature scheme **HAWK** and in **weakened AES variants**, then **published the prompts**. The load-bearing signal is *methodological, not the flaws themselves* (**practical impact ≈ zero** — real-world crypto isn't broken): it demonstrates a new mode of **AI-as-research-accelerant** — prompt-engineering a model to hunt for attack surfaces in a formal domain, with the prompt chain as the reproducible artifact. Extends the vibe-physics pattern (novel research-grade findings) from theoretical physics to **cryptanalysis/security**; a datapoint for Jack Clark's *"automation reaching too-hard-to-automate work"* thread ([[jack-clark]]).

## An autonomous lab finds a reaction, and a lab's maths finds a cipher weakness (2026-11-30 / 12-04)

**Chemistry:** Gemini 4 Argon with Molecule.one's Maria platform proposed a skeletal-editing reaction, planned 384 experiments and analysed the results in a robotic lab, from idea to a commercially relevant result in a month ([[techcrunch-molecule-one-gemini-alien-science-2026-11-30]]). Humans found the ingredient incompatibility both they and the AI missed, and the team reports hallucinated citations. One result; the second one is what to watch.

**Cryptanalysis:** Anthropic disclosed a theoretical quantum attack on the lattice maths behind the NIST post-quantum standards, reportedly found by prompting Claude, and the NSA advised an immediate PQC transition ([[ai-cryptanalysis-pqc-nsa-2026-12-04]]). The nearest published primary is Anthropic's October quantum-circuits page: Claude Mythos 5, in a closed loop with an automated checker, cut gate counts on elliptic-curve point addition, the core of quantum attacks on ECC. **It is the same pattern as the Lean-checked results below — a model searching against a checker — and the first one with a direct security consequence.**

## Lean-checked quantum circuits, and GPT-6 designs proteins (2026-11-24)

Two results that check AI output against something outside the model. DeepMind's Gemini 4 agent teams made known quantum algorithms 2.5× to 290× cheaper and proved each change correct in Lean, because circuits that size can't be run to test them ([[deepmind-quantum-algorithms-lean-2026-11-24]]); the circuits still exceed what early error-corrected machines will offer. OpenAI's GPT-6 models designed proteins using only reasoning and code, and lab tests found binders for all five targets: 35 of 322 minibinders bound, below RFdiffusion's published hit rate, and specialized models still picked the candidates ([[openai-gpt-6-protein-design-2026-11-24]]).

## A Riemann proof that checks out and that no one has explained yet (2026-11-20/21)

Levent Alpöge, a mathematician at Anthropic, posted a Lean proof of the Riemann hypothesis that he found working with Claude. Lean users including MIT's Andrew Sutherland report that it compiles, so the proof checker accepts it; what's missing is a human account of why it works, which Alpöge has committed to write. The same day Ravi Vakil posted a human-only proof of the generalized Riemann hypothesis by Alessandro Masullo, which isn't in Lean and so can't be checked the same way yet ([[alpoge-riemann-claude-lean-2026-11-20]], TechCrunch; the essay and Zulip thread weren't read). It's the black-hole and Goemans pattern below at the largest scale yet: the machine supplies the proof and a checker supplies the confidence, and understanding comes last. Alpöge and Tristan Buckmaster also released a Lean formalization of a finite-time blow-up result for Navier-Stokes.

**Certified 2026-11-21.** A day later the Lean and Mathlib communities certified that the statement is Mathlib's Riemann hypothesis and that the proof is correct. The library is 17 million lines and was checked by several independent proof checkers, two of which are themselves formally proved unable to accept a false proof. Its five theorems also cover every Dirichlet L-function, which is part of the generalized hypothesis ([[lean-community-rh-verification-2026-11-21]]). Alpöge released only Lean, calling a written version an *"unreadable travesty"* for now, and says he will work on explaining it. So the result is settled and the understanding isn't yet, which is the reverse of how mathematics usually goes.

## Answers without explanations — black holes and the Goemans counterexample (2026-11-17/19)

Two results from the same week show where the checking sits. Anthropic says Claude agents, running about six weeks on 22 candidate problems, settled whether the Hawking-Page transition stays abrupt where spacetime has no definite shape, and found the exact limit of the simplest modular bootstrap ceiling. Both were checked in Lean, and a physicist checked every main result ([[anthropic-claude-black-hole-physics-2026-11-17]]). That is Anthropic's account; the preprints weren't read here. Separately, four researchers took the seven-vertex counterexample to Goemans's unsplittable-flow conjecture that Dmitry Rybin found with ChatGPT, and worked out why it works, which the chat never said. Given their theory, ChatGPT then found counterexamples from 93 other starting shapes ([[goemans-counterexample-anatomy-2026-09-04]]). In both cases the model found the answer and people, or a proof checker, supplied the confidence.

## Reading an archive, then checking it formally — Gödel's workbooks (2026-11-13)

Jan von Plato's team had read Gödel's 1940s workbooks at about a page a week since 2017. In September he gave Claude his transcriptions plus his own books on Gödel; within days it produced a 650-page explanation and a list of 663 theorems. Coq verified about 400 as stated, about 200 after repair, and found about 50 false ([[godel-notebooks-claude-guardian-2026-11-13]]). The model's contribution was reading the whole corpus at once; the transcription, the context and the verification stayed with the human and the proof assistant. The open point is Hamkins's: how much of a reconstructed proof is Gödel's and how much is Claude's.

## Agents that hand the arithmetic to checked tools (2026-11-05)

Two releases the same day share a design: the model plans and searches, and something deterministic checks the result.

- **Drug design.** DeepMind's Cheminformatics Skills for [[antigravity]] let an agent pull compounds from papers, run matched molecular pair analysis, train potency models and propose new molecules with synthesis routes ([[deepmind-antigravity-cheminformatics-2026-11-05]]). RDKit does every calculation, because a single wrong atom describes a different compound. DeepMind says one design iteration drops from days to about an hour. No compound has been made or tested.
- **Mathematics.** Axiom Math's agents formalized the Stacks Project, about 7,654 pages of algebraic geometry, into roughly 16 million lines of Lean that a proof checker accepts ([[axiom-stacks-project-formalized-2026-11-05]]). The pitch is against a flood of unchecked AI math: OpenAI alone released 719 manuscripts claiming solutions last month. A Lean proof still has to state the right theorem, and the article doesn't say how that was checked.

## The gap in the dominant formulation — intrinsically disordered proteins (2026-09-30)

[[alphafold|AlphaFold]] and its successors predict **a** structure. **Intrinsically disordered proteins do not have one**, and they are a large and largely undrugged fraction of the proteome. **Topos Bio** ([[topos-bio-redefining-druggable-space-2026-09-30]]) is building for that gap: modelling a protein's **conformational ensemble** — *"the collection of structures it can adopt"* — rather than its fold, plus small-molecule binding **inside the same framework**.

Their framing of what a drug does is the useful sentence: *"since protein shape gives rise to function, drug design can be thought of as **reshaping the landscape of shapes accessible to the protein**."* Their one novelty claim is self-hedged — *"to our knowledge, this is the first generative model that produces ensembles of disordered proteins bound to small molecules."*

**Recorded for the shape of the bet, not the company.** Seed-stage ($10.5M, Axios, 2026-01), one surface, **no `companies/` page created**. **Nothing on the page is evidence** — no benchmark, no molecular-dynamics baseline, no validated binder. What makes it worth a line here is that **the row above this one in the table treats structure prediction as solved**, and the fraction of the proteome where the formulation itself doesn't apply is exactly where the remaining commercial and scientific room is.

### The pharma-side structure is the more interesting item

Topos joined **Eli Lilly's TuneLab** (2026-06-30): federated access to models trained on *"decades of Eli Lilly proprietary ADMET data"*, **while contributing its own data to train them further**.

**An incumbent operating a federated platform where seed-stage startups both consume and feed its proprietary-data models is a structure the wiki has not recorded anywhere.** It answers the [[company-brain|proprietary-data-as-moat]] question by **pooling rather than hoarding** — the data stays the moat, but access is traded for more data. **Whether regulated-industry incumbents elsewhere copy that shape is a better question than anything about this particular startup**, and it is the thing to watch. *(Per Topos's own site; TuneLab's terms, participant list and what "federated" means operationally are all uncaptured.)*

**Context, same week**: [[anthropic|Anthropic's]] AI-discovered enzyme system, DeepMind's **SynthID Bio** protein watermarking ([[frontier-ai-governance]]), and the [[fda-accelerated-ai-pathway-pilot-2026-05-26|FDA AI-evidence pathway]]. **Tooling, provenance and a regulatory route are accumulating around generative biology at roughly the same time** — which is the pattern, rather than any single entrant.

## Two 2026-10-14 items

- **Dyna-2 — general-purpose physical agents with hour-long autonomy, via World Action Models** ([[dailybrief-roundup-2026-10-14]], Jason Ma of Dyna Robotics on Latent Space). **Recorded as a pointer; episode not fetched.** The brief names the right constraint: *"the shift from 'can it do the task' to **'can it do it unsupervised for real wall-clock time'** is the actual hard problem."* **That is the same metric OpenAI published at DevDay** (8–16-hour tasks at zero interventions, 10% → 35% between January and July) — **and the robotics version is harder won, because a failed hour costs a damaged part rather than a reverted commit.** See [[loop-engineering]].
- **Leash Bio — "Lab-in-the-Loop at Compute Speed," a DEL workflow** ([[dailybrief-roundup-2026-10-14]]). **DNA-encoded library screening with a model in the loop is the closed-loop version of what this page mostly records as one-directional** — [[anthropic|Anthropic's]] enzyme discovery and [[topos-bio-redefining-druggable-space-2026-09-30|Topos's]] ensembles both end at a prediction. ***"Lab-in-the-loop"* means the wet-lab result feeds the next round**, which is the accretion structure [[loop-engineering]] identifies as what makes a system compound. **Nothing captured beyond the title**; no cycle time, hit rate or scale. **Fetch item** — a measured biology loop would be the strongest evidence on this page.

## Physical AI is where the capital went — ~$48B in ten months (2026-10-11)

**Robotics and physical AI companies raised roughly $48B in 2026 through October** ([[dailybrief-roundup-2026-10-11]], Digg).

**The brief's framing is the part worth keeping, and it is a claim about where advantage sits:**

> *"**Training-data infrastructure (robot gyms, factory recordings) is now the constraint, not model access.**"*

**That is the same structural claim this page records for biology, arrived at independently in a different domain.** [[topos-bio-redefining-druggable-space-2026-09-30|Topos Bio]] matters because conformational ensembles are data nobody has; **Eli Lilly's TuneLab matters because decades of ADMET data are the asset being traded.** Robot gyms and factory recordings are the same shape — **proprietary physical-world data as the scarce input, with the model freely available.**

**It also reframes two items the wiki recorded separately.** [[world-labs|AMD's $8.2B for World Labs]] and the [[dailybrief-roundup-2026-10-11|Standard Bots]] account of *"learning factory tasks from demonstrations with real-world correction loops"* are both bets on this constraint rather than on model capability — **and $48B says they are not outliers.**

**Treat the figure as directional.** It is a Digg summary of a report, with **no source, no definition of "physical AI," and no breakdown** — a category that can include humanoid robotics, industrial automation, autonomous vehicles and chip-adjacent hardware will produce whatever total the definition allows. *(No primary; the wiki has one number and the framing around it.)*

## Late November 2026: two labs prove the same theorem, and history joins in

- **VP ≠ VNP, from Anthropic and OpenAI** (2026-11-24, [[ainews-gemini-4-neon-frontier-return-2026-11-24]]). An Anthropic GitHub repo reportedly holds a proof by an internal Claude research model that VP ≠ VNP, Valiant's algebraic analogue of P vs NP; OpenAI posted its own proof, dated November 6. Neither lab named a model or announced it. It does not settle P vs NP.
- **OpenAI: the matrix-multiplication exponent is 9/4** (2026-11-24/25, [[dailybrief-roundup-2026-11-25]]). A preprint claims a matching lower bound for formal arithmetic circuits, with a Lean formalization for division-free circuits. No independent validation yet, and it says nothing about GPU speed.
- **Outside verifiable domains: a history find** (2026-11-24, [[willison-astra-historical-mystery-2026-11-24]]). GPT-6.2 Astra identified the artist of an anonymous 1808 sketchbook at Yale in 22 minutes and predicted which archive would confirm it. Mark Humphries expects historians' "crisis of confidence" next year to be milder than mathematicians'.
- **Undisclosed cryptography results?** (2026-11-28, [[dailybrief-roundup-2026-11-28]], Guardian via Digg). Aaronson says he is virtually certain labs hold major unannounced cryptography findings, which could mean a new attack or a proof that none exists. No lab has announced anything, and he says the claimed proofs still need human checking.
- **A public board for agent-proved open problems, and its first lesson** (2026-11-29, [[digg-left-to-solve-lean-proofs-2026-11-29]], Digg). Left to Solve lets anyone point an AI agent at open math problems and submit Lean proofs. A proof the checker accepts isn't counted as solving the problem until reviewers confirm the Lean statement matches the original question. According to a MathVis walkthrough, three of the first five problems shown as solved already had known answers, and one Lean statement was easier than the original. Lean checks the proof, not whether the right question was asked or whether the result is new.
- **Scott Aaronson** on complexity theory: not one-off results but "a whole new continent of mathematical truth" ([[dailybrief-roundup-2026-11-25]]).

## Simulations as New Science
Hassabis argues AI-powered simulations could unlock entirely new sciences for emergent-system domains (economics, social science) by enabling repeatable controlled experiments that are impossible in the real world. Economics, for example, can't run "interest rates +0.5%" a thousand times; accurate simulators could change this.

A further possibility: extract explicit equations from learned simulators — potentially discovering new physical laws from implicit models. Analogous to Maxwell's equations emerging from careful empirical observation, but accelerated and applied to complex systems.

## Relationship to World Models
AI-for-science simulations (weather, virtual cell, economics) are closely related to [[world-models]] in the ML sense — the goal is the same: build accurate internal models of complex systems. But the emphasis is on scientific utility over general intelligence.

## Key People
- [[demis-hassabis]] — founding philosophy; calls this his "personal passion"
- [[pushmeet-kohli]] — head of Google DeepMind's AI for Science group
- [[alex-lupsasca]] — OpenAI Science team; coined and demonstrated [[vibe-physics]] (May 2026)

## Resources
- [[hassabis-deepmind-alphafold-agi]] — primary source; Hassabis's detailed framing
- [[google-deepmind]] — institution building this out
- [[alphafold]] — flagship success case
- [[world-models]] — related architectural concept
- [[vibe-physics]] — second-pattern derivation-mode AI-for-science from OpenAI Science (May 2026)
- [[latent-space-lupsasca-vibe-physics-2026-05]] — Lupsasca primary source documenting vibe physics
- [[deepmind-co-scientist-aging-reversal-2026-05-19]] — DeepMind Co-Scientist identifies genetic leads to reverse cellular aging in human cells; promising-but-not-validated; functional-biology counterpart to [[alphafold]] structural-biology (May 2026)
- [[topos-bio-redefining-druggable-space-2026-09-30]] — Topos Bio; conformational-ensemble modelling for intrinsically disordered proteins; Eli Lilly TuneLab federated-data membership (Sept 2026)
- [[isomorphic-labs-series-b-2026-05-16]] — Isomorphic Labs $2.1B Series B; IsoDDE drug-design engine; pairs with Co-Scientist as DeepMind applied-AI-for-science commercial-and-research portfolio (May 2026)
- [[deepmind-llm-lean-erdos-oeis-2026-05-25]] — DeepMind LLM-Lean agent loop resolves 9 open Erdős problems + 44 OEIS conjectures via Lean-validator-in-the-loop; formal-math proof generation as third applied AI-for-science domain alongside structural biology (AlphaFold) and functional biology (Co-Scientist); few-hundred-dollars-per-proof economics (May 25 2026)
- [[openai-disproves-discrete-geometry-conjecture-2026-05-21]] — OpenAI GPT-next disproves Erdős planar unit distance problem for <$1K compute; counterexample-finding methodology complement to DeepMind's proof-generation methodology (May 2026)
- [[fda-accelerated-ai-pathway-pilot-2026-05-26]] — FDA 2026 Accelerated AI Pathway Pilot for AI-generated evidence in drug submissions; first regulatory framework legitimizing AI-evidence-as-data not just AI-as-tool; regulatory-infrastructure unlock for the IsoDDE / Co-Scientist / LLM-Lean pharma applied stack (May 26 2026)
- [[dailybrief-roundup-2026-05-26]] — LLM-AutoSciLab closed-loop active-experimentation + Bérczi-Fehér AlphaEvolve-+-GPT-5.5-Pro geometry-conjecture-generation; three same-month frontier-lab loop-closing AI-for-science tools (May 26 2026)
- [[dailybrief-roundup-2026-05-27]] — **AirCast-SR** kilometer-scale atmospheric super-resolution foundation model (latent consistency diffusion; climate/agriculture/disaster-management applied-AI signal) + **ESMFold2** (Alex Rives) claims to beat [[alphafold|AlphaFold3]] on protein-protein interaction benchmarks with lab-validated binders targeting five therapeutic proteins (first competitor signal vs AlphaFold3; verification-pending on benchmark specifics) (May 27 2026)
