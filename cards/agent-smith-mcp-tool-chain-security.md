# Agent Smith in Action: Internet-scale, Automated Security Analysis of MCP Tools

- authors_or_org: Mingming Zha, Ying Li, Yuan Tian, XiaoFeng Wang
- canonical_url: https://arxiv.org/abs/2611.36552v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.36552v1
- version: v1
- published_at: 2026-11-26
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: tools and protocols (MCP), trust, agent security, environments

## Claims from this source
- C-0208: SCAN-MCP is a tool-chain-aware security framework for MCP servers that combines LLM-assisted tool-handler mapping, static slicing, source/sink inference, and inter-tool dependency-graph construction to find exploitable chains that arise from how independently-developed tools compose at run time (via files, shared state, parameters, conversational context) even when each individual tool looks benign — a class invisible to conventional source-level call-graph analysis. Across a corpus of 10,121 MCP servers (90,200 tools), SCAN-MCP produced 27,123 findings, 8,422 of them tool-chain reports (31.05%). On a stratified 100-server subset, analysts confirmed 105/130 single-tool reports and 19/20 tool-chain reports (82.67% overall precision, the highest among evaluated analyzers); a sink-only control reproduced zero of the 19 confirmed tool-chain cases.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; precision figures are from a 100-server stratified sample, not the full 10,121-server corpus; "confirmed" means analyst-validated in an isolated sandbox, not independently re-audited by a third party.
  - relationship to existing claims: A new, large-scale instance of T-02's trust-collapse pattern, applied specifically to tool *composition* rather than a single tool's own description/schema (the SchemaShield-Lite/SkillBridge/interface-drift cluster under I-0009) or ground-truth/credential leakage. The "benign tools, exploitable chain" framing is structurally close to PIEQ's point (C-0211, this run) that agreement/composition among individually-trusted components is not itself a safety property.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution), #7 (human control and recovery)
- general: I-0009/F-0009 — a build caution that auditing a system type's tool surface for agent-actionable error messages (SchemaShield-Lite, TokenEconomizer) is necessary but not sufficient; a tool surface composed of individually-safe tools (as LayerLens's own Salesforce/Linear/Stripe/Gmail system types are) can still expose an exploitable chain invisible to single-tool review. Worth a design-review note if LayerLens's own system types are ever audited for tool-to-tool interaction risk, not only per-tool description quality.
