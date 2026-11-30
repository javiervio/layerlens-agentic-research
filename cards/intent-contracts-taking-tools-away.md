# Intent Contracts: Taking Tools Away from Agents

- authors_or_org: unknown (discovery-inbox HF Daily Papers entry)
- canonical_url: https://arxiv.org/abs/2611.24025
- discovered_url: inbox/discovery/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.24025
- version: v1
- published_at: date unknown
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the discovery inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0188: Intent contracts are an authorization interface for tool-using agents in which the planning model holds no tools: for each step it submits a short logged contract (a goal, a verbatim quotation of the user's words, and scope fields), code validates the contract, and a small trusted model checks it against the user's words and writes the tool call itself. Provided the validation/dispatch code is correct, every executed call is written by the trusted model, the planner's influence is confined to a contract logged before execution, and the trusted side decides how much of a request to carry out. Compared with two reviewer baselines (seeing only the user's words and the planner's command, vs. also seeing the planner's goal and a checked quotation) on three AmPermBench task families: when the planner adds unrequested work, contracts complete the user's actual task in 27/30 runs vs. 16/30 for the intent-visible reviewer, because a reviewer can only refuse a whole command while a contract can scope it. However, contracts do NOT reduce unauthorized actions and are statistically indistinguishable from blind review on that axis; once environment terms are clarified, every tested condition that changes state hits a wrong target in 40-49% of runs — the planner's choice of *object* for an ambiguous reference, which no trusted model here can see the environment well enough to check. Telling the executor to decline when unsure does not fix this.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; one model pairing (gpt-6.1-terra planner, GLM-5.3-Flash trusted model); benign over-reach only, not adversarial planners; the core negative result (40-49% wrong-target rate persists regardless of mechanism) is explicitly unresolved by the paper's own proposal.
  - relationship to existing claims: A genuinely new, structurally distinct answer to T-04's open question, closer to ContractWarden (C-0047, scope-level pre-authorization) than to a per-action consequence-preview confirmation, but at a finer grain (per-step, goal-scoped, not task-scoped): the trusted executor, not the planner, writes every tool call. The honestly-reported negative result (does not reduce unauthorized actions; wrong-target rate persists) is itself valuable: splitting "who decides scope" from "who writes the call" does not, by itself, solve ambiguous-reference grounding in the environment.

## LayerLens relevance
- open question(s) touched: #7
- general: A new mechanism for I-0006 (a fourth or fifth structurally distinct pattern alongside ContractWarden's upfront contract and Soteria's verified-plan guidance), but its honestly-reported limitation (wrong-target selection persists at 40-49% regardless) is itself a sharp caution: splitting authorization from tool-writing does not resolve ambiguous-object grounding, which any LayerLens confirmation/consequence-preview design would also need to solve separately.
