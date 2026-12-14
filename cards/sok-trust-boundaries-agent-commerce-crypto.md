# SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets

- authors_or_org: Shengwei You, Aditya Joshi, Andrey Kuehlkamp, Jarek Nabrzyski
- canonical_url: https://arxiv.org/abs/2612.03456v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.03456v1
- version: v1
- published_at: 2026-12-02
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: fact-binding across protocol hand-offs, agent payments, provenance/witnessing

## Claims from this source
- C-0231: Studies whether any party checks that an agent commerce protocol's purchase approval (merchant, price) matches what a crypto wallet actually signs (an address, a token amount), across 6 protocol combinations spanning AP2, ACP, TAP, and x402, from 41 specification/code files at exact versions. Defines a payment fact as "bound" when a party with authority states it, every hand-off preserves or checks it, it cannot change before transfer, and an independent witness exists; a fact that fails is unbound, unobserved, stale, or unwitnessed. Finding: only 4 of 29 fact classifications are bound, and none of the four combinations carrying a payee address binds it. In the AP2-x402 sample, the code library drops the merchant's payee address from the user's mandate; synthetic checks that stopped before signing showed selected provider code preparing a configured address and fixed amount instead. A pre-registered prediction (made before reading the files) that 20 of 22 further x402 scheme files leave the payee to the server was confirmed. Of 201 literature/incident entries reviewed, 139 fit one of the four failure modes. Local tests (4,096 recipient-gate cases, 3,456 model judgments) show deterministic comparison rejects mismatched recipients while model judges still miss some substitutions even when given the approved payee.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical (a systematic code/spec audit, pre-registered prediction included)
  - limitations: abstract only; scoped to named commerce protocols/wallet combinations as of the versions audited; "model judges miss substitutions" is reported without exact miss rates in the abstract.
  - relationship to existing claims: a sharply quantified new instance of T-02's "trust the fact, not the badge" pattern (parallel in spirit to CORDE's declared-disclosure log, C-0141, and PCM's proof-carrying claims, C-0117) — here applied to live money movement, with a concrete, damning number (4/29 facts actually bound) and a direct demonstration that an LLM judge is a weaker check than deterministic comparison for exactly this class of substitution.

## LayerLens relevance
- open question(s) touched: #2 (attribution), #7 (human control — a confirmation that doesn't bind the actual payee is a consequence-legibility failure, relevant to I-0006), #11 (reviewer surface). Directly useful precedent if LayerLens's own Stripe system type ever needs to reason about what "the confirmed action" actually binds versus merely displays.
