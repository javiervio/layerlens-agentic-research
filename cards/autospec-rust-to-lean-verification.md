# AutoSpec: Towards Verifiable Software Development via Automated Theorem Proving

- authors_or_org: Guchan Li, Hongning Wang
- canonical_url: https://arxiv.org/abs/2611.37395v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.37395v1
- version: v1
- published_at: 2026-11-27
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: verification, agent-written code, formal methods

## Claims from this source
- C-0210: AutoSpec is a Rust-to-Lean toolchain and 159-testcase benchmark (nine algorithmic domains) that extends translation-based formal verification to numerical algorithms, connecting program computation to Lean's mathematical abstraction, and is the first to decouple implementation from specification-proving so agent behavior on each can be evaluated separately. A systematic analysis of proof structure and agent behavior in this setting identifies structural reasoning and verification-specific knowledge acquisition as the key challenges for coding agents attempting to prove specifications of existing code, with concrete directions suggested for future "vericoding" systems.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; no pass-rate numbers for the coding agents tested were retrieved from the abstract; numerical-algorithm domain only (nine domains, 159 cases), not general-purpose code.
  - relationship to existing claims: A fourth independent source (after Soteria C-0161, Microsoft's PDD Kit C-0175, Anthropic's formal-verification-at-scale C-0204) converging on proof-based verification of agent-related code, and the first in this cluster to specifically separate "can an agent write correct code" from "can an agent prove existing code correct" as distinct skills — relevant to I-0015's own distinction between a Grader that tests and one that proves.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution), #11 (reviewer trust)
- general: I-0015/F-0015 — a further evidence point for a proof-based grading tier, and a specific methodological note (decoupling implementation from specification-proving) worth considering if LayerLens ever evaluates "did the agent prove this is correct" separately from "is the code correct."
