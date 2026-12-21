# Cooperation Bench: Tools Are Easy, People Are Hard

- authors_or_org: Razvan-Gabriel Dumitru, Tu Trinh, Edgar Arakelyan, Kelvin Luu, Rohit Agarwal, Andrew Liu et al. (Scale AI)
- canonical_url: https://arxiv.org/abs/2612.15271
- discovered_url: inbox/arxiv/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: 2612.15271v1
- version: v1
- published_at: 2026-12-09
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via inbox/arxiv/2026-W51.md)
- topics: agent evaluation, multi-system environments, human/agent collaboration, task feasibility

## Claims from this source
- C-NEW: An agent can get every tool call right and still fail the job, because enterprise office work requires asking the colleague who knows, waiting for the one who decides, and telling those affected — not just tool correctness. Cooperation Bench grades these three behaviors in tasks where an employee is away and leaves one request behind; the agent takes over the employee's accounts and must finish the job with live colleagues who take a few minutes to reply and hold information the agent can only learn by asking, while the workplace clock runs at real speed and new messages arrive mid-task. The benchmark has 75 tasks (25 public, 50 private) in one simulated property-management company with 11 office services and 287 tools; work is long (median 217 tool calls, up to 2,449 in passing runs, 5,557 in the longest). Across 22 models from 12 providers (three runs per task), the best model solves only 38.7% of tasks reliably, failing by not asking (most common, in 69/75 tasks), not waiting, or not telling; the two leading models score almost the same but fail differently (Claude Fable 5.2 mostly not asking, GPT-6.2 Astra mostly not telling).
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — a large, concrete multi-model benchmark with named failure-mode breakdown)
  - limitations: abstract only; one simulated company/domain (property management); "solves reliably" across only three runs per task, so variance across more attempts untested; the 287-tool, 11-service scale is a specific design choice whose generalization to LayerLens's own multi-system-type environments (Salesforce, Linear, SEC EDGAR, Stripe, Gmail) is untested.
  - relationship to existing claims: new — a strong, large-scale, multi-system-type benchmark whose core framing (grading cooperation and information-seeking, not just tool-call correctness) is close in spirit to ORGWorld (C-0241, already carded 2026-12-14) but adds real-time live colleagues and asynchronous messaging as a distinct dimension ORGWorld's static nine-hour-workday design does not emphasize. Strengthens T-01's capability-vs-reliability-divergence pattern with another concrete, large reliability gap (38.7% best-model reliable-solve rate) at multi-system, long-horizon scale.

## LayerLens relevance
- open question(s) touched: #4 (task feasibility — a task's solvability depends on whether the agent asks the right question of the right colleague, not just the environment's static state), #7 (human control and recovery — "asking, waiting, telling" is a concrete behavioral taxonomy LayerLens's own environment/task design could name explicitly), #12 (Devon vs. Evan — a benchmark grading "did the agent involve the right human" is relevant to whichever persona authors the task and reviews its outcome), #13 (multi-agent scope — colleagues here are simulated NPCs rather than a second graded agent, a narrower case than full multi-agent-system evaluation).
