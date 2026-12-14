# ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments

- authors_or_org: Yingpeng Ma, Yifei Leng, Yixin Huang, Yurun Chen, Chiyu Song, Shudong Liu, Jianing Zhao, Pu Shi, Xinyi Yang, Yafu Li, Jianhao Yan, Yun Luo, Dehan Kong, Derek F. Wong
- canonical_url: https://arxiv.org/abs/2612.04464
- discovered_url: inbox/discovery/LATEST.md and inbox/fulltext/2612.04464.md (2026-W50 harvest)
- discovered_via: feed (discovery harvester, HF Daily Papers signal 76; full text attempted by tools/fulltext_fetch.py via ar5iv)
- doi_or_arxiv_id: arXiv:2612.04464
- version: v1
- published_at: 2026-12-02
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only — the "full text via ar5iv" fetch in inbox/fulltext/2612.04464.md turned out to be the plain arxiv.org abstract-landing page (title, authors, abstract, submission metadata only), not a rendered body. This is the same standing infra bug SOURCES.md has flagged repeatedly since 2026-11-02; this run it affected this file specifically while a sibling file in the same harvest (2611.30962, CUA-SEE) *did* get a genuine full-text render, so the bug is inconsistent per-paper rather than universal this run.
- sections_read: abstract (verbatim, via the arxiv.org abstract page)
- topics: organizational multi-system benchmark, long-horizon workday simulation, reliability gap

## Claims from this source
- C-0241: ORGWorld is a benchmark of 56 simulated company environments, each a full nine-hour simulated workday built around nine business systems, a company handbook, and 15 simulated colleagues. Each workday combines routine operational responsibilities with a cross-department project whose subtasks only colleagues can complete, requiring the agent to carry company procedures through dependent steps and maintain progress as new events arrive. Grading combines expert review and solvability checks with programmatic verification of business outcomes, prohibited actions, and temporal constraints; a workday is solved only when all required responsibilities are completed and no prohibited action occurs. Across 18 frontier models: Claude Fable 5.2 solves 69.6% of workdays, Gemini 4 Carbon solves 55.4%, and 13 of 18 models remain below 20%.
  - locator: abstract, verbatim (arxiv.org abstract page)
  - evidence_label: incomplete access (abstract only — the genuine paper body, with its methodology detail and failure-mode breakdown, was not reached)
  - limitations: abstract only; no detail available on how the "nine business systems" map to real API shapes, what the solvability checks look for, or a failure-mode breakdown by responsibility type.
  - relationship to existing claims: a notably close structural analogue to LayerLens's own Environments pillar — a multi-system-type, long-horizon, organizational-workday benchmark with routine-plus-project task structure is architecturally close to what a LayerLens environment with several connected system types (Linear, Salesforce, Gmail, etc.) could already construct. The headline reliability gap (13 of 18 models under 20% success on a full workday) is a strong, concrete instance of T-01's capability-vs-reliability divergence at a genuinely organizational, multi-system task scale, distinct from the single-system-type benchmarks (SWE-bench, tau2-bench, CRM-Agent-Bench) this knowledge base otherwise tracks.

## LayerLens relevance
- open question(s) touched: #4 (task feasibility, at an organizational scale), #5 (reliability vs. one lucky pass), #12 (are Devon and Evan one person — ORGWorld's "routine ops + cross-department project" task shape is close to what a composite Devon/Evan persona would actually do day to day). Worth a primary-source follow-up (the PDF, or a reachable mirror) next run — this benchmark's multi-system, long-horizon structure is close enough to LayerLens's own Environments pillar to be worth citing by name if its methodology holds up on a full read.
