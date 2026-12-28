# How Wise is making AI agents more autonomous while keeping payments secure

- authors_or_org: Arize (post by Eva Estrada-Adler, recapping a talk by Emil Chetty, Wise)
- canonical_url: https://arize.com/blog/wise-autonomous-ai-agents-payments-security/
- discovered_url: inbox/competitors/2026-W52.md (Arize feed)
- discovered_via: feed, content via WebSearch (arize.com remains EGRESS_BLOCKED to direct WebFetch, consistent with every prior run)
- doi_or_arxiv_id: n/a
- published_at: 2026-12-16
- retrieved_at: 2026-12-28
- source_type: post (vendor blog, real-company case study)
- access_scope: incomplete access (WebSearch summary only; the full post's complete list of safeguards was not retrievable)
- sections_read: n/a (search-summary only)
- topics: payment-agent authorization, job-level vs step-level approval, prompt injection defense, scope limits

## Claims from this source
- C-xxxx (to be assigned): Wise (a real payments company) is building an architecture where a customer approves a payment *job* once, and the agent chooses the steps needed to finish it, rather than approving every step ("We want them to agree to the job, not every step" — Emil Chetty, Wise). In a described scenario, an agent encountering a prompt injection claiming a supplier's payment details changed was blocked from making the injected payment across three supplier payments under this architecture. The post argues tool access alone should not authorize every action a tool supports — having access to a tool doesn't automatically mean an agent is authorized for everything that tool can do.
  - locator: WebSearch summary
  - evidence_label: Anecdotal signal (a single vendor's blog recap of a single company's conference talk) — treat the specific "blocked across three supplier payments" claim as a vendor-relayed anecdote, not an independently verified security result.
  - limitations: Not independently read in full; no numbers (attack attempts, block rate) given beyond the qualitative scenario; "Wise" here is the described customer, Arize is the publisher, so this is a secondhand account of a third party's practice, one more remove from primary than Arize's own first-party product posts.
  - relationship to existing claims: a real, named, non-hypothetical production instance of exactly the scope-level pre-authorization pattern ContractWarden (C-0047) already names as an alternative to per-action consequence preview — and a second, independent real-world data point (after this run's "Who Holds the Wallet?" survey, which separately finds pre-execution job-level approval is the dominant disclosed pattern across 24 surveyed transactional-agent workflows) for the same design choice, this time in a payments/money-transfer context closely analogous to LayerLens's own Stripe system type.

## LayerLens relevance
- open question(s) touched: #6/#7 (confirmations and consequence legibility, human control and recovery) — directly relevant to LayerLens's own Stripe system type design and to I-0006's distinction between scope-level pre-authorization and per-action consequence preview.
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: Approving every individual step of an agent's payment workflow is unworkable friction for the customer, but approving the "job" as a whole risks letting an injected or malicious instruction (e.g. a fake supplier-detail change) redirect a specific step within an otherwise-authorized job.
  - **Their solution**: Job-level approval (the customer authorizes the task once) combined with action-level scope limits (access to a payment tool does not imply authorization for every action that tool could perform) — catching the injected-payment scenario by scope, not by re-asking the customer at every step.
  - **Known limits**: Thin, vendor-relayed, single-scenario evidence; no adversarial test rate or false-negative/false-positive numbers given.
  - **Our users' need**: Devon (building a LayerLens Stripe-backed environment) needs a concrete, real-world reference design for exactly this tradeoff — job-level approval plus per-tool-action scope limits — directly applicable to how a LayerLens Stripe system type's own authorization model should be designed and evaluated.
  - **LayerLens alternative (hypothesis, pending validation)**: This is the same design pattern ContractWarden already named (C-0047) and "Who Holds the Wallet?" (this run) finds is the dominant disclosed industry practice — worth treating job-level-approval-plus-scope-limits as the converging industry default for payment-agent authorization, and checking whether LayerLens's own Stripe system type's task design and grading can represent and test exactly this pattern (does a task distinguish "the agent completed the authorized job" from "the agent exceeded its tool's authorized scope within the job"?).
  - **The comparison that would validate it**: A product check on whether a LayerLens Stripe task can be authored with a job-level authorization plus a tool-scope limit, and whether an injected-instruction scenario analogous to Wise's (a fake payment-detail change) would be caught by LayerLens's own grading today.
- Action: investigate — fold into I-0006/I-0007's evidence base as a second real, named industry instance (alongside this run's "Who Holds the Wallet?" survey) of job-level-approval-plus-scope-limits as the converging practical answer in payments specifically; worth a primary-source read if arize.com ever becomes reachable.
