# Self-Induced Livelock in LLM Agent Harnesses

- authors_or_org: Xin Xu, Yuxiang Liu, Yang Liu, Jiayu Lu
- canonical_url: https://arxiv.org/abs/2612.29384
- discovered_url: inbox/arxiv/2026-W52.md (cs.SE)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2612.29384v1
- version: v1
- published_at: 2026-12-17
- retrieved_at: 2026-12-28
- source_type: paper
- access_scope: abstract only (arxiv.org EGRESS_BLOCKED; no reachable mirror found this run)
- sections_read: abstract
- topics: harness compaction bugs, livelock, token waste, real-harness reproduction (pi, Hermes, six released harnesses)

## Claims from this source
- C-xxxx (to be assigned): A coding agent's harness replaces older conversation messages with a summary to shorten context (compaction); this can discard a file the model needs, and reading it again can trigger another compaction discarding a different file, creating a "self-induced livelock." The authors replaced the model with a deterministic script (reads missing files, acts as soon as present) to isolate the harness's own behavior, predicted from harness code and calibration measurements which settings would let the script finish, and matched 60 of 62 registered predictions. They reproduced loops in six released harnesses: four looped until timers expired (180s in the "pi" harness), two hit step/retry limits after oversized requests; one run of the "Hermes" harness sent 132 million input tokens without a result. A monitor (looks for new text from unseen tool calls/writes with a new tool+argument combination) stopped all 48 scripted test loops, let all 48 control runs finish normally, and forwarded 86.8%-99.8% fewer tokens on loops versus unguarded runs. Separately, varying pi's compaction-trigger size, GPT-5-mini looped until stopped in 11 of 40 runs below a measured reference size and 0 of 40 above it. Across 20 harnesses, an LLM classified 2,452 of 6,011 issue reports as loop-related, with that share more than doubling from 2025Q1 to 2026Q3.
  - locator: abstract
  - evidence_label: Bounded empirical evidence (pre-registered-style predictions matched against real-harness reproductions, plus a cross-sectional issue-report analysis).
  - limitations: Abstract-only access; the deterministic-script methodology isolates the harness mechanism cleanly but means the 132M-token Hermes figure and the loop-rate numbers are about a scripted worst case, not necessarily typical real-agent frequency; the issue-report classification (2,452/6,011) relies on an LLM classifier, not manual verification.
  - relationship to existing claims: directly extends T-01's harness-as-first-class-artifact cluster with a new, sharply-demonstrated failure mode (compaction-induced livelock) distinct from the cost/reliability/variance confounds already tracked (C-0226 HarnessTax, C-0139 silent guardrail failure) — and gives a concrete, reusable detection mechanism (a monitor watching for repeated tool+argument combinations) with a large measured token-waste reduction. The rising issue-report share (more than doubling 2025Q1->2026Q3) is a useful field-prevalence indicator for how common this failure class is becoming industry-wide.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution — livelock is a harness-level category distinct from agent reasoning failure, environment misbehavior, or grader error) and #5 (reliability — a livelocked run is a specific, detectable kind of "does not succeed every time").
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: A harness's own context-compaction mechanism can discard information an agent needs, triggering a cycle where re-reading the discarded information causes another compaction that discards something else — a self-induced failure invisible to the model's own reasoning quality.
  - **Their solution**: A deterministic script to isolate and predict the mechanism; a lightweight monitor (repeated tool+argument signature) that detects and stops the loop cheaply, cutting wasted tokens by 87-99.8%.
  - **Known limits**: The monitor detects the loop pattern but does not fix the underlying compaction-sizing design; the paper's own calibration shows the failure is sensitive to a specific size threshold (pi's compaction trigger relative to a measured reference), meaning the same harness can be safe or unsafe depending on configuration.
  - **Our users' need**: Devon (agent engineer) needs a failure in a LayerLens-graded run attributed correctly: a livelocked run that burns budget without progress is a harness-configuration failure, not an agent capability failure or an environment defect, and should be named as such rather than scored as a generic timeout or low-quality trajectory.
  - **LayerLens alternative (hypothesis, pending validation)**: Unknown whether LayerLens's own attribution categories (agent/environment/grader) would currently distinguish a livelocked run from a generic agent failure — worth a product check, and the paper's own cheap detection mechanism (watch for repeated tool+argument signatures) is a candidate, low-cost addition to a LayerLens trace-attribution surface if harness-level livelock is ever observed in a customer's agent.
  - **The comparison that would validate it**: Check whether any LayerLens-logged run trace shows a repeated tool-call-plus-argument pattern consistent with livelock, and whether today's attribution surface would name it correctly versus folding it into a generic "agent did not complete the task" verdict.
- Action: investigate — a candidate addition to F-0002's attribution taxonomy (a new, concretely-detectable failure category: harness-induced livelock), cheap to detect per this paper's own monitor design.
