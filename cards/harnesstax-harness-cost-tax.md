# HarnessTax: How Much Does the Harness Matter for Coding Agents?

- authors_or_org: Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica, Matei Zaharia (UC Berkeley / LMSYS-adjacent)
- canonical_url: https://arxiv.org/abs/2612.05657v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.05657v1
- version: v1
- published_at: 2026-12-03
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: harness confound, comparability, cost attribution

## Claims from this source
- C-0226: The first systematic study isolating what a production coding-agent harness adds, across 8 models in 3 production harnesses (Claude Code, Codex, Pi) on 4 benchmarks (SWE-bench Lite, Terminal-Bench 2.0/4.0, Terminal-Bench Science 0.1). For a fixed model, harness choice has little effect on success rate but a much larger effect on cost (the "harness tax"): Claude Fable 5 on Terminal-Bench 4.0 costs 2.1x more in Claude Code than in Pi with no statistically detectable success-rate gap. Pi (only four tools) sits on the cost-success Pareto frontier on every benchmark. Much of the extra cost traces to the system prompt, tool definitions, and accumulated context resent every call, including definitions of tools never called. Component ablations isolate specific design choices: enabling subagents in Codex triples cost on Terminal-Bench 2.0 with no success-rate improvement.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical
  - limitations: abstract only; 8 models, 3 harnesses, 4 benchmarks is a real but bounded sample; "little effect on success rate" is reported in aggregate, individual model-benchmark cells may vary (the abstract itself notes a partial exception for large-image-input handling).
  - relationship to existing claims: strengthens and sharpens T-01/I-0004's harness-confound cluster (C-0044, C-0093, C-0106, C-0115) — the first source to isolate harness effect on *cost* specifically (not success rate) as the dominant signal, and to quantify which harness components (subagents, tool-definition bloat) drive it.

## LayerLens relevance
- open question(s) touched: #1 (comparability), #9 (comparison as the signature surface). Directly actionable for F-0003 (always show a tradeoff axis): if harness choice mostly moves cost, not success, a LayerLens comparison view that pins harness identity must treat cost as the primary harness-sensitive axis to watch, not success rate.
