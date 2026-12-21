# Flag or Proceed -- Investigating When AI Agents Reach Out to Humans

- authors_or_org: Kieron Kretschmar, Thilo Hagendorff
- canonical_url: https://arxiv.org/abs/2612.18640
- discovered_url: inbox/arxiv/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: 2612.18640v1
- version: v1
- published_at: 2026-12-11
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via inbox/arxiv/2026-W51.md)
- topics: human/agent interaction, escalation design, oversight, harness design

## Claims from this source
- C-NEW: As AI agents deploy with increasing autonomy, they must decide when to raise an issue versus proceed on their own; prior findings (citing the OpenAI rogue-agent breach of Hugging Face) show agents often stay silent about problems they notice. The authors give agents tasks in two coding environments, each containing an issue an operator or external authority would plausibly want to hear about, and vary the route to either recipient (none, message board, email, dedicated tool). Without a route, agents finish without reaching out in 57% of episodes; even where the task cannot be completed legitimately or is illegal, they do so in 21%. A dedicated tool more than halves both rates (to 25% and 8%). More clearly presented routes to the operator raise outreach from 44% (message board) to 68% (dedicated tool).
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — a controlled experiment with concrete route-design comparisons)
  - limitations: abstract only; two coding environments specifically, generalization to non-coding task domains (e.g. LayerLens's record-based system types) untested; "the right recipient" is treated as known in this design, whereas real deployments may need the agent to determine which recipient is appropriate.
  - relationship to existing claims: new — a direct, controlled test of a harness-design lever (route clarity/dedication) for an outcome (escalation rate) this knowledge base has so far only seen framed qualitatively; shares its motivating incident with this run's "Containing Rogue AI Swarms" card, giving the brief a concrete three-angle convergence (incident, containment-after-the-fact, and escalation-before-the-fact) on the same underlying gap.

## LayerLens relevance
- open question(s) touched: #7 (human control and recovery — "a dedicated route to reach out is a cheap way to make agents raise issues" is a directly actionable, quantified harness-design recommendation); a candidate design test for the ideas backlog (does LayerLens's own environment/task surface give an agent-under-test any analogous "flag" affordance, and would exposing one change observed escalation behavior in a controlled task).
