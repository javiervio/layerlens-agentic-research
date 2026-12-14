# Self-Evolving Evaluation Environments for Computer-Use Agents (CUA-SEE)

- authors_or_org: Wenhao Wang, Panrong Tong, Quyu Kong, Pengxiang Li, Haowen Yang, Chenglin Cai, Siheng Chen, Yue Wang (Alibaba Token Hub / Alibaba Group; Zhejiang University; Shanghai Jiao Tong University)
- canonical_url: https://arxiv.org/abs/2611.30962
- discovered_url: inbox/discovery/LATEST.md and inbox/fulltext/2611.30962.md (2026-W50 harvest)
- discovered_via: feed (discovery harvester; full text fetched by tools/fulltext_fetch.py via ar5iv)
- doi_or_arxiv_id: arXiv:2611.30962
- version: v1 (as fetched)
- published_at: date unknown (not stated in the fetched text; arXiv id suggests late November 2026)
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: full text (genuine ar5iv-rendered body, not an abstract-page scrape — confirmed by full section structure, tables, and references; this run's fulltext harvest otherwise reverted to abstract-only for the other two non-repeat entries, see run notes)
- sections_read: abstract, introduction, methodology (benchmark/diagnostic/verifier evolution), experiments, conclusion, appendix taxonomies
- topics: self-evolving benchmarks, saturation, verifier co-evolution, process-level evidence

## Claims from this source
- C-0240: CUA-SEE (CUA-Self-Evolving-Evaluation) is a closed-loop evaluation environment for computer-use agents that co-evolves tasks and executable verifiers from rollout evidence, disentangling three objectives: benchmark evolution (expands scope via cohort-calibrated difficulty/coverage growth across a heterogeneous agent cohort, retaining all replicates and classifying each source lineage as mastered/discriminating/unstable/confounded before evolving it), diagnostic evolution (agent-conditional, concentrates budget near an individual agent's capability boundary across 7 calibrated dimensions, probing adaptively rather than monotonically harder), and verifier evolution (an information-isolated verifier agent and an independent pass agent adversarially cross-review checkpoint completeness, with explicit, declared coverage gaps rather than silent surrogate checks). Over 4 evolution rounds across 5 SOTA agents: macro-average score falls from 60.6 to 47.5 while trajectory length rises from 27.4 to 39.3 steps, and exact feature-operation coverage expands 3.65x. Held-out models (not used to drive evolution) show matched difficulty progression, evidence the harder tasks aren't overfit to the evolving cohort. Evolved verifiers reach 84.0% agreement with human trajectory judgments (Cohen's kappa=0.640, rising from 81% to 89% across rounds); atomic requirement coverage reaches 92.5% overall. An audit of existing OSWorld benchmarks found they exercise under 20% of the available software-feature taxonomy.
  - locator: full text — Introduction, Sections 3.1-3.3, Table 2 (evaluation results), Table 3 (coverage), Section 4.4 (reliability/efficiency)
  - evidence_label: bounded empirical (full text read)
  - limitations: full text read directly; evaluated on 8-20 desktop applications in a research harness, not LayerLens's own record-based system types; "self-evolving" here means the benchmark's own task/verifier pair evolves, a different design philosophy from LayerLens's deterministic, fixed-seed minting (same tension flagged for Patronus's Generative Simulators, see competitive.md).
  - relationship to existing claims: a strong, directly-read corroboration of T-01's "static benchmarks saturate" argument and a close methodological peer to SEAGym (C-0218, evaluation methodology for harness *updates*) — this is the analogous methodology for evaluating *benchmark* updates themselves (is the new, harder benchmark genuinely informative, or has it just gotten harder without staying valid?). The adversarial verifier-agent-vs-pass-agent cross-review pattern is a concrete, working instance of the "verify the verifier" discipline (alongside C-0198, C-0235, C-0114).

## LayerLens relevance
- open question(s) touched: #1 (comparability — an evolving benchmark raises exactly the "what did this score run against" question), #3 (deterministic replayability), #8 (the living-graph idea — CUA-SEE's dynamic, evolving environment is a philosophically adjacent but distinct design to LayerLens's own deterministic minting, worth comparing explicitly). A design-philosophy contrast worth naming alongside Patronus's Generative Simulators: LayerLens's "reproducible and fixed, answer key written in the same act as the data" versus CUA-SEE's "deliberately evolving so scores never saturate" are two different bets on how to keep evaluation meaningful over time.
