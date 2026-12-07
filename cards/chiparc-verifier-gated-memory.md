# ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory

- authors_or_org: Kaili Wang, Ben Stoffelen, Alejandra Lopez de Aberasturi Gomez, Diederik M. Roijers, Ludovic Denoyer, Joyjit Kundu
- canonical_url: https://arxiv.org/abs/2611.37679v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.37679v1
- version: v1
- published_at: 2026-11-27
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: verification, attribution, memory, agent security (adjacent engineering domain — EDA)

## Claims from this source
- C-0216: ChipArc is an auditable multi-agent RTL (hardware design) framework where models propose designs and diagnose failures, but a deterministic controller verifies each candidate and promotes only strictly verified improvements, recording every decision for offline audit; a single verifier-gated global memory lets agents reuse one another's verified repair experiences (hypothesis, change, verifier-measured outcome) while excluding current-task and hidden assets like golden references. Using Kimi K3, ChipArc solves 89/92 tasks in CVDP's non-commercial agentic code-generation subset at the lowest mean cost per pass among evaluated systems, and a mean of 38/43 ChipBench Verilog tasks vs. 34 (ACE-RTL) and 27 (MAGE); an ablation shows shared memory raises repair coverage ~12%. Carrying the same discipline to physical optimization of a GCD/RSA accelerator, a bounded formal gate exposes a protocol bug that both the functional harness and a separate 24-test regression miss.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; EDA/hardware-design domain, an adjacent engineering field to LayerLens's own text/API agent-evaluation scope, included as deliberate cross-domain exploration; no independent replication.
  - relationship to existing claims: A further cross-domain instance of T-02's "keep the model outside the pass/fail decision" pattern (alongside Verify the Verifier/UVM scoreboards C-0198, PIEQ C-0211) — notable here because the deterministic controller's gate caught a real protocol bug that a conventional functional harness and a 24-test regression suite both missed, a concrete existence proof that an independent verifier catches what a test suite alone does not.

## LayerLens relevance
- open question(s) touched: #2 (attribution), #11 (reviewer trust)
- general: Deliberate cross-domain corroboration (10% exploration budget) for the "deterministic verifier stays separate from and authoritative over the agent" design LayerLens's own trust wall and Grader/Judge/Scorer split already embody — the formal-gate-catches-what-tests-miss result is a concrete, if adjacent-domain, data point for why LayerLens keeps mechanical grading load-bearing.
