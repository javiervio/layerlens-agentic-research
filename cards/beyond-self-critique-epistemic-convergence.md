# Beyond Self-Critique: Epistemic Convergence Control for Multi-Agent Research Verification

- authors_or_org: Chrisantus Eze
- canonical_url: https://arxiv.org/abs/2611.27839v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27839v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0193: Multi-agent scientific claim verification increasingly relies on role-structured LLM debate; when debating agents share a base model, they share latent representations, making self-critique bias structurally inevitable, and static fixed-iteration protocols either halt before evidence stabilizes or waste compute after convergence. The paper's framework adds: an asymmetric role architecture (Advocate, Skeptic, Arbitrator with opposing epistemic directives), producing significantly lower role-embedding similarity than symmetric Multi-Agent Debate (0.852 vs. 0.918, p=5.82e-8) and surfacing more contested claims (22.0% vs. 15.4%); a Belief-Delta convergence criterion, an evidence-grounded stopping rule eliminating over-iteration (0.0% vs. 62.5% for a fixed-3-round baseline) while cutting LLM calls 2.4x; and claim-to-literature anchoring audited by an independent NLI classifier, reaching a 21.7% hallucination rate (comparable to 25.9% for a Self-Refine critic, p=0.61) with auditable evidence grounding. Across 200 runs on 40 research hypotheses with DeepSeek-R1-32B.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; single base model (DeepSeek-R1-32B) for the debating roles; 40 research hypotheses is a specific, bounded test set.
  - relationship to existing claims: Directly reinforces T-05 (same-family judge bias: role-embedding similarity as a measurable proxy for the self-critique bias T-05 already names) and T-08 (multi-agent integrity: an evidence-grounded stopping rule and literature-anchoring are both structural countermeasures to failure modes this thesis tracks). A concrete, quantified demonstration that same-model-family debate roles genuinely share representations (not just behaviorally correlate), strengthening the mechanistic case behind I-0005's same-family-flag hypothesis.

## LayerLens relevance
- open question(s) touched: #2
- general: Strengthens T-05/I-0005: a measurable mechanism (role-embedding similarity) for exactly the same-family-bias phenomenon this knowledge base has tracked since C-0002, applied to multi-agent debate rather than single-judge scoring.
