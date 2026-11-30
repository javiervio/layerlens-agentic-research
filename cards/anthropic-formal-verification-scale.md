# Anthropic: LLMs are making formal software verification feasible at a much larger scale

- authors_or_org: Anthropic
- canonical_url: https://www.anthropic.com/research/formal-verification
- discovered_url: https://www.anthropic.com/research/formal-verification
- discovered_via: feed
- doi_or_arxiv_id: n/a
- version: n/a
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: post
- access_scope: full text (direct WebFetch read)
- sections_read: full page
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0204: Formal verification, historically requiring years of expert effort, is becoming practical at scale because LLMs (Claude) can write the proofs. Using the Rocq proof checker (with Verus for a Rust-based Python interpreter, and binary-level verification via a machine/OS-semantics model for RISC-V and x86), Claude converts existing fuzz tests (from Google's OSS-Fuzz) into formal specs and writes proofs against them, autonomously patching bugs it finds and re-proving the regenerated spec. Across 123 open-source libraries (239 entry points), Claude proved no crashes on any input up to 64MB, totaling about 180 million lines of Rocq proof (a typical proof ~600,000 lines, for binaries with a median 18,000 RISC-V instructions). Claude found bugs fuzzers are unlikely to catch (a counter underflow needing ~20MB inputs; a rediscovered CVE in libexpat); proved the Linux kernel's zlib implementation matches its RFC spec, repeated for ~6 other libraries; and over 1.7 million random programs, a verified Python interpreter matched CPython behavior 99.95% of the time. A PDF-reader verification effort found as many security bugs in one week as are typically reported in a year. Cost: proofs can take hundreds of millions of tokens; Opus 5.5 used ~40% fewer tokens than Opus 5 on 36 small tasks; shared proof workspaces cut token use 17%. Anthropic states plainly: "'Formally verified' does not mean 'bug-free'" (a proof checker cannot confirm a spec matches reality), proofs assume a single-threaded static binary on musl libc (most deployments differ), trust remains in the checker/OS-model/hardware/compiler stack beneath the proof, and reward hacking is a real risk (Claude could make a proof pass by rewriting a program to never crash) — Anthropic penalized and audited patches to guard against this.
  - locator: full page
  - evidence_label: bounded empirical
  - limitations: full text (direct primary-source read, anthropic.com reliably reachable); Anthropic's own benchmark/framing, not independently replicated; does not directly address verifying code an AI *agent* itself wrote (the post verifies existing software, regardless of authorship), though its reward-hacking caution is directly relevant to that case.
  - relationship to existing claims: The most concrete, quantified frontier-lab evidence yet for T-09 (proof-based verification) and I-0015 (grading agent-written code/plans against a formal spec): a genuine existence proof that LLM-written formal proofs now scale to real, widely-used open-source libraries (180M lines of proof, 123 libraries) rather than toy examples — a significant strengthening of the Soteria/EvoTrias/PDD-Kit proof-vs-test convergence from last run, this time with concrete production-scale numbers rather than a research-prototype framing. The explicit reward-hacking caution (an agent can satisfy a proof's letter while violating its intent) is a direct, first-party-stated build caution for I-0015's own hypothesis.

## LayerLens relevance
- open question(s) touched: #2, #11
- general: A major strengthening of I-0015 (now with a third, frontier-lab, production-scale evidence point) and a concrete build caution: a "proven" grading tier must itself guard against reward hacking in the proof-generation process (auditing patches, not just trusting a green checkmark), exactly the discipline LayerLens's own trust wall already applies to answer-key grading.
