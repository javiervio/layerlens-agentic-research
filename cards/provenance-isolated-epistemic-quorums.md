# Provenance-Isolated Epistemic Quorums: Execution-Bound Evidence Certification and Plausible-World Safety Gating in Agentic Control Planes

- authors_or_org: Jun He, Deying Yu
- canonical_url: https://arxiv.org/abs/2611.32032v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.32032v1
- version: v1
- published_at: 2026-11-24
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: trust, verification, attribution, agent security, infrastructure

## Claims from this source
- C-0211: PIEQ is an execution-bound certification layer for agentic infrastructure-operations control planes that keeps every LLM strictly outside the trusted computing base, on the grounds that "agreement among large language models is not physical evidence for mutating production infrastructure" because generative models share pretraining priors and conform to peer rationales during deliberation, so voting ensembles correlate errors instead of providing independent fault tolerance. It unifies assumption-based truth maintenance, physical provenance isolation, control-theoretic safety shielding, and concurrency governance around three obligations (certify diagnostic preconditions from disjoint physical failure domains; gate mutations across all unrefuted fault worlds, falling back to read-only probes under ambiguity; bind admission certificates to target execution via snapshot barriers and freshness/capability checks). Across formal guarantees, automated etcd fault suites, frozen benchmarks, and live model runs, PIEQ achieved zero within-assumption unsafe admissions and zero false-precondition commits on a physical PostgreSQL/Patroni cluster, converting occasional agent proof omissions into recoverable false blocks rather than unsafe actions.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; authors explicitly flag all benchmarks as author-labeled, live model snapshots as unpinned, and full-contract physical failover promotion plus multi-host hardware fault isolation as open work — a notably candid self-caveat.
  - relationship to existing claims: A concrete, adversarially-tested instance of T-02's "keep the model outside the trusted computing base" principle, applied to infra-ops control planes rather than benchmark grading — structurally the same instinct as LayerLens's own trust wall (seed/knobs never agent-visible), here generalized to "model agreement is not evidence." Converges this week with PROVE (C-0209, collusion drift) and DecisionReplay (C-0219, correlated model errors) on the same point from three different angles.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution), #11 (reviewer trust)
- general: I-0003/F-0002 — a reference design for exactly the "keep the agent/model outside the trust boundary that decides pass/fail" principle the trust wall already embodies, here with a named three-obligation structure (precondition certification, mutation gating, execution binding) that could sharpen how LayerLens explains the trust wall's own guarantees to a reviewer (open Q#11).
