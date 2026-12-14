# Perdura: The Model Decides, the Runtime Keeps State

- authors_or_org: Haoyu Wang, Zhen Wang, Zhiyu Yang, Hanqing Wang, Kaichen Huang, Shuo Wang, et al.
- canonical_url: https://arxiv.org/abs/2612.05288v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.05288v1
- version: v1
- published_at: 2026-12-03
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: harness/runtime division of labor, environment-state lifecycle, CodeAct

## Claims from this source
- C-0237: Argues for a division of labor between a harness and the model it serves: today a harness keeps only a transcript and leaves the model to re-derive "what holds now" at every step; Perdura instead has the runtime keep the state of the task directly and show the model a projection of it, which holds for any CodeAct-style task (actions are code, so the state they create is the state of a running program). Against four widely-used harnesses, Perdura lies on the score-cost Pareto frontier in 7 of 8 model-benchmark settings. Without its own state mechanisms, a strong model holds its score within run-to-run variation at 11%-38% higher cost, and a runtime killed mid-task resumes correctly from its stored state.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical
  - limitations: abstract only; "holds for any task when actions are code" is the authors' own generalization claim, not independently verified beyond CodeAct-style tasks; 4 harnesses compared, not an exhaustive field.
  - relationship to existing claims: a distinct design-philosophy contribution to I-0007/T-06 — not another checkpoint/rollback mechanism, but an explicit argument that harness-vs-model responsibility should shift as models get stronger, with "resumes from stored state after a kill" as a lifecycle-legibility primitive close to what I-0007's hypothesis already calls for (make lifecycle visible/resumable as a first-class product surface, not just an infra capability).

## LayerLens relevance
- open question(s) touched: #3 (deterministic replayability), #7 (human control and recovery). A further local-sandbox-state data point for T-06's commoditization pattern, but notable for framing the problem as a harness/model division-of-labor question rather than purely a storage-mechanism one — a useful framing to compare LayerLens's own cockpit (Build/Train/Prove) against.
