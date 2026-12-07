# A Comparative Reproducibility Study of Jev and Leading Reranking Models

- authors_or_org: Sajad Ebrahimi, Alireza Mirrokni, Negar Arabzadeh, Ebrahim Bagheri
- canonical_url: https://arxiv.org/abs/2611.37664v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.37664v1
- version: v1
- published_at: 2026-11-27
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: decision models, evaluation, judges, reproducibility

## Claims from this source
- C-0214: An independent (non-TypeSafe-affiliated) reproducibility study benchmarks Jev against established neural rerankers and generative LLMs across 14 datasets (TREC DL, BEIR, BRIGHT), reproducing three established relevance-evaluation paradigms (pointwise binary, pointwise graded, list-based selection) and mapping them to Jev's typed primitives. Jev's pointwise-graded mode (Score) matches GPT-4o-mini's effectiveness while delivering up to a 28x speedup and an 80% cost reduction. Conversely, Jev's list-based selection (Choice) — and generative models' own list-based mode — fails catastrophically on datasets with long-tail passage distributions, exposing a fundamental vulnerability in listwise paradigms over long contexts, not specific to Jev.
  - locator: abstract
  - evidence_label: independent corroboration
  - limitations: abstract only; reranking/retrieval domain, not agent-grading or tool-use; "catastrophic failure" is qualitative in the abstract, no exact numeric drop retrieved.
  - relationship to existing claims: A new, independent lineage for I-0010's decision-model cluster — the category's speed/cost advantage replicates outside the judge-specific literature (in document reranking), but with a sharp new build caution: the typed primitive chosen (Score vs. Choice) matters enormously, and list-based selection is fragile under long-tail distributions regardless of which model runs it.

## LayerLens relevance
- open question(s) touched: #2 (attribution/judge confidence)
- general: I-0010/F-0010 — a build caution if LayerLens's own Judges/Scorers ever expose a decision-model-backed verdict: a list-based ("choose the best of N") primitive may be structurally weaker than a pointwise-graded one on long-tail distributions, independent of which underlying model answers it.
