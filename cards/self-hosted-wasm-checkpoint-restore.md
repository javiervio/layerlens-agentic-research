# Self-Hosted WebAssembly Runtime for Runtime-Neutral Checkpoint/Restore in Edge-Cloud Continuum

- authors_or_org: Yuki Nakata, Katsuya Matsubara
- canonical_url: https://arxiv.org/abs/2611.27225v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27225v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0203: Checkpoint/restore (C/R) in the Edge-Cloud Continuum enables live migration for load balancing and mobility; WebAssembly (Wasm) gives architecture neutrality, but runtime diversity and performance optimizations (JIT/AOT) produce heterogeneous representations of execution state, making C/R across multiple runtimes difficult. The paper proposes a C/R method using a self-hosted Wasm runtime compiled into Wasm itself, unifying the execution-state representation by checkpointing/restoring within the self-hosted runtime, plus optimization techniques to mitigate the overhead of duplicated runtime execution. Evaluation shows this eliminates runtime differences and enables efficient live migration with minimal execution state.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; infrastructure-level (Wasm runtime), not agent-specific; concrete overhead/latency numbers not given in the retrieved abstract.
  - relationship to existing claims: A further, architecturally distinct local-state checkpoint/restore mechanism (unifying representation via a self-hosted runtime rather than semantics-aware turn-boundary observation like Crab, or change-based capture like DeltaBox) — another independent team converging on the same local-sandbox-state primitive T-06 already tracks as commoditizing, this time solving cross-runtime portability specifically.

## LayerLens relevance
- open question(s) touched: #7
- general: A twelfth-plus independent data point for T-06's local-sandbox-state commoditization claim; does not touch the remote-state gap that remains LayerLens's own open opportunity.
