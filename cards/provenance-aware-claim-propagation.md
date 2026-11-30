# Tracking and Limiting Unsupported Claim Propagation in Multi-Agent LLM Systems: A Provenance-Aware Framework

- authors_or_org: Zijia Cao, Hanqing Dou
- canonical_url: https://arxiv.org/abs/2611.26957v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.26957v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0201: This research examines how unsupported claims change as they move through multi-agent pipelines, and whether preserving provenance can reduce these changes, testing both homogeneous (same model across agents) and heterogeneous (different models) pipelines. A provenance-aware framework passes each claim with its support status, source, evidence, and transmission history, introducing no new evidence during transmission, and is compared against a baseline on claim-meaning change, unsupported-detail accretion, semantic drift, and provenance preservation.
  - locator: abstract
  - evidence_label: proposal
  - limitations: abstract only (truncated before concrete result numbers); the metrics are defined but their measured values for the provenance-aware framework vs. baseline are not given in the retrieved text.
  - relationship to existing claims: A directly relevant mechanism for I-0013 (memory/retrieved-content provenance tracking): rather than labeling owner/scope/authority at rest (ClawMMU, C-0124) or at extraction (Signed but Not Safe, C-0135), this targets claim *propagation through a pipeline* specifically — does an unsupported claim pick up false confidence or detail as it passes agent to agent.

## LayerLens relevance
- open question(s) touched: #7, general
- general: A fourth distinct mechanism for I-0013's provenance-tracking cluster, worth a primary-source follow-up (the numbers were not retrievable from the abstract alone) to see whether provenance-preservation concretely reduces claim drift in multi-agent pipelines — directly relevant if LayerLens's own system types ever chain claims across multiple agent calls.
