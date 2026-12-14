# When Can You Trust a Jev Probability? Typed Decision Models as Measurements

- authors_or_org: Rafet Sifa, Rajkumar Ramamurthy, Tobias Deusser, David Berghaus
- canonical_url: https://arxiv.org/abs/2612.07552v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.07552v1
- version: v1
- published_at: 2026-12-04
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: typed decision models, calibration, training objectives, confidence exposure

## Claims from this source
- C-0238: A typed decision model (like Jev) answering a question with a probability per declared answer becomes, applied across a collection, a "probabilistic semantic predicate" whose mean is only meaningful if calibrated on that collection. Studies which supervised-fine-tuning and RL objectives yield calibrated probabilities: cross-entropy training grows overconfident as it fits labels; rewarding only correct answers collapses all probability onto one answer; temperature scaling largely fixes calibration in both cases, but after a correctness reward, confidence no longer separates right from wrong answers; a Brier-score reward term keeps most of that separation. Models trained with a single label per example are barely less confident on inputs where human annotators disagree than on clear ones, and Jev-family models stay confident even when the evidence justifying an answer is removed from the input. Concludes with requirements for using typed decisions as measurements and a list of open problems.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical (controlled training-objective experiments)
  - limitations: abstract only; the specific models/scale of the study are not stated in the abstract; "stay confident when evidence is removed" is a striking but not further-quantified finding in what was read.
  - relationship to existing claims: directly extends T-05/I-0010's decision-model calibration cluster — a sharper mechanistic complement to C-0163 (Jev/Laya's own per-category miscalibration) and C-0192 (AltRA-Test's statistical test for when to trust a judge). The "stays confident when evidence is removed" finding is a new, specific build caution for I-0010: a confidence-exposure design cannot assume low confidence correlates with "the evidence is thin" — a decision model may confidently answer with no supporting evidence present at all.

## LayerLens relevance
- open question(s) touched: #2 (attribution — judge/decision-model confidence as a signal). A direct, mechanism-level build caution for I-0010/F-0010: before exposing a Judge/Scorer's confidence, the training objective behind it needs checking, since the wrong objective (correctness-only reward) can make confidence useless as a signal of actual uncertainty.
