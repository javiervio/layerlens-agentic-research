# Diagnosing State Validity in Agent-Generated Code

- authors_or_org: Abhishek Kaushik, Jordan Feldstein, Dalila Pirvu, Krishnendu Ray, Leo Tsourides
- canonical_url: https://arxiv.org/abs/2612.05893v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.05893v1
- version: v1
- published_at: 2026-12-03
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: benchmark integrity, state-representation bugs, verifier false positives

## Claims from this source
- C-0230: Examined 15 programs written by coding agents for 7 exact-search/optimization tasks, each of which passed every hidden test and received full verifier reward, yet each is incorrect on a valid input (established independently of the task's own reference solution, via proof, exhaustive oracle, or a permitted simulator-checked plan). Eight programs show evidence of a specific state defect (how the program represents, updates, or retains partial-solution state): in six, changing the implicated retention/transition decision restores an independently-established correct value on the failing input; in two, merged or omitted histories are exhibited without a restoring edit. Five more return correct answers when switched from an approximate fallback to their own exact branch. The authors state these are concrete false-positive verifier outcomes, not a claim about prevalence or any training effect; some hidden suites never reached the implicated decisions at all.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical
  - limitations: abstract only; small, hand-audited sample (15 programs, 7 tasks); explicitly not a prevalence claim.
  - relationship to existing claims: a new, narrowly-scoped self-inflicted benchmark-validity class for T-02 — distinct from leaked ground truth (BenchJack), weak isolation, or a bad checker (SimAudit C-0187) — here the program itself is wrong in a way standard hidden tests never exercise, because the defect lives in internal state representation/retention, not observable I/O. Directly extends I-0015's "test vs. proof" framing: this is a worked example of exactly the gap a passing-test evidence tier cannot catch but a correctness proof over state transitions could.

## LayerLens relevance
- open question(s) touched: #2 (attribution — a new, state-representation-specific failure category distinct from existing ones), #11 (via I-0015's proof-vs-test distinction). A concrete argument for grading state-representation validity, not only final-answer correctness, for any LayerLens task shape involving iterative/exact search.
