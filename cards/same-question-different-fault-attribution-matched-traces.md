# Same Question, Different Fault: Testing Agent Failure Attribution on Matched Traces

- authors_or_org: Mehmet Murat Huyut
- canonical_url: https://arxiv.org/abs/2612.30344
- discovered_url: inbox/arxiv/2026-W52.md (cs.SE)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2612.30344v1
- version: v1
- published_at: 2026-12-18
- retrieved_at: 2026-12-28
- source_type: paper
- access_scope: abstract only (arxiv.org EGRESS_BLOCKED; no reachable mirror found this run)
- sections_read: abstract
- topics: failure attribution, trace-reading, matched-trace controls, multi-agent (Who&When benchmark, Magentic-One)

## Claims from this source
- C-xxxx (to be assigned): Using 339 pairs of Who&When Pro traces that share the same question and actor sequence but differ only in injection position, an LLM evaluating one trace at a time locates individual injected faults 73.8% (Gemma), 70.4% (DeepSeek), 54.8% (GLM) of the time, but locates *both* injections in a matched pair only 56.6%/49.3%/29.8% of cases; pair-success rates fall within the 95% reference range obtained by shuffling hits while holding individual accuracy fixed, and in an exploratory analysis of Magentic-One traces, one model's apparent gain on paired cases appears only when the marked actor itself changes between the pair — evidence that pair success is largely explainable by per-item accuracy and framework/actor identity rather than genuine cross-conversation reasoning.
  - locator: abstract
  - evidence_label: Bounded empirical evidence (a controlled, matched-pair design with a reference-shuffle null, though single-source and abstract-only access here).
  - limitations: Abstract-only access, not independently verified beyond what is stated; a supervised classifier also solves many pairs by scoring messages individually, which the authors themselves cite as evidence that "pair success alone offers limited evidence a model reasoned across the conversation" — a self-reported null result, strengthening rather than weakening the paper's own skeptical framing.
  - relationship to existing claims: a new, sharply-designed instance of T-03's core claim (attribution tooling needs testing, not assumed to work) and directly parallel to C-0155 ("Verification Transport," a verifier's correct judgment failing to survive trace abstraction). This paper's matched-pair/shuffle-null design is a methodologically stronger instrument than most of T-03's existing cluster for isolating "does the model actually locate the fault" from "does the model's baseline per-item accuracy alone explain apparent cross-trace success."

## LayerLens relevance
- open question(s) touched: #2 (failure attribution in the UI) — directly: this is a methodological template for testing whether an attribution mechanism (human, LLM judge, or LayerLens's own attribution surface) is doing real diagnostic work versus reproducing a base rate.
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: It is easy to believe a model (or a product's own attribution surface) "locates the fault" from aggregate hit-rate numbers alone, when in fact the apparent success may be explainable by per-item base accuracy and shuffle-equivalent chance, not genuine cross-trace reasoning.
  - **Their solution**: A matched-pair design (same question/actors, different injection position) plus a reference-shuffle null that preserves individual accuracy — a rigorous way to isolate "real pairwise reasoning" from "coincidental per-item success."
  - **Known limits**: Tested only on LLM-judge-style attribution, not on a backend-truth attribution system like LayerLens's own; small, specific benchmark (Who&When Pro, Magentic-One).
  - **Our users' need**: Devon and Evan need confidence that LayerLens's own attribution-as-a-location feature (F-0002) genuinely diagnoses *why* a failure happened, not merely correlates with surface features of the trace that a shuffle-null would also explain.
  - **LayerLens alternative (hypothesis, pending validation)**: LayerLens's attribution is backend-truth-derived (the environment knows what actually happened), not inferred from reading a trace the way this paper's LLM judges are — so this specific failure mode (attribution success explainable by chance/base-rate) should not directly apply. Worth confirming explicitly as a differentiator: LayerLens's attribution claim rests on ground truth, not on an LLM's read of a trace.
  - **The comparison that would validate it**: If LayerLens ever exposes an LLM-based attribution/judge layer (distinct from the deterministic/backend attribution), apply this paper's matched-pair-plus-shuffle-null method to it before trusting its apparent accuracy.
- Action: investigate — primarily as a methodology to borrow (the matched-pair/shuffle-null test) for validating any future LLM-based attribution component, and as a citable caution that attribution accuracy numbers can mislead without this kind of control.
