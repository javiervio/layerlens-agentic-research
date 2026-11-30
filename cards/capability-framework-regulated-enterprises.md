# A Capability Framework for Evaluating Agentic AI Platforms in Regulated Enterprises

- authors_or_org: Abbas Raza Ali, Muhammad Ajmal Siddiqui, Moona Zahid
- canonical_url: https://arxiv.org/abs/2611.24039v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.24039v1
- version: v1
- published_at: 2026-11-18
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0185: Agentic AI platforms are being procured faster than they can be measured: public agent benchmarks score models in fixed harnesses, while enterprises buy integrated platforms whose orchestration, memory, governance, and tooling layers dominate outcomes, largely on the strength of vendor demonstrations. An industrial evaluation programme ("bakeoff") run by a global bank's innovation lab assessed ten platforms (open-source frameworks, proprietary products, hyperscaler ecosystems) across nine capability dimensions and three financial-services workloads (counterparty credit risk, RAG, process automation). Scores separate the field into three stable tiers under alternative weightings and surface workload-specific strengths aggregates hide. But a secondary analysis finds Cronbach's alpha = 0.98 across nominally distinct dimensions and rank correlations >= 0.93 with the total for eight of nine dimensions: a halo effect where demonstration-based scoring measures presentation as much as capability. The authors propose a gate-then-score protocol (capability, execution reliability, governance gates, business value), trace-level reliability metrics over repeated runs, an autonomy-readiness scale, and a reproducibility protocol, stating precisely what present evidence supports and what a controlled harness must add.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; a single bank's bakeoff (ten platforms, three workloads); the halo-effect finding is itself a methodological critique of the evaluation approach the same team ran, not independently replicated elsewhere yet.
  - relationship to existing claims: A real, named, enterprise-scale demonstration of exactly the risk LayerLens's own "Evaluate" pillar exists to prevent: demonstration-based platform scoring is dominated by a halo effect (alpha=0.98, near-total rank correlation across nominally distinct dimensions) rather than genuinely measuring distinct capabilities. Directly validates open question #10 (the readiness report) and #1 (comparability) from the buyer's side — the exact persona (Taylor, the accountable lead at a regulated enterprise) LayerLens targets.

## LayerLens relevance
- open question(s) touched: #1, #10
- general: A strong, concrete external validation that vendor-demonstration-based agent-platform evaluation is unreliable at enterprise scale (not a LayerLens-specific claim); the proposed gate-then-score protocol with trace-level reliability over repeated runs closely parallels LayerLens's own existing design (answer-key graders + run-level reliability), worth citing as independent corroboration that this is the right shape for a credible readiness evaluation.
