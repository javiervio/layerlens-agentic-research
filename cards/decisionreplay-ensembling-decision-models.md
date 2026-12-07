# DecisionReplay: A Corpus and Offline Simulator for Ensembling Decision Models

- authors_or_org: (authors not listed in discovery-inbox excerpt)
- canonical_url: https://arxiv.org/abs/2611.34627
- discovered_url: inbox/discovery/LATEST.md (2026-W49, hf-daily signal)
- discovered_via: feed (discovery harvester, HF Daily Papers upvote signal)
- doi_or_arxiv_id: arXiv:2611.34627
- version: v1
- published_at: 2026-11-25 (approx., per arXiv id; discovery inbox gives no exact date)
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the discovery inbox)
- sections_read: abstract
- topics: decision models, judges, evaluation, reliability

## Claims from this source
- C-0219: Comparing ensembles, routers, and cascades of decision models requires every model's output and cost on every item, but stored collections built for routing keep no per-option probabilities, so DecisionReplay provides a dataset of probability vectors from 17 commercial decision models on 35 benchmarks, with token counts, billed cost, and latency, plus a deterministic simulator that replays any selection/combination/cascade policy without new model calls. Key findings: one well-chosen model per benchmark is hard to beat (pooling all models loses 2.7 accuracy points to it; stacking gains 1.0 points at 3.4x its cost); the models are wrong together (two that are both wrong choose the same wrong option in 72% of cases); the best router matches the best single model at 64% of its cost; certified early exit cuts a stacked ensemble's cost 43% without changing an answer.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; 35 benchmarks and 17 commercial decision models are fixed at release, so results reflect this snapshot, not every possible model/benchmark pairing; "wrong together 72% of the time" is reported in aggregate, not broken out by model pair.
  - relationship to existing claims: A sharp, directly-relevant build caution for I-0010: correlated errors across decision models (72% same-wrong-answer rate) is the same underlying caution PROVE (C-0209) and PIEQ (C-0211) raise this run from different angles — model agreement, even across supposedly independent decision models, is not independent evidence. Also gives I-0010 a concrete number for ensembling's limited upside (pooling can lose accuracy vs. one well-chosen model).

## LayerLens relevance
- open question(s) touched: #2 (judge confidence)
- general: I-0010/F-0010 — a build caution if LayerLens ever considers combining multiple Judge/Scorer verdicts for extra confidence: naive pooling or ensembling can underperform a single well-chosen judge, and correlated errors mean an "agreement" signal across judges is weaker evidence than it looks.
