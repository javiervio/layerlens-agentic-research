# Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation

- authors_or_org: You Liu, Quanchao Lu
- canonical_url: https://arxiv.org/abs/2612.04803v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.04803v1
- version: v1
- published_at: 2026-12-03
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: environment lifecycle, resource accounting, sandbox cleanup semantics

## Claims from this source
- C-0233: Compares 15 execution components and 8 measurement cases via an operation-level contract record linking observed events and resource boundaries to engineering decisions. A controlled OpenSandbox Docker study independently reproduces and extends previously reported "cancellation retention": in 18 main trials, all 12 normal-destroy/known-ID controls showed container absence at the first post-return check, but all 6 creates cancelled after backend acceptance but before ID delivery retained containers beyond 30 seconds — i.e. a cancel request issued in the narrow window before the agent receives its sandbox ID does not actually reclaim the resource. Finite-lifetime targets were reclaimed by expiry; manual-lifetime targets required administrative removal. A default-lifetime check measured expiry reclamation around 600 seconds. The paper also shows faster acquisition can accompany greater reserved capacity, and that rollout speedup differs from full-cycle speedup. A six-field checklist connects these findings to evaluation validity, task success, lifecycle events, and resource accounting.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical (a controlled, independently-reproducing study)
  - limitations: abstract only; one sandbox platform (OpenSandbox/Docker) and a moderate trial count (18 main trials); "previously reported cancellation retention" cites prior work not independently verified here.
  - relationship to existing claims: a new, concrete lifecycle-accounting gap for T-06/I-0007 — distinct from the checkpoint/rollback/fork mechanisms this cluster has tracked since September: here the failure mode is that *cancelling* a resource mid-creation silently fails to reclaim it, a billing/accounting-validity concern (not a correctness-of-restore concern) that sits alongside C-0178's "exercised, rarely recovered" real-world finding as a further instance of lifecycle guarantees not holding in exactly the moment they're invoked.

## LayerLens relevance
- open question(s) touched: #3 (deterministic replayability as a surface), #7 (human control and recovery — knowing what state/resources an environment actually holds). Relevant to I-0007's lifecycle-legibility hypothesis: a "this environment has ended" signal needs to be accurate at exactly the cancel/creation race this paper documents, not just at steady-state.
