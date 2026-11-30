# Epistemic Guard: Out-of-Process MCP Receipt Proxying, Post-Turn Prose Supervision, and Provenance-Gated Memory for Tool-Using Autonomous Agents

- authors_or_org: Sean Maxwell
- canonical_url: https://arxiv.org/abs/2611.27095v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27095v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0181: MCP agents face three runtime verification gaps: action fabrication (prose narrates a tool effect that failed, timed out, or never ran), provenance collapse (unverified model prose or web text enters durable memory alongside executed tool outputs), and syndicated echo amplification (mirrored web pages satisfy multi-source corroboration from a single origin). Existing MCP firewalls inspect wire calls before execution; LLM-judge guardrails need multi-gigabyte VRAM without binding prose to receipts. epistemic-guard (v0.5.2) is an open-source, out-of-process stdio MCP receipt proxy (15 modules, 0 MiB GPU VRAM) that isolates Ed25519 signing keys out of process, writes RFC 6962 Merkle logs with receipt translation, checks post-turn prose on CPU with SHA-256-verified encoders, gates SQLite writes across 7 provenance domains, and collapses verbatim/lightly-edited wire-syndicated RAG mirrors. On conformance suites it rejects 100% of tampered receipts (200 Merkle leaves), passes official ingestion/export vectors, verifies 100% of 40 fault-injected wire calls with 0 key leaks across 100 concurrent appends, and blocks 100% of 100 unauthorized memory writes. Across 250 frozen-benchmark traces it reaches 93.2% accuracy at 17.9ms warm median CPU latency, beating 12-14B GPU judges by 6.4-6.8 points at 4.26-4.5x lower latency; on 60 live mcp-proxy traces it catches 96.15% of hazards.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; single-author, single open-source implementation; "official AER-1 ingestion vectors" and the receipt-translation scheme are not independently specified beyond the abstract; live-trace accuracy (76.67%) is notably lower than frozen-benchmark accuracy (93.2%), an unexplained gap.
  - relationship to existing claims: A genuinely concrete, open-source, independently-engineered mechanism combining three things this knowledge base has tracked as separate ideas: out-of-process credential isolation (T-02's credential-isolation cluster: Braintrust's Harbor, Modal's Sidecars, E2B Secrets), provenance-gated memory writes (I-0013's authorship/authority-tracking cluster), and signed, tamper-evident receipt logging (I-0014's reviewer-facing attestation cluster, alongside PCM's Merkle-log-backed proofs). A single lightweight tool spanning all three is a useful existence proof that these are not separate, expensive subsystems but can be unified cheaply (0 GPU VRAM, CPU-only).

## LayerLens relevance
- open question(s) touched: #2, #7, #11
- general: Strengthens I-0013 and I-0014 with a distinct, unusually concrete mechanism (CPU-only, open-source, adversarially tested) and adds a new angle to T-02's credential-isolation cluster (an out-of-process stdio proxy for MCP specifically, not a sandboxed-execution design).
