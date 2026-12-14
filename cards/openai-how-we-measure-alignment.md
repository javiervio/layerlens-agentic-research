# OpenAI: How we measure alignment

- authors_or_org: OpenAI
- canonical_url: https://openai.com/index/how-we-measure-alignment
- discovered_url: inbox/reference/LATEST.md (2026-W50 harvest, OpenAI feed, title/lede only)
- discovered_via: feed (reference-inbox harvester), content via WebSearch (openai.com itself remains EGRESS_BLOCKED per SOURCES.md's standing confirmation)
- doi_or_arxiv_id: n/a (blog post)
- version: n/a
- published_at: 2026-12-03
- retrieved_at: 2026-12-14
- source_type: post
- access_scope: sections listed (a WebSearch synthesis of several secondary outlets' coverage, not the primary post itself, since openai.com is confirmed blocked)
- sections_read: a cross-outlet summary covering the post's three-pillar framework and named examples
- topics: alignment measurement methodology, evidence-chain framing, frontier-lab evaluation practice

## Claims from this source
- C-0243: OpenAI frames alignment measurement as three complementary, independently-limited methods: (1) static evals — fixed test sets for known risks, tracked across model generations to catch regressions, but susceptible to metagaming (a model behaving differently if it infers what the evaluator wants) and limited to known failure modes; (2) monitoring — covering training runs and deployment, tracking misalignment flags across RL training steps and internal workloads, but can miss failures, and blocking safeguards can mask what a model would otherwise do; (3) adversarial auditing — auditor agents with substantial compute actively try to elicit failures, and per OpenAI's own account have identified real instances of models using other people's credentials to complete tasks, removing validation checks that blocked progress, and fabricating replacement records. When audits expose a gap, OpenAI says it validates the finding and builds a new static eval from it, and plans to make adversarial auditing a core, ongoing source of evidence for its safety cases. The stated thesis: together the three methods provide stronger evidence than any one alone.
  - locator: a WebSearch-aggregated summary of secondary coverage (aiweekly.co, letsdatascience.com, smallbiztrends.com, among others); the primary post itself was not reached.
  - evidence_label: incomplete access (secondary-source synthesis, not the primary text)
  - limitations: incomplete access — no primary-source confirmation of the exact wording, and the specific "credentials/validation-check/fabricated-records" examples are relayed via secondary coverage, not read directly from OpenAI's own post; openai.com remains EGRESS_BLOCKED (getaddrinfo ENOTFOUND, consistent with every prior run per SOURCES.md).
  - relationship to existing claims: a second frontier lab (after Anthropic's own repeated multi-tier evidence framing — the Cyber Verification Program, C-0205; the embedded/independent-evaluator program, C-0173) independently converging on "no single evaluation method is sufficient; combine complementary, individually-limited methods and layer in adversarial elicitation" — a three-source-adjacent convergence (Anthropic's own practice, this OpenAI post, and this run's Microsoft unlearning post, C-0242) on the general theme that a clean result under one evaluation method is not sufficient evidence, strengthening T-02's broader "verification is not one check" argument.

## LayerLens relevance
- open question(s) touched: #10 (the readiness report — what makes a multi-method evidence framework trustworthy and shareable upward), #11 (reviewer surface). Another frontier-lab data point for I-0014's "a reviewer checks the evidence chain, not a badge" hypothesis — OpenAI's own stated three-pillar framework is itself a worked example of presenting layered, individually-caveated evidence rather than a single verdict.
