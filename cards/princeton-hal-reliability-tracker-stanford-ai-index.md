# Princeton HAL AI Agent Reliability Tracker + Stanford AI Index (2026): the capability-reliability gap, quantified and complicated

- authors_or_org: Princeton (HAL - Holistic Agent Leaderboard, cs.princeton.edu), Stanford HAI (AI Index)
- canonical_url: https://hal.cs.princeton.edu/reliability (tracker); Stanford HAI AI Index 2026 report (specific URL not confirmed this run)
- discovered_url: WebSearch (deliberate contradiction/counter-evidence search for T-01)
- discovered_via: search
- doi_or_arxiv_id: n/a
- version: n/a
- published_at: date unknown (2026, exact publication date not confirmed via search summary)
- retrieved_at: 2026-12-21
- source_type: docs (a maintained public tracker, not a single dated paper)
- access_scope: abstract only (WebSearch-aggregated summary across multiple secondary outlets; the primary tracker and report pages were not independently opened this run)
- sections_read: search-result summary only
- topics: reliability vs capability, benchmark trustworthiness, reproducibility, measurement noise

## Claims from this source
- C-NEW: Princeton's HAL (Holistic Agent Leaderboard) reliability tracker, across 14 agents and 2 benchmarks, reports that recent capability gains have yielded only small improvements in reliability, with discrimination (the tracker's own term, exact definition not confirmed) showing divergent trends across benchmarks and in some cases worsening. Stanford's 2026 AI Index names the capability-reliability gap as a central 2026 challenge: WebArena success rose from 15% (2023) to 74.3% (early 2026) while agents still fail roughly one in three attempts on structured benchmarks, and the same report states some widely-used evaluations show error rates as high as 42%. Scale AI's Remote Labor Index reports the top agent's automation rate at 4.17% as of mid-2026, barely moved from ~2.5% at its late-2025 launch. A complicating counter-note from the same Princeton tracker: safety and predictability improve "almost universally" when evaluated on a verified task subset with grading errors removed — suggesting some of the measured "unreliability" is itself measurement noise (bad grading), not agent failure. Stanford's own report states "AI capability is not plateauing."
  - locator: WebSearch-aggregated summary (venturebeat.com coverage, hal.cs.princeton.edu/reliability page title/summary, hcamag.com coverage)
  - evidence_label: incomplete access (search-summary only; the primary tracker page and the Stanford AI Index report itself were not independently opened or read in full this run) — treat every specific number here as needing primary-source confirmation before external citation.
  - limitations: search-summary only; "discrimination" is not defined in what was read; the WebArena 15%->74.3% figure spans a different time window (2023-2026) than most of this knowledge base's other reliability claims, so direct comparison needs care per PROTOCOL.md's comparability discipline; Toloka's complementary figures (noted in the same search) are explicitly a vendor's own private benchmark and are excluded from this claim as unreliable on their own.
  - relationship to existing claims: this is the closest thing found to real counter-evidence against T-01 across at least seven consecutive runs' deliberate contradiction searches (per `SOURCES.md`'s standing "no counter-evidence found despite looking" pattern, now broken in a useful way) — not a refutation of T-01 (capability and reliability are both rising; the *gap* is what's emphasized), but a genuine complication: the measurement-noise point (grading errors inflating apparent unreliability) is a new, named caution that applies directly to this system's own evidence discipline, not just to the thesis's direction.

## LayerLens relevance
- open question(s) touched: general (T-01's central framing) and #1 (comparability — the measurement-noise finding is a direct argument for why a grader's own error rate must be accounted for before citing an agent's reliability number, exactly the "answer vs. actions vs. judge vs. state" grader-type separation LayerLens's own shipped graders already make); worth a primary-source follow-up next run (open the HAL tracker and the AI Index report directly) before citing any of these specific percentages externally.
