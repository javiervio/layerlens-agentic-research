# Certified Taps: Private White-Box Monitoring for Agentic Supply Chains

- authors_or_org: Mark Chen, Andrés Fábrega, James Austgen, Samuel Breckenridge, Amy Zhao, Dani Vilardell et al.
- canonical_url: https://arxiv.org/abs/2612.31144
- discovered_url: inbox/arxiv/2026-W52.md (cs.AI)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2612.31144v1
- version: v1
- published_at: 2026-12-18
- retrieved_at: 2026-12-28
- source_type: paper
- access_scope: abstract only (arxiv.org EGRESS_BLOCKED; no reachable mirror found this run)
- sections_read: abstract
- topics: white-box monitoring, multi-provider agentic supply chains, cryptographic attestation, trusted execution environments

## Claims from this source
- C-xxxx (to be assigned): Frontier labs increasingly use white-box monitoring (introspecting model internals) for runtime safety, but modern agentic systems are assembled from components sourced from multiple providers who may not offer honest, untampered access to their own internals — so safety mechanisms across a multi-provider agentic supply chain are mostly black-box today. The authors introduce "certified taps" (CTs), a class of white-box monitoring mechanisms an agent/model provider can securely expose to a downstream relying user, carrying evidence that (1) the monitoring mechanism underwent a third-party evaluation in a protocol a cheating provider cannot subvert, and (2) the agent and its CT are deployed without tampering at runtime — while revealing no information about the agent/model's internals to the relying user (preserving the provider's confidentiality). They give a general-purpose framework for constructing a CT from any white-box monitoring mechanism, prove security in a cryptographic model, and demonstrate practicality using trusted execution environments (TEEs).
  - locator: abstract
  - evidence_label: Proposal or interpretation (a cryptographic design with a formal security proof and an experimental practicality demonstration, not a production deployment).
  - limitations: Abstract-only access; practicality demonstrated via TEEs specifically, so real-world adoption depends on TEE availability/trust assumptions the abstract does not detail; no numbers on overhead/latency given in the abstract.
  - relationship to existing claims: a new reference design for T-09 (cryptographic/proof-carrying verification as a structurally different alternative to re-execution-based trust), distinct from PCM (C-0117, inter-agent claim verification), Anthropic's provable inference/FlashProve (C-0148, model-identity verification), and CORDE (C-0141, accountable data disclosure) — this one specifically targets the multi-provider supply-chain trust gap (can a downstream user trust a provider's safety monitor without the provider revealing proprietary internals), a genuinely distinct sub-problem within T-09's cluster.

## LayerLens relevance
- open question(s) touched: #11 (the reviewer surface — what does a risk/compliance reviewer need to accept a claim without trusting the claimant) and #3 (deterministic replayability as a surface) adjacently — this is a cryptographic answer to a version of exactly the trust-without-exposure problem LayerLens's own attestation story (I-0014) addresses at the product-UX level.
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: A multi-provider agentic supply chain cannot verify a component's safety monitoring is real and untampered without that component's provider exposing proprietary internals — forcing either blind trust (black-box) or an unacceptable confidentiality tradeoff.
  - **Their solution**: Certified taps — a verifiable, confidentiality-preserving monitoring attestation construction, cryptographically proven secure and demonstrated via TEEs.
  - **Known limits**: TEE-dependent practicality (hardware trust assumptions); a cryptographic primitive, not yet a product; no numbers on cost/latency in what was read.
  - **Our users' need**: n/a directly — LayerLens's own environments and agents-under-test are not (today) a multi-provider supply chain in the sense this paper addresses, but Riley's reviewer persona (open Q#11) cares about exactly the same underlying problem (accepting a claim without trusting the claimant) at the product level.
  - **LayerLens alternative (hypothesis, pending validation)**: LayerLens's existing I-0014 hypothesis (reviewer-facing attestation, showing an evidence chain rather than a verified badge) is a simpler, non-cryptographic answer to a narrower version of the same problem (LayerLens itself is the trusted party generating the evidence, not a multi-provider chain) — this paper is useful background on how far the field is willing to go (full cryptographic proof) when the trust-without-exposure problem is harder (multiple mutually-distrusting providers), a ceiling LayerLens does not currently need to reach but is worth knowing about.
  - **The comparison that would validate it**: n/a directly actionable; worth a closer read if LayerLens's own system-type integrations ever involve a genuinely untrusted third-party component whose internals cannot be inspected.
- Action: do nothing for now (background context for T-09/I-0014; no direct product overlap established this run) — flag as a reference design if LayerLens's architecture ever needs to attest to a component it does not fully control.
