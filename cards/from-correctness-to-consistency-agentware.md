# From Correctness to Consistency: Redefining Reliability for the Agentware Era

- authors_or_org: Xue Qin, Mauricio Gruppi
- canonical_url: https://arxiv.org/abs/2611.27829v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27829v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0194: The rise of "vibe coding" has marginalized requirements analysis, letting unverified "make it work" assumptions accumulate into complex defects that evade standard testing. Absent a reliable ground-truth oracle, the authors advocate a paradigm shift from correctness verification to logic consistency, introducing Differential Logic Analysis (DLA), a framework using logical inference to detect internal contradictions across parallel and sequential development workflows. Preliminary simulations show DLA intercepts logic drift (contradictions, unspecified assumptions), offered as a new perspective on reliability assessment for the AI-assistant development era.
  - locator: abstract
  - evidence_label: proposal
  - limitations: abstract only; "preliminary simulations," no concrete detection-rate numbers given; a position/framework paper rather than a validated benchmark result.
  - relationship to existing claims: A conceptually distinct complement to T-01: where most of this knowledge base's reliability evidence is about run-to-run *behavioral* variance (pass^k, harness confounds), DLA targets *logical* consistency within a single agent-generated artifact when no ground-truth oracle exists at all — relevant to tasks LayerLens's own graders cannot answer-key-grade and must instead check for internal contradiction.

## LayerLens relevance
- open question(s) touched: #2
- general: A speculative but relevant framing for LayerLens's own state/judge graders when no answer key exists (e.g. an imported/user-built world per I-0008): checking an agent's output for internal logical consistency is a different, and possibly cheaper, evidence tier than either a passing test or a formal proof (I-0015).
