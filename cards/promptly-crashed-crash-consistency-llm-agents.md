# Promptly Crashed: Systematic Crash Consistency Testing for LLM Agents

- authors_or_org: Kangqi Zhang, Wentao Ni, Hejia Zhang, Jishen Zhao, Jinghan Sun
- canonical_url: https://arxiv.org/abs/2612.18011
- discovered_url: inbox/arxiv/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: 2612.18011v1
- version: v1
- published_at: 2026-12-11
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via inbox/arxiv/2026-W51.md)
- topics: environment lifecycle, crash consistency, checkpoint/rollback, sandbox reliability

## Claims from this source
- C-NEW: LLM agents dynamically synthesize ad-hoc, per-task file-write workflows rather than using hardened storage update protocols, so what a power failure or kernel crash leaves on disk is unstudied and not caught by traditional crash-consistency checkers, which lack agent-workload semantics to prune the huge crash-state space. PromptCrash is a cross-layer crash-consistency checking framework that traces agent execution across the file-system and agent-runtime layers, mapping each system call to its issuing tool call to prioritize and prune crash states. Across 767 tasks spanning four popular agent benchmarks and multi-agent team workloads, it identifies 185 crash-consistency bugs across Claude Code and Codex agents. Stronger LLMs trigger more bugs; durable snapshots remain vulnerable to crashes; multi-agent coordination protocols amplify failures.
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — concrete bug counts across named real agents/benchmarks, methodology not read in full)
  - limitations: abstract only; "durable snapshots remain vulnerable" is stated without the specific snapshot mechanisms tested; unclear whether findings generalize beyond the four benchmarks tested or to non-Linux-filesystem environment designs (e.g. LayerLens's own deterministic-mint, record-based architecture rather than a live writable filesystem).
  - relationship to existing claims: extends T-06 (environment-lifecycle convergence/checkpoint-rollback reliability) with a new, large-scale, directly-measured failure count on real production agents (Claude Code, Codex) rather than a research prototype — the "stronger LLMs trigger more bugs" and "durable snapshots remain vulnerable" findings are a concrete counter-data-point against any assumption that snapshot/checkpoint infrastructure alone solves reliability, worth weighing against this run's other finding (PicoVMs) that frames determinism as a largely-solved infrastructure property for container-image-based sandboxes specifically.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution — a crash-consistency bug is a distinct infrastructure-failure category separate from agent/policy/reasoning/evaluation failures), #3 (deterministic replayability — a crash mid-write is exactly the kind of non-determinism a reproduce affordance needs to survive), #5 (what "repeat a run" means — if crash state varies by what writes were in flight, two "identical" reruns can diverge for infrastructure reasons unrelated to model variance).
