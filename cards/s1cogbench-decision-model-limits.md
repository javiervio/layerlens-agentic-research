# S1CogBench: What System One Decision Models Can and Cannot Do on Cognitive Experiments

- authors_or_org: unknown (discovery-inbox HF Daily Papers entry)
- canonical_url: https://arxiv.org/abs/2611.00911
- discovered_url: inbox/discovery/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.00911
- version: v1
- published_at: date unknown
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the discovery inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0191: System One decision models (fast, structured-choice judges/routers, the Jev/Laya category this knowledge base already tracks) have poorly-understood cognitive strengths and limitations. S1CogBench benchmarks 24 established cognitive tasks across 27 evaluation modes (human-response prediction, autonomous execution, controlled task manipulations) on seven open models and the API model Jev. Distinct behavioral profiles emerge across models: strong performance on some learning tasks coexists with failure to gather information or adapt to feedback, and high accuracy on a task does not guarantee human-like responses when task demands change — strengths and failures that aggregate scores miss.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; 24 cognitive tasks is a specific, curated set, not necessarily representative of production decision-model use cases; the abstract is truncated before giving concrete headline numbers.
  - relationship to existing claims: A dedicated benchmark specifically probing the cognitive limits of the same decision-model category (Jev/Laya) already carrying several build cautions in this knowledge base (TUPLE-Bench's information leakage, C-0163's per-category miscalibration) — another angle (adaptivity/feedback-responsiveness, not confidence calibration) on why this category's own benchmarks should not yet be taken as fully characterizing the model.

## LayerLens relevance
- open question(s) touched: #2
- general: Adds a further, qualitatively distinct caution to I-0010's build-caution list: a decision model can show strong aggregate accuracy while failing specifically at adapting to feedback or gathering more information when it should — relevant if LayerLens's own Judge/Scorer confidence-exposure design ever assumes a single accuracy number characterizes the model's reliability across all use shapes.
