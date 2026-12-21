# Authorizing Agent Tool Calls on Clean Model State

- authors_or_org: Xu Zheng, Shouwei Gao, Chao Shi, Zhuomin Chen, Weidong Zhu, Wenqian Dong et al.
- canonical_url: https://arxiv.org/abs/2612.15274
- discovered_url: inbox/arxiv/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: 2612.15274v1
- version: v1
- published_at: 2026-12-09
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via inbox/arxiv/2026-W51.md)
- topics: trust wall, indirect prompt injection, tool-call authorization, human/agent oversight

## Claims from this source
- C-NEW: Existing indirect-prompt-injection defenses in agent frameworks add the framework itself to the trusted computing base, forcing a hard choice: block all calls after the first untrusted read, ask the user about every call, or let a model judge each call over attacker-controlled text. Escrow is a reference monitor in the LLM serving layer (below untrusted agent frameworks) that tags every input token with its source and holds each side-effecting tool call once the session has read untrusted data; it releases the call only when a fork of the model state from *before* any untrusted read names the same call targets (e.g. email recipient, file path) as the live call, and asks the user otherwise. On AgentDojo and AgentDyn, including adaptive attacks, Escrow completes as many tasks as asking the user about every call, runs no attacker-supplied target without approval, and asks the user 15-19% less often, at within 12% of the strongest tuned serving baseline's throughput. One controller runs unchanged on stock SGLang, vLLM, and llama.cpp.
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — concrete benchmark numbers and named serving-engine implementation, methodology not read in full)
  - limitations: abstract only; relies on being able to cleanly identify "the targets of a call" from the user's original request alone, which may not generalize to tasks whose legitimate targets are discovered only after reading untrusted content (e.g. "reply to whoever sent the most recent email"); evaluated on two benchmarks (AgentDojo, AgentDyn), not a production deployment.
  - relationship to existing claims: a new, concrete reference-monitor design in the "declared isolation is not verified isolation" cluster T-02 already tracks (Connection Escrow C-0102, Tracekit Box, Ring-0/AaOS C-0113) — distinct from those by operating at the LLM-serving-layer/token-provenance level rather than kernel/network egress, and by targeting indirect prompt injection specifically rather than general sandbox escape. Complements this run's own AaOS-implementation card (see cards/aaos-ring3-os-kernel-for-llm-agents.md) as a second, lower-overhead mechanism in the same design family (a monitor below the agent framework, not inside it).

## LayerLens relevance
- open question(s) touched: #2 (failure attribution — a call blocked by Escrow is a clean "infrastructure/policy" layer failure, distinct from agent reasoning or environment-state failures), #7 (human control and recovery — the 15-19% reduction in user-asked rate is a concrete instance of a confirmation showing specific consequences rather than asking indiscriminately), #11 (reviewer surface — a token-provenance-tagged call log is a plausible attestation primitive).
