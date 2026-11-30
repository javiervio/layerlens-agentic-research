# System 1 agents: a method for local, reliable and fast agentic AI

- authors_or_org: unknown (discovery-inbox HF Daily Papers entry)
- canonical_url: https://arxiv.org/abs/2611.21053
- discovered_url: inbox/discovery/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.21053
- version: v1
- published_at: date unknown
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the discovery inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0190: Agentic AI could automate sensitive clinical-data analysis, but cloud LLMs expose patient data and local LLMs hallucinate, with an invented tool-call value propagating through every later step. The paper presents a method for local agents that call tools without generating text: a deterministic compiler turns each tool's schema and the request into multiple-choice questions whose options come from the request and the schema, then a one-pass decision model answers them. On 1,952 requests to 157 biomedical tools, the best System 1 agent chose the right tool (or correctly declined) for 97.0% of requests, ahead of all 18 tested local LLM-agent settings (best 95.2%); it filled 97.0% of 6,056 stated argument values; and no System 1 call contained invented content, versus 5.5-19.7% of LLM calls.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; a specific domain (biomedical tool-calling) and a narrow task shape (tool selection + argument filling via multiple-choice compilation, not open-ended generation); 18 local LLM comparisons but one domain only.
  - relationship to existing claims: A new, concrete entrant in T-05's decision-model cluster, distinct from Jev/Laya/OpenAI Decisions/etc. in that it targets *tool-call correctness with zero hallucinated arguments* rather than judging/grading a completed output — a relevant design pattern if LayerLens's own tool-routing layer (for any system type) could be compiled into a similarly typed, zero-hallucination decision rather than left to free-text tool-call generation.

## LayerLens relevance
- open question(s) touched: #2
- general: A new angle for I-0010/T-05: the decision-model pattern applied to tool selection and argument-filling itself (not only post-hoc judging), with a concrete zero-hallucination claim — worth comparing against Arize's confidence-gated tool-routing (C-0109) as a second, structurally distinct design for the same problem.
