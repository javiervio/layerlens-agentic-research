# Patronus: GlobeBench — Evaluating Text-Based World Model Capabilities for Scalable Environment Simulations

- authors_or_org: Nicholas Saban, Charvi Bannur, Mariya Vasileva, Darshan Deshpande (Patronus AI)
- canonical_url: https://arxiv.org/abs/2610.22708
- discovered_url: inbox/competitors/LATEST.md (Patronus feed, 2026-W48, title only) -> followed up via WebSearch this run
- discovered_via: feed (competitor-inbox harvester, title only), content via WebSearch
- doi_or_arxiv_id: arXiv:2610.22708
- version: v1 (a conflicting third-party aggregator cites v2, unconfirmed)
- published_at: date unknown (NeurIPS 2026 workshop listing; a sitemap-fallback "2026-11-11"/"2026-11-24" date for the blog post is unreliable per this knowledge base's standing Patronus-dating caution)
- retrieved_at: 2026-12-07
- source_type: paper (NeurIPS workshop) + vendor blog post
- access_scope: incomplete access (search summary of the NeurIPS listing and a third-party aggregator; patronus.ai and arxiv.org both unreachable this run)
- sections_read: abstract/listing summary only
- topics: environment and world simulation, evaluation, benchmark

## Claims from this source
- C-0224: GlobeBench is a 1,632-item benchmark for text-based world-simulation capability, spanning five domains, four capabilities, and 20 fine-grained diagnostics, evaluating ten general-purpose language models and two models trained specifically for world simulation via deterministic structural checks followed by blinded semantic adjudication when structural comparison alone is insufficient (per the NeurIPS 2026 workshop listing). A separate third-party aggregator page reports conflicting specifics (20 models rather than 12, GPT-6 Astra leading at 49.57% task success, accuracy decreasing as actions affect a larger share of the environment) that do not match the NeurIPS abstract's own model count or methodology description — flagged as unreliable per this knowledge base's evidence discipline (a secondary aggregator contradicting a more authoritative listing is not evidence, it is a discrepancy to note).
  - locator: NeurIPS 2026 workshop listing (https://neurips.cc/virtual/2026/166942); arXiv PDF listing under the same title/id
  - evidence_label: incomplete access
  - limitations: neither the NeurIPS listing nor the arXiv paper itself was opened directly this run (both patronus.ai and arxiv.org unreachable); the only numeric result found (GPT-6 Astra 49.57%) comes from a third-party aggregator whose own methodology description disagrees with the primary listing, so it is explicitly not presented as a confirmed finding; resolves (in existence, not in full detail) the "title-only, pending a WebSearch or direct read" item flagged in the 2026-11-30 run log.
  - relationship to existing claims: The first non-title-only information on GlobeBench, directly on-category for LayerLens's own "environment and world simulation" scope and for open question #6 (synthetic data legibility) — a benchmark explicitly measuring whether a model can simulate a consistent world as actions compound, which is close in spirit to I-0008's own "can we establish and preserve ground truth as a world evolves" concern, though GlobeBench evaluates models *as* world simulators rather than grading agents *within* an environment.

## LayerLens relevance
- open question(s) touched: #6 (synthetic data legibility), #8 (the living-graph idea, since a degrading-with-compounding-actions pattern would matter for any node-graph environment representation)
- general: I-0008 — a candidate benchmark design to compare against if LayerLens's own ground-truth-establishment work for user-built/imported worlds is ever evaluated against an external yardstick; worth a primary-source read (the arXiv PDF or NeurIPS listing directly) next run to resolve the methodology discrepancy before citing any specific number.
