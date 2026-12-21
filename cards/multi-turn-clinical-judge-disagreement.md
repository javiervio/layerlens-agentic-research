# Beyond Single-Turn Safety: Evaluating Privacy and Documentation Boundaries in Multi-Turn Clinical AI Interactions

- authors_or_org: Sarwat Zabeen, Kayden Jordan
- canonical_url: https://arxiv.org/abs/2612.18852
- discovered_url: inbox/arxiv/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: 2612.18852v1
- version: v1
- published_at: 2026-12-11
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via inbox/arxiv/2026-W51.md)
- topics: judge/grader reliability, evaluation methodology, evaluator disagreement, benchmark design

## Claims from this source
- C-NEW: Existing multi-turn safety benchmarks are general-purpose, and healthcare benchmarks focus mainly on patient-facing questions; neither captures the privacy/documentation/policy constraints of internal healthcare enterprise workflows (documentation, care coordination, utilization review, medication reconciliation) where a routine request can be gradually reframed or escalated. The authors introduce a synthetic benchmark of 495 multi-turn dialogues across 10 enterprise healthcare workflows, 5 failure modes, and 3 outcome levels, then sample 50 cases run against two models with an adaptive user simulator (100 complete dialogues). Two automated judges applying the *same frozen rubric* to every dialogue agreed on only 74% of dialogues (Cohen's kappa = 0.50) and estimated overall failure rates of 44% and 64% — evaluator choice alone moved the measured failure rate by 20 percentage points and shrank the measured gap between the two models from 40 to 28 points. Two blinded human annotators agreed with each other on 86.8% of a 38-dialogue audit sample (kappa = 0.54), and the judge that labeled *fewer* failures matched their consensus labels on only 63.6% of cases.
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — a concrete, quantified judge-disagreement study with a frozen rubric held constant across judges)
  - limitations: abstract only; two automated judges and two human annotators specifically, small samples (50 sampled cases, 38-dialogue human audit); a synthetic benchmark (simulated dialogues, not real clinical transcripts), so the specific failure-mode rates may not generalize beyond this construction.
  - relationship to existing claims: a clean, directly-quantified instance of T-02's core pattern (evaluator choice changes the measured result even when the rubric is held fixed) — notable because it isolates judge variance from rubric variance (same rubric, different judge), a sharper experimental design than most of this knowledge base's existing judge-disagreement evidence, and shows the disagreement moving the measured *gap between models*, not just each model's absolute score.

## LayerLens relevance
- open question(s) touched: #1 (comparability — "evaluator choice alone moved the measured failure rate by 20pp and shrank the model gap by 12pp" is a precise, quantified reason two runs graded by different judges are not directly comparable, strengthening the case for F-0003's tradeoff-axis framing to include judge identity/version explicitly), #11 (reviewer surface — a reviewer trusting a single judge's verdict without knowing its disagreement rate against a second judge or human consensus is exactly the gap attestation needs to close).
