# Reliability Must Be A Protocol-Level Requirement of the Agentic Web

- authors_or_org: Vishesh Narayan, Faizan Wajid, Ashok Agrawala
- canonical_url: https://arxiv.org/abs/2612.16953
- discovered_url: inbox/arxiv/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: 2612.16953v1
- version: v1
- published_at: 2026-12-10
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via inbox/arxiv/2026-W51.md)
- topics: tools and protocols (MCP, A2A), reliability, evaluation, trajectory verification

## Claims from this source
- C-NEW: Prevailing agent communication protocols (e.g. MCP, A2A) use stateless, request-response interaction models that cannot prevent "false commitments" — an agent confidently commits an incorrect answer after a semantically corrupted tool response that passes transport-layer validation intact, invisible to the protocol itself. The authors implement the Agent Contract Protocol (ACP), a proof-of-concept session-layer design on three primitives (persistent context handles, structured error signaling, deterministic task bounds), and evaluate it against MCP across four published benchmarks (APPS, InterCode-Spider, SWE-bench Verified, TravelPlanner) under controlled semantic noise injection at the tool-output level. Across all benchmarks and noise levels, ACP achieves a false-commitment rate (FCR) of 0.000 (no committed output fails the execution oracle), while MCP's FCR ranges 0.27-1.00 depending on task difficulty, even at zero injected noise. Results hold across three model families (OpenAI, Anthropic, Google); more capable models achieve higher completion rates under ACP, suggesting the protocol channels capability rather than suppressing it.
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — concrete cross-model, cross-benchmark numbers for a proof-of-concept protocol extension; implementation details not read)
  - limitations: abstract only; "FCR of 0.27-1.00 even at zero injected noise" for MCP is a striking number that needs the paper's own definition of "semantic noise" and "execution oracle" to interpret correctly — could reflect this paper's specific noise-injection design rather than a universal MCP failure rate; a proof-of-concept protocol, not an adopted standard.
  - relationship to existing claims: new — directly on topic for PROTOCOL.md's named "tools and protocols (MCP, AG-UI, A2A)" scope area, a category this run's search vocabulary budget explicitly calls out and which recent runs have under-covered relative to environments/evaluation. Complements the existing A2A-delegation-authorization cluster (C-0140) and the general "declared isolation is not verified isolation" pattern (T-02) with a protocol-level reliability angle specifically (output verification independent of model intelligence) rather than an authorization/isolation angle.

## LayerLens relevance
- open question(s) touched: #1 (comparability — a protocol-level false-commitment rate is a new axis for judging whether two runs are comparable when the tool-calling protocol itself differs), #2 (failure attribution — a "false commitment" caused by corrupted-but-transport-valid tool output is a distinct infrastructure-failure category, separate from the agent's own reasoning), #11 (reviewer surface — a deterministic task-bound/execution-oracle check is a verification primitive a reviewer could inspect).
