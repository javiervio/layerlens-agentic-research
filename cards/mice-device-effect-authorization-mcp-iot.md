# Uncovering Device-Effect Authorization Inconsistencies in MCP-Based IoT Systems

- authors_or_org: Boyang Ma, Jinku Li, Ming Li, Jiasi Weng, Yue Zhang
- canonical_url: https://arxiv.org/abs/2612.05686v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.05686v1
- version: v1
- published_at: 2026-12-03
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: MCP authorization, tool-call vs. effect authorization gap, real-world vulnerability scanning

## Claims from this source
- C-0236: Names "device-effect authorization inconsistency": authorizing an MCP tool invocation does not necessarily authorize the resulting real-world device effect, because discrepancies in execution paths, operation semantics, and authorization states can produce unauthorized effects. MICE, an automated detection framework, recovers tool-to-device execution paths, builds policy-driven stateful test scenarios, and independently validates observed device effects against authorization policy. On 98 benchmark specimens across 8 authorization-issue families, MICE detects all 48 constructed defects with no false positives. Applied to 1,616 candidate GitHub repositories (1,524 successfully processed), it identifies 349 potentially vulnerable repositories; real-world BLE and MQTT case studies find device data can remain accessible beyond the requested collection window, and retained commands can reach subsequently connected devices.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical (a real-world repository scan plus a constructed benchmark)
  - limitations: abstract only; "potentially vulnerable" (349 repos) is a detection-framework finding, not independently confirmed per-repo in what was read; IoT/BLE/MQTT domain, not identical to LayerLens's own system-type shape.
  - relationship to existing claims: a new, specifically-named authorization-gap category for T-02 — distinct from tool-authorization (does the agent have permission to call the tool) versus effect-authorization (does the agent have permission for what actually happens once called). Parallel in shape to the SoK Trust Boundaries paper's "approval vs. what the wallet signs" gap (C-0231) and to I-0013's provenance/authority tracking — here the mismatch is between a protocol-level grant and a real-world side effect, at internet scale (1,524 repos scanned).

## LayerLens relevance
- open question(s) touched: #2 (attribution), #7 (human control — a confirmation authorizing a tool call is not the same as authorizing its actual effect). A concrete naming of a gap worth checking against LayerLens's own system types: does authorizing a tool call (e.g. a Stripe or Salesforce action) ever diverge from what the resulting record-level effect actually is?
