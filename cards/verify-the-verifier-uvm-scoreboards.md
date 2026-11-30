# Verify the Verifier: Specification-Grounded LLM Cross-Checking for Bugs That Escape UVM Scoreboards

- authors_or_org: Ana E. Sanchez Villalobos, Michael D. Quinn, Aakash Tyagi, Minh D. Luu, David Kebo Houngninou
- canonical_url: https://arxiv.org/abs/2611.26588v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.26588v1
- version: v1
- published_at: 2026-11-19
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0198: A passing UVM regression (a hardware-verification test suite) shows a design agrees with the reference model on what the scoreboard checks, not that it meets the specification — bugs that pass every test yet violate the spec ("scoreboard escapes") survive mature testbenches. "Verify the Verifier" presents what the authors call the first framework whose LLM-based Anomaly Cross-Checker examines a *passing* regression's traces against the specification, rather than trusting the scoreboard's own pass verdict. Of 564 bugs inserted into four OpenTitan IPs, 68 are candidate scoreboard escapes (non-equivalent, exercised by the tests, yet passing); the framework confirmed 41 as genuine scoreboard escapes, with assertions failing on the buggy design and proven on the original.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; hardware/RTL domain (OpenTitan IPs), not directly transferable to agent-environment grading; 564 inserted (not naturally-occurring) bugs.
  - relationship to existing claims: A structurally direct parallel to LayerLens's own grader-integrity concern, in a different domain: a checker (the scoreboard/grader) can itself be the thing that's wrong, passing cases that violate the real specification; "verify the verifier" via an independent specification-grounded cross-check is exactly the discipline behind C-0046 (Discriminating Fixture Coverage) and EnvOS's (C-0114) grader-integrity stress-testing, here demonstrated concretely on a hardware-verification scoreboard rather than a software test suite.

## LayerLens relevance
- open question(s) touched: #2, #3
- general: Reinforces the existing "our own Graders need their own integrity audit, not just the agent's output" caution (T-02/T-03), with a cleanly quantified number (41 of 68 candidate scoreboard escapes confirmed) from an adjacent engineering discipline that has faced this exact problem for longer than software/agent evaluation has.
