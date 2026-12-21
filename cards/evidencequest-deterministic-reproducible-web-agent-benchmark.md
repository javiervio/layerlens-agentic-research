# EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents

- authors_or_org: Nicholas Kluge Corrêa, Anna Höpfner, Aniket Sen
- canonical_url: https://arxiv.org/abs/2612.16826
- discovered_url: inbox/fulltext/2612.16826.md (discovery harvester, full text intended via ar5iv)
- discovered_via: feed
- doi_or_arxiv_id: 2612.16826v1
- version: v1
- published_at: 2026-12-10
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only (the fulltext fetch resolved to the plain arxiv.org abstract-landing page, not a rendered ar5iv body — the standing infra bug SOURCES.md tracks, confirmed again this run)
- sections_read: abstract (verbatim)
- topics: deterministic replayability, benchmark reproducibility, grader design, environment reproducibility

## Claims from this source
- C-NEW: EvidenceQuest is a benchmark of 120 Brazilian Portuguese web-agent tasks built around four requirements: capability isolation, evaluation verifiability, grader reliability, and environmental reproducibility. Tasks are woven from chains of evidence in long-lived public sources and filtered with closed-book probes (so an agent cannot answer from parametric knowledge alone); numeric answers are scored by a typed, deterministic grader with no LLM judge in the loop (99.0% agreement with human review on 300 audited answers); a frozen snapshot serves all tools offline so runs replay exactly. Across 26 models, scores range 0% to 99.2%, while 13 models without tools solve only 2.7% of attempts. Local (snapshot) and live scores correlate at r=0.99, yet live search endpoints can substantially affect performance regardless (degraded in 5 of 10 live runs, costing one model up to 15 points) — making live results less reliable and reproducible than the frozen snapshot. Reasoning yields mixed results: in 11 of 13 model pairs, a larger reasoning-generation budget degrades accuracy.
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — concrete named numbers on a released benchmark with harness/snapshot/traces published)
  - limitations: abstract only; a single-language (Brazilian Portuguese) benchmark, generalization to other languages/task domains untested; "99.0% agreement with human review" is reported for the paper's own typed deterministic grader specifically, not validated independently here.
  - relationship to existing claims: new, and an unusually clean, quantified demonstration of exactly LayerLens's own architectural bet — a frozen/deterministic environment plus a non-LLM, typed grader gives near-perfect reproducibility (r=0.99 local/live correlation) while live, non-deterministic tool access measurably degrades reliability even for the same tasks. This is independent, external corroboration for the "answer graders are reproducible and defensible" framing in LAYERLENS_CONTEXT.md's three-grading-mechanisms section, and for T-01/T-06's broader reproducibility arguments, now specifically isolating live-web-dependence as a reproducibility cost rather than a security or state-management one.

## LayerLens relevance
- open question(s) touched: #3 (deterministic replayability as a surface — a concrete, quantified example of what a frozen-snapshot environment buys in reproducibility terms, directly useful as external validation language for LayerLens's own deterministic-mint claim), #1 (comparability — "live search endpoints can degrade performance, costing one model up to 15 points" is a concrete reason two runs against a live vs. snapshotted environment are not directly comparable).
