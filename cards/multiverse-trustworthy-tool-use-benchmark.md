# MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses

- authors_or_org: Sohee Yang, Selcuk Gun, Nora Kassner, Rafael Mosquera-Gómez, Minsuk Chang, Yennie Jun et al.
- canonical_url: https://arxiv.org/abs/2611.37957v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.37957v1
- version: v1
- published_at: 2026-11-27
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, harness comparability, attribution, tool use

## Claims from this source
- C-0207: MultiVerse simulates 35 real-world services with 809 tools in a self-contained sandbox and tests cross-service delegation tasks that include behavioral steering instructions and multi-turn clarification needs. It explicitly designs for distinguishing agent failure from errors introduced by the infrastructure, harness integrations, user simulators, or verifiers. Comparing nine proprietary and three open-weight models under one bare harness (a simple loop) and four end-user harnesses (including Hermes and OpenClaw), the strongest model-harness pair reaches 70.0% success vs. 52.4% for an open-weight model; no harness is consistently best, and end-user harnesses perform nearly identically to the bare harness on average despite large gains/losses for particular model-harness-setting pairs. In the multi-turn setting, 29.5% of attempts end without the agent consulting the user for information it needed but didn't have.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; "nearly identical on average" could mask the same kind of per-test churn TetraState (C-0115) found elsewhere; harness names (Hermes, OpenClaw) are the paper's own, not independently verified affiliations.
  - relationship to existing claims: Directly extends T-01's harness-as-confound cluster (C-0044, C-0093) with a purpose-built benchmark whose explicit design goal is separating agent fault from harness/infra/verifier fault — the same three-way split (plus a fourth, user-simulator fault) T-03 and LayerLens's own attribution model track. The "harnesses look similar on average but diverge per setting" framing echoes TetraState's aggregate-hides-churn caution (C-0115).

## LayerLens relevance
- open question(s) touched: #1 (comparability), #2 (failure attribution)
- general: I-0003/F-0002 (attribution — a fourth candidate fault category, verifier/user-simulator, beyond agent/environment/harness) and I-0004/F-0003 (a comparison view must pin harness identity, reinforced by a purpose-built benchmark rather than an audit of existing ones).
