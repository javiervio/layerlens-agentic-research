# SoK: Security Benchmarking for Autonomous AI Agents

- authors_or_org: Antony Samuel, Vignesh Kumar Kembu, Antonino Nocera, Vinod P
- canonical_url: https://arxiv.org/abs/2612.06948v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.06948v1
- version: v1
- published_at: 2026-12-04
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only (noted by the authors as condensed to meet arXiv's limit; full abstract is in the PDF, not opened)
- sections_read: abstract (condensed, verbatim, via arXiv inbox)
- topics: benchmark survey, security benchmarking, measurement instability, capability-amplifies-exploitation

## Claims from this source
- C-0229: A Systematization of Knowledge reviewing AI agent security benchmarks published 2022-2026 across offensive, defensive, and agentic-AI-security pillars, analyzing metrics, environmental realism, task complexity/duration, and outcome verification. Four foundational findings: (i) a reasoning-to-execution gap — frontier agents plan tactically well but score under 20% on deterministic, repository-scale proof-of-concept exploit tasks; (ii) an inverse scaling paradox — stronger reasoning and instruction-following *increase* susceptibility to indirect prompt injection, control-flow hijacking, and protocol abuse; (iii) severe measurement instability — unstandardized generation limits cause up to 30% variance in attack success rates, and omitted False Refusal Rates mask up to 70% over-refusal on benign security tasks; (iv) persistent risks from cross-session memory exploitation and multi-agent steganographic collusion that evade text-only monitoring. The authors also flag missing testbed coverage for MCP/A2A multi-protocol architectures.
  - locator: condensed abstract, verbatim
  - evidence_label: proposal or interpretation (a survey/SoK synthesizing prior benchmarks, not new primary experiments)
  - limitations: abstract only (condensed); a synthesis paper, so its "findings" are drawn from prior work the authors reviewed, not a single new controlled experiment; full methodology for how the four findings were derived is in the PDF, not read.
  - relationship to existing claims: a survey-level corroboration touching three theses at once — finding (ii) is a direct, field-survey-level restatement of T-07 (capability amplifies exploitation of flawed interfaces, alongside C-0018, C-0095, C-0146); finding (iii) echoes T-01's measurement-instability cluster (C-0019, C-0058, C-0151) with a new concrete number (30% ASR variance, 70% masked over-refusal); finding (iv) is consistent with T-02's steganographic-collusion-evades-monitoring thread (Phantom Consensus C-0129, Who Else Is In? C-0121).

## LayerLens relevance
- open question(s) touched: #2 (attribution — a reasoning-to-execution gap is its own attribution-relevant distinction), #5 (reliability, via the measurement-instability finding). A useful field-level confirmation that none of T-01/T-02/T-07 are idiosyncratic to a handful of papers this knowledge base happens to track.
