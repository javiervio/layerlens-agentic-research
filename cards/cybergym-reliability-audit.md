# On the Reliability of CyberGym Evaluation: Task Material Consistency and Reference-Target Identity

- authors_or_org: Yule Ding, Hongzhen Wu
- canonical_url: https://arxiv.org/abs/2611.25790v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.25790v1
- version: v1
- published_at: 2026-11-19
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0183: CyberGym evaluates vulnerability reproduction by checking whether a proof-of-concept input (PoC) crashes a vulnerable program version but not a fixed version; interpreting a differential pass as successful reproduction requires consistent task materials and evidence the PoC triggers the intended defect. A material audit of all 1,507 CyberGym tasks and an identity assessment of final PoCs from one complete Level-1 GLM-5.3 run finds: 338 tasks (22.4%) inconsistent after correcting two mislabels found by stratified blind review (largest categories: coverage inconsistency, 205 tasks; descriptions/patches jointly pointing to another defect, 110 tasks); of 1,286 differential passes, 89 non-target and 10 insufficient-evidence verdicts, so requiring a target hit lowers the pass rate from 85.3% to 78.8%; non-target verdicts also occur in 39 of 1,052 differential passes (3.7%) even with no material inconsistency found.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; identity verdicts (via execution check, crash-signature matching, LLM-assisted root-cause review) themselves require independent validation per the authors' own statement; single model/run assessed for the identity portion.
  - relationship to existing claims: A fifth independent instance of the T-02 pattern (an already-widely-used benchmark found to have self-inflicted task-material/ground-truth problems, after BenchJack, Between Spoilers and Guesswork, Discriminating Fixture Coverage, Verus-SpecGym), this time for a security/vulnerability-reproduction benchmark specifically, and a concrete number (85.3%->78.8%) for how much a naive differential-pass metric overstates true reproduction.

## LayerLens relevance
- open question(s) touched: #2, #3
- general: Reinforces the case that benchmark/task-material integrity auditing is now a recurring, field-wide need across domains (coding, finance, security) — relevant context for LayerLens's own task-authoring and benchmark-verification flows.
