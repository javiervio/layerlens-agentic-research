# Same Runs, Different Winner: Step-Limit Leaderboards Can Pick the Wrong Coding Agent

- authors_or_org: Amit Singh Bhatti, Vishal Vaddina
- canonical_url: https://arxiv.org/abs/2612.06816v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W50 harvest)
- discovered_via: feed (arXiv inbox harvester)
- doi_or_arxiv_id: arXiv:2612.06816v1
- version: v1
- published_at: 2026-12-04
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via arXiv inbox)
- topics: leaderboard scoring methodology, comparability, outcome vs. process grading

## Claims from this source
- C-0227: The SWE-bench leaderboard's step-limit charts use completion-only scoring (a task counts solved at a limit only if the agent submitted a passing answer within that many steps), but code left behind when an agent runs out of steps often already passes the hidden tests. A pre-registered test stopping GPT-5.4-mini and MiniMax-M3 at a real 30-step limit on 150 held-out SWE-bench Verified tasks (two harnesses) and scoring the same runs both ways finds the two scoring methods name opposite winners: completion-only puts GPT-5.4-mini ahead by 22-32 points; grading the stopped-state code puts MiniMax-M3 ahead by 13-20 points. The flip survives after dropping tasks where MiniMax-M3 read outside copies of the code. Across five models at 10-step limits, completion-only understates every model by 16-52 points. The authors' own measurement system (CURVE) snapshots the repository after every step so one long run yields the stopped-state score at every smaller limit, matching real 30-step runs in 3 of 4 model-harness cells for an extra third of the agents' container time.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical (pre-registered)
  - limitations: abstract only; two models/two harnesses for the core pre-registered flip, five models for the broader 10-step claim; a single benchmark family (SWE-bench Verified).
  - relationship to existing claims: a sharp, pre-registered instance of the T-01/I-0004 "aggregate score hides what actually happened" pattern (alongside TetraState C-0115, HarnessTax C-0226), this time showing the scoring *methodology itself* (not just harness or model) can flip a leaderboard's named winner.

## LayerLens relevance
- open question(s) touched: #1 (comparability), #5 (reliability vs. one lucky pass), #9 (comparison as signature surface). Directly relevant to how LayerLens scores a budget-capped run: a completion-only verdict could misname which agent is actually "better under budget" versus one that credits partial/stopped-state progress.
