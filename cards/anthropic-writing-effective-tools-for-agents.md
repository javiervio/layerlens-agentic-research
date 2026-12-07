# Anthropic: Writing effective tools for AI agents

- authors_or_org: Anthropic
- canonical_url: https://www.anthropic.com/research/writing-tools-for-agents
- discovered_url: inbox/reference/LATEST.md (2026-W49)
- discovered_via: feed (reference-inbox harvester), confirmed via direct WebFetch
- doi_or_arxiv_id: n/a
- version: n/a
- published_at: 2026-11-29
- retrieved_at: 2026-12-07
- source_type: post
- access_scope: full text (direct primary-source read via WebFetch; anthropic.com reliably reachable)
- sections_read: full post
- topics: tools and protocols, agent-actionable interfaces, evaluation

## Claims from this source
- C-0222: Tools for AI agents are "a new kind of software which reflects a contract between deterministic systems and non-deterministic agents," needing a build loop of prototype -> evaluate -> analyze -> collaborate (generate many realistic multi-tool-call tasks, each with a verifiable outcome; read transcripts for confusion; let Claude refactor tools/descriptions against held-out test sets). Concrete design principles: (1) choose the right tools — "more tools don't always lead to better outcomes," consolidate multi-step work (e.g. `schedule_event`) and replace low-level listings (`list_contacts`) with purposeful search (`search_contacts`); (2) namespace tools by service/resource, since prefix vs. suffix naming has non-trivial, model-varying effects; (3) return meaningful context — resolving UUIDs to semantic names "significantly improves Claude's precision in retrieval tasks by reducing hallucinations," and an optional `response_format` (concise/detailed) can cut token use by roughly two-thirds (72 vs. 206 tokens in a Slack example); (4) optimize token efficiency via pagination/filtering/truncation with actionable (not opaque) error messages; (5) prompt-engineer descriptions/specs as for a new hire, with unambiguous parameter names and strict schemas. Concrete worked examples: precise tool-description refinements helped Claude Sonnet 3.5 reach SOTA on SWE-bench Verified; fixing a web-search tool's description stopped Claude from needlessly appending "2025" to queries, which had been biasing results; held-out test-set charts show Claude-optimized Slack/Asana MCP servers can exceed expert-written ones (no exact percentages given).
  - locator: full post
  - evidence_label: documented capability
  - limitations: full text (direct primary-source read); Anthropic's own practitioner guidance, not an independently-run study; several numeric claims (the Slack 72-vs-206 token example, the SWE-bench description-refinement result) are illustrative worked examples, not a controlled comparison across many tools; "Claude-optimized exceeds expert-written" is qualitative (a chart), not a reported percentage.
  - relationship to existing claims: The single most concrete, first-party, mechanism-level validation yet for I-0009's hypothesis (agent-actionable tool surfaces materially change recovery/accuracy) — gives five specific, actionable design principles (tool selection, namespacing, meaningful context over raw IDs, token efficiency, description quality) that generalize the error-message-specific finding from C-0018 (MCP error messages) into a full tool-design discipline, directly from the frontier lab whose own models this knowledge base's other evidence (Harbor+Phoenix, SchemaShield-Lite, SkillBridge, Agent Smith/SCAN-MCP) keeps testing against.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution), #7 (human control and recovery)
- general: I-0009/F-0009 — a ready-made, first-party design checklist (choose the right tools; namespace; return meaningful names not raw IDs; manage token budget with actionable truncation; write descriptions like onboarding a new hire) directly applicable to auditing LayerLens's own shipped system-type tool surfaces (Salesforce, Linear, SEC EDGAR, Stripe, Gmail) for exactly the failure mode this idea already targets — the strongest evidence yet this is worth an internal audit, not only a research-literature pattern.
