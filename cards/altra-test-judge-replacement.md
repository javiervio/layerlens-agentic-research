# AltRA-Test: An Alternative Annotator Test for LLM Judges Without Shared Annotators

- authors_or_org: unknown (discovery-inbox HF Daily Papers entry)
- canonical_url: https://arxiv.org/abs/2611.26073
- discovered_url: inbox/discovery/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.26073
- version: v1
- published_at: date unknown
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the discovery inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0192: The Alternative Annotator Test (Alt-Test) supports deciding when an LLM judge can statistically justify replacing human annotators, but requires all items to be annotated by the same annotators — unrealistic in many large-scale settings where items are annotated by different subsets. AltRA-Test removes that requirement via a bootstrap that resamples items, draws k human annotations per item, and substitutes one with an LLM annotation, producing paired all-human and mixed human-LLM panels; replacement is supported when the mixed panel's inter-annotator agreement is statistically non-inferior to the all-human panel's. The authors prove AltRA-Test is a consistent test of asymptotic level alpha, then evaluate it via simulation and real-world experiments (18 LLMs, 5 prompting techniques, 20 datasets across text/image/audio/video): about 100 items often suffice; in simulations (where the ground truth of whether the LLM is better/worse than the humans is known) AltRA-Test makes more correct replacement decisions than existing baselines; in real-world experiments, LLMs pass the test in about half of setups, depending mainly on the task.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; a statistical-test proposal validated via simulation plus real experiments, not a production deployment; "depending mainly on the task" is not broken down further in the abstract.
  - relationship to existing claims: A rigorous, generalizable statistical answer to a question T-05 and I-0005/I-0010 have mostly approached via case-by-case bias studies: *when* is replacing a human annotator with an LLM judge statistically justified, in the realistic case where annotators are not fully shared across items. Directly relevant to the "never use re-run consistency alone as reassurance" lesson (C-0027) this knowledge base already tracks, giving it a concrete, generalizable statistical test rather than only a cautionary finding.

## LayerLens relevance
- open question(s) touched: #2
- general: A candidate methodology LayerLens could cite, or even adopt internally, for deciding when one of its own Judges is statistically justified to stand in for a human-labeled benchmark — directly relevant to the Judges/Scorers pillar's own optimization-and-calibration loop, not just a research curiosity.
