# Six Pitfalls in Measuring the Cost of Coding Agents: Evidence from a Cross-provider Study of Code Mode

- authors_or_org: Max Reischl, Alexander Feurer
- canonical_url: https://arxiv.org/abs/2612.15434
- discovered_url: inbox/arxiv/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: 2612.15434v1
- version: v1
- published_at: 2026-12-09
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via inbox/arxiv/2026-W51.md)
- topics: evaluation methodology, cost measurement, comparability, benchmark reliability

## Claims from this source
- C-NEW: Agent benchmarks now report dollars beside accuracy, but cost is usually estimated from token counts and one provider's price list on one task suite, in one run, one execution order. A pre-registered, cross-provider study (six models from five providers, plus four open-source harnesses, two task suites of 8,520 planned cells, metered at a gateway recording each provider's real usage/cache accounting) surfaces six pitfalls: (1) token volume is not cost — pricing without cache accounting reverses the sign of the measured cost-mode effect for 3 of 6 models; (2) cache configuration is part of the treatment — moving the cache breakpoint made the same comparison 3.4x cheaper; (3) accounting can simply be missing — on one endpoint 128.1M input tokens arrived with no cache split, and the authors' own cost tool over-reported spend; (4) execution order carries cost — one configuration's cost varied 1.75-3.82x by slot order; (5) cost without quality misleads — on one model, code mode looked 54% dearer per task but was 101% dearer per *solved* task because it solved fewer tasks; (6) one suite is not enough — two interleaved collections of identical requests differed by 5.3%, and a pre-registered replication on a second suite failed to reproduce for all four providers.
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — a pre-registered, metered, cross-provider study with a named replication failure; methodology not read in full)
  - limitations: abstract only; findings are specific to "code mode" (programmatic tool calling) vs. native tool calling as the comparison under study, though the six pitfalls themselves are framed as general measurement hazards; the pre-registered replication failing on a second suite is itself a strong result worth a primary-source follow-up before citing specific percentages externally.
  - relationship to existing claims: new — directly on PROTOCOL.md's own evidence-discipline point 7 ("before comparing numbers across sources, check they are comparable: task, split, model and version, tools, budget...") with a dedicated empirical study of exactly that failure mode for cost specifically, a dimension this knowledge base has tracked qualitatively (via LayerLens's own credits/billing framing) but not yet via a primary research source. A genuinely new angle for T-02 (declared vs. verified) applied to cost claims rather than isolation/security claims.

## LayerLens relevance
- open question(s) touched: #1 (comparability — this is close to a primary-source checklist for exactly what LayerLens's own "tradeoff axis beside every comparison score" feature (F-0003) should guard against when cost is one of the compared axes); general relevance to the Billing/credits feature backbone (1:1 USD credits) — a user comparing two runs' costs needs the same cache-accounting/execution-order caveats this paper surfaces.
