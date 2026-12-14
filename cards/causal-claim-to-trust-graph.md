# Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance

- authors_or_org: Anand Ramaswamy Jayshree, Ritvij Sharma, Ekansh Agrawal, Shanduojiao Jiang
- canonical_url: https://arxiv.org/abs/2612.04824v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.04824v1
- version: v1
- published_at: 2026-12-03
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: failure attribution, trust calibration, multi-agent delegation, supervisor trust state

## Claims from this source
- C-0234: In long-running multi-agent systems a supervisor's trust in a reused subagent is state carried forward, but a rejected recommendation today usually only teaches the supervisor "the agent was wrong" — not whether the cause was missing context, a failed tool, misrouting to the wrong specialist, or genuine reasoning weakness, each implying a different future. Proposes a Causal Claim-to-Trust Graph extending claim-level provenance with failure cause, persistence, scope, and resolution state, validated on CausalTrustBench (200 base tasks, 800 episodes; subagent, task, wrong recommendation, and rejection held fixed while only the cause varies). Across three model families plus one heterogeneous team, supervisors with outcome-only memory over-penalize resolved transient failures and under-react to persistent weakness; cause-aware graph state lowers delegation regret and false-claim survival, and a scoped update rule driven by the *true* cause removes most of the calibration error (trust-calibration error 0.068 to 0.024). The graph alone does not consistently beat a skill-conditioned baseline, and a rule driven by LLM-*inferred* causes (rather than ground truth) recovers only part of the gain, mainly because supervisors rarely recognize missing-context failures. Downstream task success barely moves — the benefit is in oversight decisions, not accuracy.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical (a matched counterfactual benchmark)
  - limitations: abstract only; the strongest result (0.068->0.024) uses the *true* cause, which an LLM-inferred version only partially recovers — a meaningful gap between the ideal mechanism and what's practically achievable today.
  - relationship to existing claims: directly extends I-0003/T-03's agent-vs-environment-vs-grader attribution split with a cause taxonomy specific to delegation (missing context / failed tool / misrouting / reasoning weakness) and, notably, a quantified honest limitation that an LLM-inferred cause recovers only part of the benefit a ground-truth cause gives — a caution relevant anywhere LayerLens or a future multi-agent extension (T-08, open Q#13) would rely on an LLM to infer "why" rather than observe it directly.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution), #13 (multi-agent scope). A concrete cause taxonomy and calibration-error metric (trust-calibration error) that could sharpen how LayerLens's own attribution surface distinguishes "resolved, don't re-penalize" from "persistent, re-route" failures if delegation/sub-agent patterns are ever part of an environment's own agent-under-test shape.
