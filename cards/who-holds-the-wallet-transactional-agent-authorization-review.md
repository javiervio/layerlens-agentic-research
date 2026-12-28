# Who Holds the Wallet? A Multivocal Review of Authorization and Recovery Disclosures in Transactional AI Agents

- authors_or_org: Apurba Bose, Sandip Nandi, Aishwarya Bose, Soovadeep Bakshi
- canonical_url: https://arxiv.org/abs/2612.30153
- discovered_url: inbox/arxiv/2026-W52.md (cs.SE)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2612.30153v1
- version: v1
- published_at: 2026-12-17
- retrieved_at: 2026-12-28
- source_type: paper (multivocal literature review)
- access_scope: abstract only (arxiv.org EGRESS_BLOCKED; no reachable mirror found this run)
- sections_read: abstract
- topics: transactional agents, payments authorization, failure recovery, evidence-quality grading

## Claims from this source
- C-xxxx (to be assigned): A multivocal review of public disclosures (37 core sources, 36 grey literature, 24 workflows across 23 organizations in payments/commerce/travel, Jan 2022-Dec 2026) finds pre-execution customer approval is the most-reported authorization mechanism (13/24 workflows), while checks on proposed actions (4) and input/output checks (1) are rarely reported; token/spending restrictions sit mainly in payment-network/wallet layers; failure response is mostly delegated to merchants/card networks; and no workflow reported reconciliation after an uncertain transaction outcome.
  - locator: abstract
  - evidence_label: Proposal or interpretation (a graded literature review, not a direct experiment) — but the dataset itself (coded, blind-double-graded disclosures) is closer to bounded empirical evidence about what is *disclosed*, not about what actually happens in production.
  - limitations: Grey-literature-heavy (36 of 37 sources); grades disclosure quality (D/P/NR/NA), not verified behavior. Of 38 claims coded, 27 describe capabilities only, 6 have an independently corroborated graded claim, zero have an independently verified transaction outcome, and no source reports a workflow-specific adversarial test rate. Authors explicitly frame the conclusion as "what organizations say their agents do, not how reliably the safeguards work."
  - relationship to existing claims: extends I-0006 (confirmations naming specific consequences) and I-0007/T-06 (remote-state recovery, specifically ACRFence's demonstrated replay/resurrection attacks on exactly this class of system — payment actions) with a systematic survey showing that, industry-wide, reconciliation-after-uncertain-outcome (the gap ACRFence and C-0100's four-obligation taxonomy both center on) is not disclosed by any of 24 real transactional-agent workflows surveyed. This is the first source in this knowledge base to survey authorization/recovery disclosure practice across a real industry vertical (payments/commerce/travel) rather than propose or audit a single mechanism.

## LayerLens relevance
- open question(s) touched: #6 (confirmations/consequences), #7 (human control and recovery) — directly: this is the closest external evidence yet to LayerLens's own Stripe system type's exact risk surface (an agent initiating a payment, issuing a refund, or changing a booking).
- Problem -> solution -> limits -> need -> alternative -> validation chain (PROTOCOL.md):
  - **Documented problem**: AI agents now prepare purchases, initiate payments, issue refunds, and change bookings with delegated financial authority; how authorization and failure are handled is a live software-engineering question with no industry consensus.
  - **Their solution (what's reported)**: Pre-execution, task-scoped approval ("agree to the job, not every step" — the same scope-level pre-authorization pattern as ContractWarden, C-0047) dominates industry disclosure; narrower per-action or input/output checks are rare.
  - **Known limits**: Failure handling is delegated outward (to merchants/networks) rather than owned by the agent platform; no workflow discloses reconciling an uncertain outcome; disclosures are self-reported capability claims, not adversarially tested or independently verified.
  - **Our users' need**: Devon (building a Stripe-backed environment) and Riley (a reviewer who must accept a claim about a transactional agent's safety) both need to know whether "approved once, agent completes the job" claims actually survive an uncertain/partial failure, not just a clean success path.
  - **LayerLens alternative (hypothesis, pending validation)**: LayerLens's Stripe system type and its trust-wall/attribution design are positioned to make exactly the gap this survey finds industry-wide (no disclosed reconciliation-after-uncertain-outcome) a first-class, demonstrable product capability rather than an undisclosed practice — worth a product check on whether a LayerLens Stripe-backed task today can simulate and show recovery from an ambiguous/partial payment outcome.
  - **The comparison that would validate it**: Construct or locate a LayerLens Stripe task with an injected ambiguous outcome (e.g., a payment whose confirmation is lost); check whether the product can show (a) what was authorized at the job level, (b) what the agent actually did, and (c) how reconciliation is handled — then compare that to this survey's 10-item reporting checklist (approval binding, externally enforced limits, reconciliation of uncertain outcomes, test conditions).
- Action: investigate — this is a strong external benchmark to check LayerLens's own Stripe-related recovery story against, and a ready-made 10-item disclosure checklist (released by the authors) worth adopting as a design-review instrument.
