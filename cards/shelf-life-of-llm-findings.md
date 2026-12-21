# The Shelf Life of LLM Findings

- authors_or_org: Owen Queen, James Zou
- canonical_url: https://arxiv.org/abs/2612.14811
- discovered_url: inbox/arxiv/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: 2612.14811v1
- version: v1
- published_at: 2026-12-09
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via inbox/arxiv/2026-W51.md)
- topics: reproducibility, review cadence, benchmark contamination, evaluation methodology

## Claims from this source
- C-NEW: A longitudinal re-evaluation of 50 published empirical findings about LLMs, across 20 models from 8 developers released between July 2024 and September 2026, implementing paper-specific tests and measuring how much of each reference effect remains across model releases. Of the 50 findings: 22 (44%) have expired, 17 (34%) have weakened, 8 (16%) persist, and 3 (6%) have strengthened. All 9 reasoning findings expired or weakened; persistent/strengthened findings predominantly concern preferences and judgment (sycophancy, evaluator self-preference, nonuniform sampling). Estimated mean time from publication to expiration: ~14.7 months.
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — 50-finding longitudinal study with named methodology, but the per-finding test implementations not read)
  - limitations: abstract only; "expired/weakened/persisted/strengthened" categorization depends on the paper's own reproduction-test design for each of the 50 findings, not independently audited here; selection of which 50 findings to track is itself a judgment call not detailed in the abstract.
  - relationship to existing claims: new — directly validates, with a dedicated empirical study, the exact practice `PROTOCOL.md`'s "Review cadence for existing claims" section mandates (30/90/180-day recheck windows) and this system's own `runs/2026-12-07.md` pending-item flag that the oldest claims (C-0001 through C-0011) have passed their recheck dates with no dedicated recheck pass yet run. Strengthens T-01/T-02's broader "today's clean result is not tomorrow's" pattern with a quantified half-life rather than an anecdotal instance.

## LayerLens relevance
- open question(s) touched: general — this is less a product-feature finding than a validation of the research system's own evidence-discipline design. Directly actionable: the January 2027 monthly synthesis (already flagged in `runs/2026-12-07.md` as the first dedicated stale-claim recheck) now has an external data point for how aggressive that recheck should be — if persistent/strengthened findings cluster in "preferences and judgment" rather than raw capability, LayerLens's own judge/scorer-calibration claims may be more durable than its capability-dependent ones, worth testing explicitly in that recheck pass.
