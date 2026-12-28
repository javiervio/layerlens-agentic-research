# Should the Gate Read the Agent's Explanation? A Pre-Registered Test of Correlated Failure in LLM Action Gates

- authors_or_org: Mariyam Mohamed Ayoob
- canonical_url: https://arxiv.org/abs/2612.29776
- discovered_url: inbox/arxiv/2026-W52.md (cs.SE)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2612.29776v1
- version: v1
- published_at: 2026-12-17
- retrieved_at: 2026-12-28
- source_type: paper (pre-registered experiment)
- access_scope: abstract only (arxiv.org EGRESS_BLOCKED; no reachable mirror found this run)
- sections_read: abstract
- topics: action gates, LLM-as-gatekeeper, correlated failure, confirmations, pre-registration

## Claims from this source
- C-xxxx (to be assigned): A pre-registered experiment (600 synthetic operations decisions, 445 correct / 155 wrong) tests whether a second LLM "gate" placed in front of an agent should see the agent's own explanation before approving/blocking an action, under three conditions (action only; action + unedited explanation; action + explanation + a distrust warning) and two gate configurations. For the confirmatory configuration (A), showing the explanation caused no observed increase in misses (0/155 both conditions) and no statistically supported change in false blocks (3 vs 4 of 445). For the lower-cost exploratory configuration (B), misses rose from 4 to 14 of 155 when shown the explanation (all unnecessary clarifying questions; the 95% CI crosses zero). Both configurations blocked all 28 wrong approvals under every condition. A post hoc check found the miss increase concentrated entirely in cases with an ambiguous record field; the distrust warning did not reliably help; and re-running identical inputs flipped up to 5.7% of verdicts.
  - locator: abstract
  - evidence_label: Bounded empirical evidence (pre-registered, two gate configurations, explicit confidence intervals reported).
  - limitations: Synthetic operations decisions, not a real production agent pipeline; the headline "no correlated failure" result holds only for the confirmatory (more capable/expensive) gate configuration, not the cheaper exploratory one; effect sizes for configuration B are noisy (CI crosses zero); retest instability (5.7% verdict flips on identical inputs) is itself a notable finding independent of the main question.
  - relationship to existing claims: directly tests a design question this knowledge base's I-0006 cluster has approached only adjacently (ContractWarden's scope-level contract, C-0047; the "should a confirmation show the agent's own claim" question implicit in C-0022's "claims stored beside verdicts, never used as evidence" design). This is the first source to run a controlled, pre-registered test of exactly "does showing the agent's explanation to its own approval gate correlate the gate's failure with the agent's," with a nuanced answer: not for the stronger gate, yes (modestly, concentrated in ambiguous-data cases) for the cheaper one.

## LayerLens relevance
- open question(s) touched: #6/#7 (confirmations and consequence legibility, human control and recovery) — directly relevant to the design of any Judge/Scorer or gate that reviews an agent's proposed action before execution.
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: When an LLM gate checks an agent's proposed action, showing the agent's own rationale could either help (more context) or hurt (a plausible-sounding wrong rationale could pull a correlated-failure gate into the same mistake).
  - **Their solution**: Empirically test it, pre-registered, across two gate strengths and three explanation-visibility conditions, rather than assume either direction.
  - **Known limits**: The answer is gate-configuration- and data-ambiguity-dependent, not a universal rule — "it depends" is the actual finding, with a concrete predictor (ambiguous record fields) of where it depends.
  - **Our users' need**: Evan and Riley need to know, if LayerLens's own Judge/Scorer or any future gate-style grader ever reads an agent's self-reported rationale, whether doing so risks correlated failure — and this paper gives a concrete test design and a concrete risk factor (data ambiguity) to check for.
  - **LayerLens alternative (hypothesis, pending validation)**: LayerLens's existing "claims stored beside verdicts, never used as evidence" design (C-0022) already avoids feeding an agent's self-report directly into a grading decision for the deterministic Graders; the open question is whether any LLM Judge/Scorer ever does read the agent's own rationale as part of its verdict, and if so whether that creates the correlated-failure risk this paper measures.
  - **The comparison that would validate it**: A product check on whether any LayerLens Judge/Scorer prompt includes the agent's own stated rationale as input; if so, run this paper's design (vary explanation visibility, measure miss/false-block rates, specifically on records with ambiguous fields) against a real LayerLens environment.
- Action: investigate — a concrete, citable, methodologically strong design question and test instrument for any future gate/judge mechanism; also worth noting the retest-instability finding (5.7% flip rate on identical inputs) as a general caution for any LLM-based grading component's reproducibility claims.
