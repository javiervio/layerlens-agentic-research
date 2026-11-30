# Backtracking Agent Applications Security Incidents

- authors_or_org: Yicheng Cai, Taegyu Kim, Peng Liu
- canonical_url: https://arxiv.org/abs/2611.26525v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.26525v1
- version: v1
- published_at: 2026-11-19
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0199: When an agent-specific security incident occurs, analysts backtrack through trajectory logs (agent-functionality abstraction) and source code (app-code-execution abstraction) to identify the compromise entry point (CEP) and remediate, but app-specific function-call logs are often limited and the semantic gap between the two abstraction layers forces manual inspection of code for each CEP candidate. Origin, a backtracking tool, lets an analyst submit a small number of queries to identify CEPs existing tools cannot provide, via a cross-layer dependency graph (CLDG) connecting region-inferred functions (groups of agent functionalities) to variables in a low-level taint-propagation subgraph, plus an associated query language and a region-inference algorithm. Case studies on five popular agent applications across eight attack incidents show an analyst using Origin correctly identifies all the CEPs.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; five applications, eight incidents — a small case-study set; "correctly identifies all the CEPs" is the authors' own evaluation, not independently replicated.
  - relationship to existing claims: A concrete attribution tool bridging exactly the abstraction gap T-03 and I-0003 track: the trace (agent-functionality layer) and the underlying code/execution (app-layer) are different abstractions, and a tool purpose-built to connect them (rather than reading either alone) succeeds where existing tools fail — relevant background for LayerLens's own attribution surface if it ever needs to connect a trace-level failure back to a specific line of a system type's own integration code.

## LayerLens relevance
- open question(s) touched: #2
- general: A small but concrete existence proof that cross-layer (trace-to-code) attribution tooling is buildable and effective in a security-incident context, relevant to the deeper end of I-0003's attribution-as-a-location hypothesis.
