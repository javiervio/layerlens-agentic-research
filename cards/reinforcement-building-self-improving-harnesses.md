# Reinforcement Building: Toward Self-Improving Harnesses for Defensive Software Security Agents

- authors_or_org: Amine Lbath, Aurelien Delaitre, Vadim Okun, Massih-Reza Amini
- canonical_url: https://arxiv.org/abs/2611.36559v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.36559v1
- version: v1
- published_at: 2026-11-26
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: harness engineering, reliability, agent security

## Claims from this source
- C-0215: Multi-agent harnesses for defensive-security agents are often tuned to a specific model version and transfer poorly (or regress) to a new model, and rebuilding a harness by hand for each model generation is impractical given release speed. Reinforcement Building (RB) automatically builds a defensive agent's harness for a given model: each round it runs the current harness on training vulnerabilities, grades every patch with an execution oracle, and an optimizer model proposes edits to agents, tools, delegation edges, and memory, validated and kept only if they strictly improve the harness, without updating any model weights. RB improves repair success rate of two open-weight models on three held-out benchmarks by 58-750% relative to the base harness (8.5-36.1 percentage points), outperforms the state-of-the-art harness builder ContraFix by 21% relative on SEC-bench for both models, and needs 7.4x fewer training episodes than RLVR to reach the same success rate on Gemma-4-31B.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; defensive-security/vulnerability-repair domain specifically; "strictly improve" is validated against training vulnerabilities each round, so cross-domain generalization of the built harness itself is not addressed.
  - relationship to existing claims: A further concrete instance of T-01's harness-as-first-class-engineering-artifact pattern, alongside HookEvo and HarnessMM (C-0195, C-0106) — this time with a working, weights-frozen automated harness-builder and a direct outperformance comparison against a named prior system (ContraFix), reinforcing that harness identity/version is something builders actively engineer, not just a comparability nuisance for auditors.

## LayerLens relevance
- open question(s) touched: #1 (comparability)
- general: I-0004/F-0003 — a further build caution: a harness can now change substantially, automatically, per model generation, without any weight update — a comparison view needs to pin the harness's actual configuration/version at the time of a run, not assume a harness name implies a stable artifact.
