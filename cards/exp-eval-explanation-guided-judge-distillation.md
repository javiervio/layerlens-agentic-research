# Explanation-Guided Distillation for Human-Aligned LLM-Judges

- authors_or_org: Pouya M. Ghari, Heinrich Peters, Jialu Wang, Navid Hashemi, Alireza Hashemi, Asad A. Butt et al.
- canonical_url: https://arxiv.org/abs/2611.37828v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.37828v1
- version: v1
- published_at: 2026-11-27
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: judges, evaluation, calibration

## Claims from this source
- C-0217: Exp-Eval distills structured, criterion-level explanations from a strong LLM judge into lightweight models trained on task-specific supervised data, decomposing evaluation into a rating module (predicts human scores) and an explainer module (generates structured evidence supporting predictions), with the explainer trained via RLHF using a reward signal from the rating module. An online active-ensembling strategy dynamically combines the rating module's scores with the teacher's ratings under a label query-budget, with provable sublinear regret guarantees, improving correlation with human judgments over strong LLM-as-a-judge baselines across diverse domains while maintaining efficiency.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; no concrete correlation/cost numbers retrieved; "diverse domains" not named in the abstract.
  - relationship to existing claims: A structurally different mechanism for I-0010's decision-model/cheap-judge cluster — where Jev/Laya and System 1 agents (C-0190/C-0192) use typed, non-generative decision models, Exp-Eval distills explanation-level reasoning (not just a verdict) into a lightweight model with a formally-bounded active-ensembling escalation rule, widening the design space for "cheap default, calibrated escalation."

## LayerLens relevance
- open question(s) touched: #2 (judge confidence/attribution)
- general: I-0010/F-0010 — a further design option if LayerLens ever builds a cheap first-pass Scorer with escalation to a stronger Judge: distilling structured per-criterion explanations (not only a probability) may give a reviewer more to check than a bare confidence number.
