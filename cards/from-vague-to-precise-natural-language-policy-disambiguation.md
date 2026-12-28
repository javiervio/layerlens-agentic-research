# From Vague to Precise: Natural Language Policy Disambiguation via Schema-Grounded Exploration

- authors_or_org: Wanyu Du, Sandesh Swamy, Min Bai
- canonical_url: https://arxiv.org/abs/2612.31243
- discovered_url: inbox/arxiv/2026-W52.md (cs.CL); also listed in inbox/discovery/2026-W52.md
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2612.31243v1
- version: v1
- published_at: 2026-12-18
- retrieved_at: 2026-12-28
- source_type: paper
- access_scope: abstract only (arxiv.org EGRESS_BLOCKED; no reachable mirror found this run)
- sections_read: abstract
- topics: natural-language policy authoring, ambiguity detection, schema-grounded translation, DSL enforcement

## Claims from this source
- C-xxxx (to be assigned): Natural-language policy authoring systems that translate policy statements ("Deny large refunds") into domain-specific-language rules for automated enforcement face inherent ambiguity (what counts as "large"?), which admits multiple valid interpretations yielding different enforcement outcomes. Most systems either commit to a single best-guess translation (risking silent misalignment with intent) or reject ambiguous input outright (safe but unhelpful). The authors introduce a two-stage system that detects ambiguous policies and generates schema-grounded candidate interpretations to guide users toward their intended meaning, evaluated via a new ambiguity taxonomy and a synthesized 2K-policy benchmark. Best-guess translation silently mistranslates 44.3% of ambiguous statements; direct rejection is safe but declines nearly all of them; their system holds mistranslation to 12.1% and recovers the intended interpretation for 84.3% of ambiguous statements, giving the highest net task utility (0.74 vs 0.53 for best-guess, 0.56 for rejection).
  - locator: abstract
  - evidence_label: Bounded empirical evidence (a constructed benchmark with a stated taxonomy and two credible baselines for comparison).
  - limitations: Abstract-only access; the 2K-policy benchmark is synthesized (schema-grounded data generation), not drawn from real deployed policies, so real-world ambiguity distribution may differ.
  - relationship to existing claims: a new, directly-on-point source for I-0006 (confirmations that name the specific consequence) — the "Deny large refunds" example is architecturally identical to a LayerLens Stripe-type environment's own ambiguous-policy risk, and the 44.3% silent-mistranslation rate for best-guess translation is a concrete number for exactly the failure mode I-0006's hypothesis (confirmations should name specifics, not accept a generic instruction) is meant to prevent at the point of *authoring* a policy, not just at the point of *confirming* an action.

## LayerLens relevance
- open question(s) touched: #6/#7 (confirmations and consequence legibility) — this paper addresses the upstream version of the same problem: ambiguity at policy-authoring time, before any single action's confirmation is even shown.
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: A natural-language policy like "Deny large refunds" is ambiguous (what counts as "large"?); committing to one interpretation silently risks misalignment with the author's actual intent, and rejecting ambiguous policies outright is safe but unhelpfully frequent.
  - **Their solution**: Detect ambiguity automatically and present schema-grounded candidate interpretations (e.g. "amount > $10,000" vs "amount > max_daily_amount") so the author can pick the intended one, rather than guessing or refusing.
  - **Known limits**: Synthetic benchmark; the taxonomy and candidate-generation approach's generalization to real, messier policy language is not established in the abstract.
  - **Our users' need**: Devon (building a LayerLens environment or task whose correctness criteria are authored in natural language) needs the same guarantee this paper targets — that an ambiguous authored rule doesn't silently resolve to an unintended interpretation baked into a grader or environment's logic.
  - **LayerLens alternative (hypothesis, pending validation)**: Unknown whether any part of LayerLens's own task/benchmark/grader authoring flow (e.g. authoring a Judge rubric or a policy-style grading criterion from natural language) currently resolves ambiguity silently (best-guess) versus surfacing candidate interpretations the way this paper's system does — worth a product check, since a silently-mistranslated grading criterion would be a self-inflicted, LayerLens-specific instance of V2-style ground-truth corruption (the benchmark's own stated "correct" answer being wrong by construction, echoing T-02's benchmark-integrity cluster).
  - **The comparison that would validate it**: Check whether LayerLens's own natural-language-to-grader-criteria authoring flow (if one exists) ever surfaces an ambiguity like this paper's "large refund" example, and if so, whether it silently commits to one reading or asks the author to disambiguate.
- Action: investigate — worth folding into I-0006 as new evidence, and worth a product check on whether LayerLens's own task/grader authoring has an analogous ambiguity-silent-resolution risk.
