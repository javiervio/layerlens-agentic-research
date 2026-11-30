# FinVeriQA: Financial Research Agents for Question Answering: Routing, Retrieval, MCP Tool Use, and Provenance-Aware Evidence Verification

- authors_or_org: Meenakshi Rajpurohit, Anna Phan, Ravikumar Komandur Narayanan, Gunanidhi Ramakrishnan, Nathan Howland
- canonical_url: https://arxiv.org/abs/2611.25071v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.25071v1
- version: v1
- published_at: 2026-11-18
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0184: LLMs write fluent financial analyses but miscompute ratios, recall stale prices, and route questions to the wrong tool with high confidence. FinVeriQA, an open-source multi-agent prototype over SEC filings and live market data, assigns each job to the component best suited to it: a compact typed-decision model (Laya) routes questions and screens out advice requests, Python computes every number, retrieval/tools fetch evidence, Mistral-7B writes a cited answer, a code validator checks cited IDs exist and numbers match computed notes, and an MCP server exposes the pipeline. Laya routed better than Mistral-7B (0.85 vs. 0.52 accuracy; overall 0.86 vs. 0.68, p=0.0003); Mistral-7B computed only 29% of 100 financial calculations correctly against 100% for Python; a live quote cut price error from 210% to 0.00%. Yet in a live case study, both agent answers passed validation while describing AMD sample data under NVIDIA's and Alphabet's names. A controlled upper-bound study (FinRank benchmark) explains why: when one figure in the shared evidence is corrupted, self-consistency stays confident (agreement 0.55-0.59 while accuracy falls 0.50->0.00), and a shared-evidence check (what the validator performs) catches only 35% of errors, while a check against the *original* passage catches 77% (p=5.96e-8); for a second model, 68% vs. 90%. The paper's own conclusion: verification must be independent of the evidence the writer saw.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; single live case study for the cross-entity naming failure; the FinRank upper-bound numbers are from a controlled corruption study, not a real production incident.
  - relationship to existing claims: A sharp, quantified, product-shaped validation of exactly why LayerLens separates graders/judges from the agent's own evidence trail: a validator that checks an agent's claim against the *same* (possibly corrupted) evidence the agent saw is a weak check (35-68% catch rate); checking against the untouched original source is far stronger (77-90%). Directly relevant to I-0014 (reviewer-facing attestation) and the grader design behind F-0002/F-0010 — a checker reading only what the agent read inherits the agent's own blind spot.

## LayerLens relevance
- open question(s) touched: #2, #11
- general: Adds a concrete financial-domain demonstration (close to LayerLens's own system-type shape) of "checking against the writer's own evidence is not enough" — a build caution for any LayerLens Judge/grader design that reads tool-call output rather than the original system-of-record state.
