# Phantom Success, Silent Failure: Auditing the Success Checkers of Simulated Manipulation Benchmarks

- authors_or_org: unknown (discovery-inbox HF Daily Papers entry)
- canonical_url: https://arxiv.org/abs/2611.25179
- discovered_url: inbox/discovery/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.25179
- version: v1
- published_at: date unknown
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the discovery inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0187: Simulated manipulation benchmarks label episodes success/failure using hand-written success checkers. Passing an expert demonstration only shows a checker accepts one way of completing a task; learned policies may stop after partial progress or complete it a different way, so a checker can accept an incomplete execution ("phantom success") or reject a valid one ("silent failure"). SimAudit, an LLM-based pipeline, analyzes a task's instruction and checker code to find scenarios where the two may disagree, recreates them in simulation, runs the original checker, then uses multi-view renderings to verify whether the observed behavior actually satisfies the instruction. Across RoboTwin 2.0, RoboCasa365, and RoboDojo, 183 simulated test cases produced the predicted checker verdict; visual verification and deduplication yielded 61 distinct defects across 49 tasks (40 phantom successes, 21 silent failures). Most RoboCasa365 defects accepted incomplete executions; most RoboDojo defects rejected valid executions; both error types were common in RoboTwin 2.0.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; three simulated-manipulation benchmark suites, a specific (robotics) domain; the LLM-based auditing pipeline's own false-positive/negative rate on the disagreement-scenario search is not stated in the abstract.
  - relationship to existing claims: A sixth independent instance of the BenchJack/HackDetect/Between-Spoilers-and-Guesswork/CyberGym (C-0183) lineage: a benchmark's own hand-written grading logic, not the agent, is the source of invalid verdicts, this time specifically a *checker* (closer to LayerLens's own deterministic Grader concept) rather than a leaked-ground-truth or isolation-weakness class.

## LayerLens relevance
- open question(s) touched: #2, #3
- general: Directly relevant to LayerLens's own answer/actions/state Grader design: a checker that only matches one "golden" way of completing a task will produce phantom successes and silent failures against any other valid solution path — worth a design-review check on whether LayerLens's own deterministic Graders tolerate valid-but-different solution paths, not only the minted answer key's literal trajectory.
