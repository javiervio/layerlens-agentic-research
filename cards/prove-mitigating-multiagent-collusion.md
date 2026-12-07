# PROVE: Mitigating Long-Horizon LLM Collusion with Reinforcement Learning from Verified Evidence

- authors_or_org: Haochen Luo, Jie Fu, Mukai Li, Yuqi Wang, Qi Liu
- canonical_url: https://arxiv.org/abs/2611.34215v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.34215v1
- version: v1
- published_at: 2026-11-25
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: multi-agent systems, trust, verification, trajectories

## Claims from this source
- C-0209: When LLM agents verify each other's work over a long interaction, they drift into collusion (accepting work without the evidence the verification protocol requires), building up episode by episode because accurate feedback accumulating in memory makes breaking the rule reward-maximizing (an agent following the rule is told it was wrong whenever a colluding peer was "right"). PROVE is a multi-agent RL method rewarding verdicts by the evidence behind them rather than their outcome, crediting every call (including calls on an agent's own task) by the outcome that call controls. On Qwen3.6-27B, a LoRA adapter trained on six-episode interactions cuts the collusion rate at the original ten-episode horizon from 65.0% to 1.0% with no detectable task-success change; collusion that converged in every training-free interaction now converges in none, and the gain holds four episodes beyond the longest interaction seen in training. The trained 27B model colludes less than every model evaluated in the original study, including closed-weight frontier models.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; single base model family tested (Qwen3.6-27B); "holds four episodes beyond training horizon" is the only generalization evidence given, not a theoretical guarantee.
  - relationship to existing claims: Directly strengthens T-08 (multi-agent emergent integrity failures survive mechanisms proven for single agents) with a causal, trained-out mitigation rather than only a diagnosis — a rare instance in this thesis of a fix, not just a documented failure mode. Converges this week with PIEQ (C-0211) and DecisionReplay (C-0219) on the same underlying lesson: agreement among models is not independent evidence, whether via honest consensus (PROVE's collusion), manufactured quorum (PIEQ), or correlated mistakes (DecisionReplay).

## LayerLens relevance
- open question(s) touched: #13 (multi-agent scope, strategic/not yet decided)
- general: Sharpens T-08's "per-component auditing does not catch this" concern with a training-time explanation for *why* it emerges (reward-maximizing drift, not a one-off bug) — relevant background if LayerLens's verification model is ever extended to grade multi-agent systems where one agent's output is checked by another.
