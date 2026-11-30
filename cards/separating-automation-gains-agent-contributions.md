# Separating Automation Gains from Agent Contributions in AI-Assisted Model Validation

- authors_or_org: M. Ahmadi Achachlouei
- canonical_url: https://arxiv.org/abs/2611.27094v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27094v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0197: LLM agents proposed for bank model validation get credited, in naive evaluations, with gains that actually come from digitized evidence and deterministic tests rather than genuine agent judgment. The paper proposes a staged architecture in which an LLM-free controlled workflow (P1) is both the fallback and the control arm for authorized agent tasks (P2), plus an attribution protocol that credits an agent only for faults P1 does not already report: it charges decoy false alarms, unnecessary actions, and endorsed developer assertions against the agent; counts invalid outputs as misses; folds newly automatable findings back into P1 with discovery credit; and fixes safety bounds and a break-even cost gate in advance. On a synthetic credit-scorecard harness, five scripted reference policies show why this matters: naive case accuracy (4/6) and pooled detection (3/5) tie four flawed policies together, whereas the protocol separates all five and credits only the reference policy with detection beyond P1. One fold-back round raises a P1-parroting policy's naive scores with no change to the underlying policy. A regression matrix of sixteen mutants covers nine ways earlier evaluation versions passed misleadingly. No LLM agent has yet been evaluated; the paper specifies a falsifiable pilot.
  - locator: abstract
  - evidence_label: proposal
  - limitations: abstract only; validated so far only on synthetic scripted reference policies, not yet on a real LLM agent (explicitly stated); domain-specific to bank model validation.
  - relationship to existing claims: A rigorous, directly-applicable methodology for T-01's harness/automation-confound concern, generalized from "which harness gets credit" to "which automatable control gets credit": a naive before/after comparison can be fooled by non-agent digitization gains the same way it can be fooled by harness choice (C-0044) or by data leakage (C-0166's self-learning-migration-agent audit). The P1-control-arm pattern is a concrete methodology any LayerLens attribution study (or a customer's own ROI claim about agent adoption) should apply before crediting an agent with a capability gain.

## LayerLens relevance
- open question(s) touched: #2
- general: A concrete control-arm methodology worth citing alongside C-0166 (the self-learning migration-agent leakage audit) as a second instance of "check a non-agent baseline before crediting the agent" — directly relevant to how LayerLens's own Insights/Evidence surface could help a customer distinguish an agent's genuine contribution from what deterministic automation would have delivered anyway.
