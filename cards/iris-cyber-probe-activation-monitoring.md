# Monitoring Activations for Real-Time Detection of Cyber Misuse

- authors_or_org: (authors not listed in discovery-inbox excerpt)
- canonical_url: https://arxiv.org/abs/2611.37857
- discovered_url: inbox/discovery/LATEST.md (2026-W49, hf-daily signal); also present in inbox/arxiv/LATEST.md section list
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.37857
- version: v1
- published_at: 2026-11-27 (approx., per arXiv id)
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the inbox)
- sections_read: abstract
- topics: monitoring, agent security, verification, trust

## Claims from this source
- C-0221: Using a second LLM to check each step of an agentic interaction for harmful misuse adds significant inference cost and latency, often making it impractical. Iris Cyber Probe (ICP) is a small recurrent classifier reading a deployed model's own activations at every token, trained on over a million labeled chunks of agentic traces from automated red-teaming and vendors (labels identify harmful user requests and model assistance). ICP detects 93.1% of harmful test chunks vs. 72.7% for a Kimi K3 text-based monitor, calibrated to flag at most 5% of benign validation traces; integrated into vLLM and SGLang, it costs only a 0.6% reduction in output throughput at 64 concurrent users running on one additional GPU.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; cyber-misuse-specific labels (not a general harmful-action detector); trained and evaluated on the authors' own labeled corpus, not independently replicated; compares against one named text-monitor baseline (Kimi K3), not an exhaustive field of alternatives.
  - relationship to existing claims: A new mechanism for T-02's monitor-validity cluster (alongside Monitor-Validity Failures C-0068 and the Near-Zero-Monitor-Readout paper C-0045): an activation-level monitor substantially outperforming a text-reading LLM monitor at a fraction of the latency/cost, suggesting some of the "monitor missed it" failures this knowledge base tracks may be addressable by monitoring architecture choice (activations vs. text), not only better prompting of a text monitor.

## LayerLens relevance
- open question(s) touched: #2 (attribution), #7 (human control and recovery)
- general: Background evidence for the monitor-validity caution already noted under T-02/F-0002 — a cheaper, more accurate monitoring architecture exists for at least one misuse category, worth keeping in mind if LayerLens's own Judge graders are ever benchmarked against a lighter-weight alternative.
