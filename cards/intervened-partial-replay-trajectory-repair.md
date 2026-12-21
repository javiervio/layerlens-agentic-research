# Intervened partial replay for multi-turn agent trajectory repair

- authors_or_org: Hanav Modasiya, R. Patrick Xian, Ahmed Alaa, Reza Abbasi-Asl
- canonical_url: https://arxiv.org/abs/2612.17271
- discovered_url: inbox/arxiv/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: 2612.17271v1
- version: v1
- published_at: 2026-12-10
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via inbox/arxiv/2026-W51.md)
- topics: human control and recovery, trajectory repair, multi-turn reliability, failure localization

## Claims from this source
- C-NEW: Multi-turn agent failures are context-dependent and laborious to fix case-by-case, especially at long horizons hard to foresee at task initiation. The authors measure agent reliability in multi-turn interactions as life testing and construct local insertion fixes through agent-agent interactions: an offline replay method produces quality instruction interventions via best-of-N sampling, inducing behavioral changes in the agent trajectory that lead to repair, with the intervention delegated to a separate agent (eliminating the cognitive capacity a self-initiated repair would need). Using a single, localized feedback around the failure onset within the trajectory (not a full re-run), the method reduces inference cost and demonstrates significant performance improvement on existing long-horizon agent tasks without any model capability enhancement, measured by success rate and turn-indexed survival metrics.
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — a method demonstrated to improve success rate, but the specific benchmarks/magnitude of improvement are not stated in the abstract itself)
  - limitations: abstract only; "significant performance improvement" is unquantified in the abstract (no specific percentage reported); the method requires locating the failure onset before intervening, which presupposes a failure-attribution capability this knowledge base already flags as a hard, unsolved problem elsewhere (T-02, open Q#2).
  - relationship to existing claims: new — a concrete technical mechanism for exactly the "repair without rebuilding the whole task" capability open question #7 asks about; distinct from this knowledge base's existing TimeTravelContainer (C-0212, live-forking sandbox infrastructure) by operating at the trajectory/instruction-intervention level rather than the infrastructure/snapshot level — the two are complementary layers (infrastructure to branch state, a method to decide what intervention to inject at the branch point) worth linking in the ideas backlog.

## LayerLens relevance
- open question(s) touched: #7 (human control and recovery — "a single, localized feedback around the failure onset, not a full re-run" is precisely the recovery-without-rebuilding behavior the question asks about), #2 (failure attribution — the method's precondition, locating "the failure onset," depends on attribution working first), #5 (what "repeat a run" means — turn-indexed survival as a metric is a concrete way to express reliability-across-attempts rather than a single pass/fail).
