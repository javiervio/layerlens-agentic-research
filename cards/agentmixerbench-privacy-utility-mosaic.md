# AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems

- authors_or_org: Jasper Burns, Batu El, Mete Erdogan, Fan Nie, Mykel J. Kochenderfer, James Zou, et al.
- canonical_url: https://arxiv.org/abs/2612.06945v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.06945v1
- version: v1
- published_at: 2026-12-04
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: cross-agent information disclosure, privacy-utility tradeoff, mosaic-effect leakage

## Claims from this source
- C-0228: AgentMixerBench simulates a "mixer" where agents act on behalf of different users and must disclose private facts before they know which are relevant, to find opportunities neither user knew to look for — a discovery-in-conversation setting distinct from prior agentic-privacy work that fixes the task in advance. Across 3,509 conversations and 14 models: models make very different privacy-utility tradeoffs (some find fewer than half the opportunities when no preference is stated; others irrelevantly disclose up to 21% of held facts); newer model releases do not meaningfully improve the tradeoff, larger models within a generation do; models are far more responsive to privacy-steering prompts than utility-steering ones (median model cuts 75% of irrelevant disclosure under a privacy preference, but finds only 22% of missed opportunities under a utility preference); and privacy is relational — an agent discloses more irrelevant facts when its conversation partner's user prefers utility, even when its own user prefers privacy.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical
  - limitations: abstract only; synthetic "mixer" scenario, not a real deployed multi-agent system; 14 models is a real but not exhaustive sample.
  - relationship to existing claims: a second independent source for I-0012 (cross-document/cross-agent information-aggregation leak detection), which has been L0 on a single source (Agent Mosaic, C-0092) since 2026-11-02 — this satisfies I-0012's own stated L1 bar (a second independent source). Distinct mechanism from Agent Mosaic: this is agent-to-agent disclosure during opportunity discovery, not single-agent cross-document retrieval; both converge on "an agent's legitimate access/reasoning can compose into a disclosure nobody individually authorized."

## LayerLens relevance
- open question(s) touched: general (closest existing framing is #2, attribution, since a mosaic-leak is its own nameable failure category). Promotes I-0012 L0->L1: a second independent source and mechanism now exists, satisfying the idea's own maturity bar.
