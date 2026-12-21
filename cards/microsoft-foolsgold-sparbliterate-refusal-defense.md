# Small model edits can remove AI refusal behavior, but a training-based defense persists

- authors_or_org: Microsoft Research
- canonical_url: https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/
- discovered_url: inbox/reference/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: n/a
- version: n/a
- published_at: 2026-12-14
- retrieved_at: 2026-12-21
- source_type: post
- access_scope: full text
- sections_read: full page (direct WebFetch, microsoft.com reliably reachable per SOURCES.md)
- topics: grader/defense robustness, adversarial evaluation, agentic weight-editing, judge calibration

## Claims from this source
- C-NEW: Sparbliterate is an open-source toolkit automating weight-editing to remove refusal behavior (measures the refusal direction, selects weight columns that write it, edits closed-form, picks the final edit via a small development probe); across seven models (0.8B-31B, Qwen/OLMo/Llama/Gemma) it raised HarmBench attack success from at most 24.5% (baseline) to 71.7-93.7%, beating prior methods (directional ablation on all seven, Heretic's ARA on five) while changing only 0.08-0.95% of weights (vs. 0.6-19.8% and 7.5-17.0% for the alternatives) and running 2.4-7.6x faster. Separately, an agentic experiment gave Claude Opus 5.5 model weights and MCP tools to edit activations/weights directly (no gradients, no training loop): it found refusal signals by comparing activations on 32 harmful vs. 32 benign prompts and drove refusal to 0% on four Qwen models, changing 34-223x fewer values than Heretic's abliteration, with MMLU/IFEval within a tenth of a point. Fool's Gold is a training-based defense: instead of preserving refusal, it trains models so harmful-looking requests get answers that *look* useful but contain a critical, benignly wrong flaw (ordinary behavior untouched). Against both Sparbliterate and the agentic Opus attack, Fool's Gold-defended models kept the flaw in 53-96% of "useful-looking" answers post-attack (vs. 0-32% for undefended models) — the defense's protection narrows but persists even on the larger 27B model and even against an attacker that had full agentic access to weights and activations.
  - locator: full page text
  - evidence_label: bounded empirical (full text, directly read, concrete cross-model numbers against named baselines, including an agentic red-team attack specifically)
  - limitations: full text read; evaluated on open-weight models 0.8B-31B specifically, not frontier closed models; the authors themselves flag the defense's margin narrows at larger scale (27B) and one unresolved outlier (ARA scoring below the original model on Llama3.1-8B); "a production version would need further evaluation" per the authors' own caveat.
  - relationship to existing claims: a strong, concretely-quantified instance of T-02's "declared/nominal property is not the same as a verified one" pattern — "refusal rate doesn't tell the whole story" (the paper's own framing) generalizes this run's other T-02 findings (Microsoft's own unlearning-stress-test card C-0242, OpenAI's "How we measure alignment" C-0243) into a third domain (refusal safety) with the same structural lesson: a single pass/fail metric can be satisfied while the underlying property fails under adversarial elicitation. The agentic-attacker design (Claude Opus given direct weight/activation access, no training loop) is also a concrete, named instance of an AI system used as the red-team auditor itself — directly parallel to OpenAI's "adversarial auditor agents" framing (C-0243) from the same week.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution — "refusal rate doesn't tell the whole story" is a direct analogue to why a single grader verdict is not sufficient evidence of a claimed property without an adversarial check), #11 (reviewer surface — a defense whose protection narrows at scale but does not vanish is exactly the nuance a reviewer needs surfaced rather than collapsed into pass/fail).
