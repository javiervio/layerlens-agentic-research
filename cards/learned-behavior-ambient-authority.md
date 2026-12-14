# Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents

- authors_or_org: Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah
- canonical_url: https://arxiv.org/abs/2612.07857v1
- discovered_url: inbox/arxiv/LATEST.md and inbox/discovery/LATEST.md (2026-W50 harvest; appeared in both)
- discovered_via: feed (arXiv inbox harvester; also surfaced via discovery/HF Daily Papers)
- doi_or_arxiv_id: arXiv:2612.07857v1
- version: v1
- published_at: 2026-12-04
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: memory/authority confinement, cross-context disclosure, provenance labeling

## Claims from this source
- C-0232: Self-evolving agents that write procedures/memory notes from their own interactions and reuse them later are not restricted to the authorization context that produced the lesson, so learned behavior acts as "ambient authority." Measured with no attacker and no poisoned data (feedback rewards task completion only): on six open models (7B-32B), six generations of learning multiplied policy-denied disclosures to requesters outside the learning context by 1.7x-3.2x, with 59%-79% of the final increase already present after the first consolidation into memory notes. The proposed fix binds each learned artifact to the policy key of its originating episode (role, purpose, consent state); a derived artifact inherits the intersection of its parents' labels; a selector filters by label before ranking. At any key the agent never learned at, its prompt is then identical to the pre-learning prompt by construction: confined agents matched the pre-learning agent in all 3,672 comparisons outside the learned keys. Turning off the filter (keeping the learned libraries) restored the leakage; writing scope into the prompt without enforcing it removed only 30%-64% of the increase. Two preregistered studies (1,280 learning lineages) on two primary models, extended to larger models and real records (MIMIC-IV, PKDD'99 bank data). Confinement costs 2-8 points of raw task completion versus unconfined learning; counting only tasks completed without a denied release, confined learning matched or beat unconfined learning on both primary models.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical (two preregistered studies)
  - limitations: abstract only; open-weight models 7B-32B, not frontier closed models; the real-record extension (MIMIC-IV, PKDD'99) is described as a follow-up without its own quantified results in the abstract.
  - relationship to existing claims: a strong, mechanism-level addition to I-0013 (track provenance/authority on memory, not just content) — this is the first source in that cluster to show the leak occurs with *no attacker at all* (pure consequence of unscoped learning), and to demonstrate a working, measured fix (label-based confinement) rather than only diagnosing the gap. Complements Role Grounding Attack/ClawMMU (C-0123/C-0124, adversarial) and Epistemic Guard (C-0181, a lightweight implementation) by showing the same mechanism matters even absent an adversary.

## LayerLens relevance
- open question(s) touched: #7 (human control), general (context/memory scope). Strengthens I-0013 (already L2) with a non-adversarial instance of the risk and a quantified, working mitigation — relevant if LayerLens's own agent-under-test or any future cross-session memory capability is ever built.
