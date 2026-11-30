# Exercised, Rarely Recovered: What Public Reports Say About Recovery in 50 AI Agent Harnesses and Runtimes

- authors_or_org: Kaviru Hapuarachchi
- canonical_url: https://arxiv.org/abs/2611.27090v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27090v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0178: A protocol frozen before data collection graded 12 persistent agent runtimes, 26 coding-agent harnesses, and 12 research runtimes on eight recovery mechanisms (checkpoint/resume, rollback, saga-style compensation, approval gates, logs, etc.), scored from "not found" to "exercised in a real run," with two blind coding passes plus adjudication against archived sources. Recovery mechanisms exist almost everywhere (11/12 runtimes, 25/26 harnesses have at least one real-use report), but of 128 real-use reports, only 19 describe full recovery; 54 are partial and 45 failed. Checkpoint/resume recovered fully in only 1 of 27 reports and rollback in only 1 of 15. Research runtimes show the opposite profile from production harnesses: their recovery guarantees are evaluated on benchmarks but never reported in real operation, and compensation of external effects, the guarantee this cluster's research designs center on, is offered by no production harness at all.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; relies on public reports (which may undersample silent full recoveries as much as silent failures); the eight-mechanism taxonomy and scoring protocol details are not given beyond the abstract.
  - relationship to existing claims: A large-scale, systematic reality check directly on T-06's core claim: checkpoint/rollback is proven in research and shipping in commercial infra, but real-world recovery *outcomes* are mostly partial or failed, and no production harness compensates external effects — the exact remote-state gap this knowledge base has tracked since ACRFence/C-0038. Also a T-01 data point: the gap between benchmark-evaluated guarantees and real-operation evidence.

## LayerLens relevance
- open question(s) touched: #7 (human control and recovery)
- general: I-0007/F-0007 — the sharpest real-world evidence yet that LayerLens's opportunity (legible, verifiable lifecycle over remote state) targets a gap nobody has closed in production, not just in research.
