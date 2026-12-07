# SEAGym: An Evaluation Environment for Self-Evolving LLM Agents

- authors_or_org: (authors not listed in discovery-inbox excerpt)
- canonical_url: https://arxiv.org/abs/2606.17546
- discovered_url: inbox/discovery/LATEST.md (2026-W49, openalex signal)
- discovered_via: feed (discovery harvester, OpenAlex citation signal)
- doi_or_arxiv_id: arXiv:2606.17546
- version: v1 (date unknown beyond arXiv id range, ~2026-06)
- published_at: date unknown (~2026-06, per arXiv id)
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the discovery inbox)
- sections_read: abstract
- topics: harness engineering, evaluation, reliability, self-evolving agents

## Claims from this source
- C-0218: Self-evolving LLM agents improve mainly by changing their harness (the structured execution layer: prompts, memory, tools, middleware, runtime state, model-tool interaction loop), but existing evaluations often reduce this to isolated task scores or a single sequential curve, obscuring whether an update produces reusable improvement, overfits recent tasks, increases cost, or harms older behavior. SEAGym is an evaluation environment measuring agent-harness updates across training, validation, test, replay, and cost records, turning Harbor-compatible benchmarks into dynamic self-evolution task sources with frozen update-validation and held-out ID/OOD transfer views. Instantiated on Terminal-Bench 2.0 and HLE comparing three self-evolution methods (ACE, TF-GRPO, AHE), results show frequent updates may fail to improve held-out performance, useful intermediate snapshots may later collapse, and source diversity/model backend affect harness reliability.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; three specific self-evolution methods compared, not a general claim; discovered via the discovery harvester's citation signal, not the primary arXiv feed, so publication date is less precisely dated than this run's other arXiv-inbox sources.
  - relationship to existing claims: Directly names and evaluates the exact gap HookEvo (C-0195) and Reinforcement Building (C-0215, this run) raise as a build caution for T-01/I-0004: a self-evolving harness's "version" can regress even while looking like forward progress on a sequential curve. SEAGym is the first source in this cluster to propose a dedicated evaluation methodology (frozen validation, held-out transfer, replay) for the harness-update process itself, rather than only flagging the comparability risk.

## LayerLens relevance
- open question(s) touched: #1 (comparability)
- general: I-0004/F-0003 — a candidate reference design (frozen update-validation, held-out transfer views, replay diagnostics) for how a comparison view could detect whether a harness change is genuine, reusable improvement versus overfitting or quiet regression, directly answering the build caution this idea has been accumulating since 2026-11-16.
