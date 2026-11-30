# Knowing What You Know: A Trait Theory of Reviewer Value in Human-AI Cognitive Systems

- authors_or_org: Priyanka Sinha, Sugam Pandey
- canonical_url: https://arxiv.org/abs/2611.24932v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.24932v1
- version: v1
- published_at: 2026-11-18
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0186: When a capable model and a human reviewer cooperate on the same decision, which human still adds value? The authors argue it is governed by a single cognitive trait, metacognitive calibration (the alignment between a reviewer's behavioral confidence and their actual judgment correctness), not by activity, speed, agreement, or tenure. In a six-month production window of an AI-assisted accounting system (541,621 reviewer events, 483 reviewers): a purely behavioral expertise profile (fast, low-revision signature) inverts the ground truth, scoring an overconfident cohort (5.2% correction-survival rate) higher than genuine experts (99.2% correction-survival rate); reviewer quality is flat across tenure (the trait is not learned on the job); and applying the same calibration logic to the model itself, rather than only to humans, concentrates 92.5% of human review effort on genuine errors. The theory's stated boundary: under majority-vote aggregation, individual causal value is unidentifiable.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; a single production domain (AI-assisted accounting); the five-claim trait theory is stated as a framework the data supports, not independently falsified by a second domain yet.
  - relationship to existing claims: A sharp, large-N, real-production human-factor finding directly relevant to I-0014 (reviewer-facing attestation) and T-04: a reviewer's behavioral telemetry (speed, revision rate) is non-diagnostic of true value until gated by outcomes — a confident novice and a calibrated expert look the same behaviorally. The "apply the same calibration logic to the model" result (92.5% of effort concentrated on genuine errors) is a concrete mechanism for routing human attention that goes beyond a flat confidence threshold.

## LayerLens relevance
- open question(s) touched: #7, #11
- general: A new, product-relevant caution for any LayerLens surface that infers reviewer trust/expertise from behavioral signals (speed, agreement rate) rather than calibration against outcomes — directly actionable for I-0014's reviewer-facing attestation design and for how LayerLens might someday calibrate which human reviews get weighted more heavily.
