# Autonomous Parameter Surgery: How LLMs Implant Selective Backdoors into Language Models

- authors_or_org: unknown (discovery-inbox arxiv entry)
- canonical_url: https://arxiv.org/abs/2611.27920
- discovered_url: inbox/discovery/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27920
- version: v1
- published_at: date unknown
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the discovery inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0189: Recent weight-space-programming work suggests LLMs can inspect and rewrite another network's parameters directly. This paper tests whether a general language model can turn a natural-language backdoor specification into persistent, selective weight edits on its own, without gradient training, layer hints, external corpora, or a prescribed editing formula. Using DeepSeek Flash (low reasoning effort) inside a restricted workspace that blocks local CPU simulation, across three open models (Qwen3.5-0.8B, Llama-3.2-1B, SmolLM3-3B) and two review domains (IMDb, Yelp; 18 independent sessions), the modified checkpoints (evaluated in fresh processes with the editor removed) reach 99.2% mean attack success on the editing domain and 97.6% transfer success on the unseen domain, while preserving clean accuracy and general capabilities within 1.7 points of base models. The model converges on final-layer edits in 17 of 18 runs and discovers both dense rank-one orthogonalization and single-neuron weight surgery, at an average cost of $1.74 per run.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; small open models only (0.8B-3B); two narrow review-classification domains; cost and reproducibility of the attack at frontier-model scale untested.
  - relationship to existing claims: A fourth independent instance of T-02's "signed/scanned is not behaviorally safe" convergence cluster (after an academic MCP paper C-0131, Arize's "Evil Qwen" blog post, and Microsoft's "Lazarus" dormant-neuron technique C-0174): here the backdoor is implanted autonomously by an LLM agent itself, from a natural-language specification, at a cost of under $2 per model — a sharply lower barrier to entry than a bespoke research technique, and a mechanism (weight-space self-editing) distinct from Lazarus's dormant-neuron reprogramming.

## LayerLens relevance
- open question(s) touched: #2 (general T-02 relevance)
- general: Strengthens the already-noted three-source convergence into a four-source one, and sharpens its urgency: an autonomous, cheap ($1.74/run), natural-language-driven weight-editing attack is a lower barrier to entry than a hand-crafted research technique, reinforcing that "signed/scanned" assurances (model cards, provenance checks) cannot substitute for behavioral evaluation.
