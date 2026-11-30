# How Much of a Calculation-Error Rate Is Not Arithmetic: Auditing the FinReason Cup 2026 Task 3 Metric with a Deterministic Rule System

- authors_or_org: Vladimir Beskorovainyi
- canonical_url: https://arxiv.org/abs/2611.27192v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27192v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0196: A benchmark task scores a system on two values per case (a filing's reported value and the value its own calculation relationships imply), labeling each failure as structural, extraction, or calculation. This audit shows the "calculation-error rate" so defined does not count arithmetic failures and bounds how far it is from one using the published leaderboard alone: one of the benchmark's three underlying rules has an answer that is the exact negation of the reported value (in all 110 published practice cases, versus 1/120 and 6/102 for the other two rules), so a "calculation" label on such a case records a wrong fact or a wrong route, not a wrong sum. Subtracting available structural/extraction labels from each entry's error count on that rule gives a floor that is positive for 22 of 23 ranked entries, sharpest at the top (at least 11/12 and 12/13 calculation errors for the two joint-first entries fall on cases with no arithmetic remaining). A deterministic, zero-learned-parameter rule system reconstructing the three underlying data-quality rules runs all 680 cases in 1.4 seconds, scoring 96.62% (dev) / 95.29% (test), with residual error concentrated where a concept carries several equally-flagged facts and the question names no dimensional member.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: full read (self-contained technical report); a single benchmark task and a specific, narrow metric-construction flaw; the deterministic reconstruction's own residual-error analysis is the strongest internal validation but not independently replicated by a third party.
  - relationship to existing claims: Another concrete instance of T-02's self-inflicted metric/ground-truth-construction flaw pattern (Between Spoilers and Guesswork, CyberGym/C-0183, Phantom Success/C-0187): a benchmark's own labeled error *category* can be systematically mislabeled by construction, inflating or deflating a reported capability metric without any agent-side gaming at all. Directly relevant to LayerLens's own grader-category design (answer/actions/judge/state): a categorical failure label is only as good as the rule that assigns it.

## LayerLens relevance
- open question(s) touched: #2
- general: A concrete methodological template (derive a deterministic, zero-parameter reconstruction of the scoring rules themselves, then check where labeled categories could not possibly be correct) worth considering for auditing LayerLens's own grader-category assignments, especially for any system type (like Stripe/SEC EDGAR) with similarly rule-derived "correct" values.
