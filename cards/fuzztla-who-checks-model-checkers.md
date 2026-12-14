# Who Checks the Model Checkers: Hardened Testing of TLA+ Tools

- authors_or_org: Igor Konnov
- canonical_url: https://arxiv.org/abs/2612.06013v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.06013v1
- version: v1
- published_at: 2026-12-03
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: verify-the-verifier, formal verification tooling integrity, differential testing

## Claims from this source
- C-0235: As frontier AI tools adopt the TLA+ trifecta (TLC, Apalache, TLAPS) and Lean 4 for protocol verification, the verification tools themselves must be nearly bug-free: a bug can produce a false negative (misguiding AI-driven proof search) or, more seriously, a false positive (giving designers false confidence an attacker's AI can exploit). FuzzTLA runs differential testing between TLC and Apalache (and single-worker vs. multi-worker TLC for features Apalache doesn't support), combining property-based, mutation, and metamorphic testing with random graph generation. Running August-December 2026 while building the framework, the author found 110 issues: 4 parsing bugs in SANY (one a regression), 4 defects causing incorrect verdicts in TLC (one a race condition), 17 in Apalache, 21 in Manyan (one causing incorrect verdicts), 2 in the Java overrides of the TLA+ Community Modules, and 9 performance issues. The author states this work would not have been feasible for a single researcher in several months without frontier AI tools (Claude Code, OpenAI Codex, Moonshot Kimi were used to build the framework and triage findings).
  - locator: abstract, verbatim
  - evidence_label: bounded empirical (a real, dated bug-finding campaign by one researcher)
  - limitations: abstract only; single-author project; "AI tools made this feasible" is the author's own framing, not independently measured against a human-only baseline.
  - relationship to existing claims: extends the "verify the verifier" pattern (C-0046 Discriminating Fixture Coverage, C-0114 EnvOS's grader-integrity stress test, C-0198 Verify the Verifier's hardware-verification analogue) into formal-verification tooling itself — the layer I-0015's "proof-based grading tier" would ultimately have to trust. Directly relevant to I-0015's own build caution (Anthropic's reward-hacking caution, C-0204): a proof is only as trustworthy as the checker verifying it, and checkers have bugs too.

## LayerLens relevance
- open question(s) touched: #2 (attribution — a false-positive verification-tool bug is a new, specific failure category), #11 (reviewer surface, via I-0015's proof-based grading). A direct caution for I-0015/F-0015: if LayerLens ever ships a "proven" grading tier, the formal-verification tool itself needs the same scrutiny as any other grader, not blanket trust.
