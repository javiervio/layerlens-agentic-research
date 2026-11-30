# Microsoft Research: TokenEconomizer — Learning from Experience to Make AI Coding Agents More Efficient

- authors_or_org: Microsoft Research, UC Berkeley, Microsoft Security
- canonical_url: https://www.microsoft.com/en-us/research/blog/tokeneconomizer-learning-from-experience-to-make-ai-coding-agents-more-efficient/
- discovered_url: https://www.microsoft.com/en-us/research/blog/tokeneconomizer-learning-from-experience-to-make-ai-coding-agents-more-efficient/
- discovered_via: feed
- doi_or_arxiv_id: n/a
- version: n/a
- published_at: 2026-11-16
- retrieved_at: 2026-11-30
- source_type: post
- access_scope: full text (direct WebFetch read)
- sections_read: full page
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0206: Coding agents typically start each session with no memory of earlier work in the same repository, wasting tokens. Profiling Claude Code on 60 SWE-Bench tasks found: after 5+ completed tasks in a repository, 30% of tool calls repeated an earlier action from that repository; the agent received 23 tool descriptions per turn but never called 16 of them; and the 17% of tasks that failed accounted for 32% of spending. TokenEconomizer (open-source, UC Berkeley/Microsoft Research/Microsoft Security, github.com/microsoft/TokenEconomizer) reads each finished session's log and updates per-repository knowledge via three mechanisms, all through interfaces the agent already exposes, without changing the agent or model: micro-skills (one-line repository-specific notes, added only after several sessions confirm a pattern, retired if contradicted); tool pruning (removes tools history suggests are unlikely to be used, always keeping core run/edit tools, restorable); and failure-loop intervention (a judge model decides if the agent is truly stuck in a repeated failure, then supplies a short alternative-approach note). Across 277 SWE-Bench tasks from six repositories and five agent-model combinations, mean cost per task fell 18.4-30.9%, with Pass@1 rising in four of five combinations and costs falling in every repository while success remained broadly stable; by the sixth task in a repository, cumulative cost fell below the default baseline in every repository tested. Costs were 16.0-21.2% lower on Web-Bench and 6.4-19.6% lower on security auditing (where every task is a new repository, i.e. no repository history to draw on). Each of the three mechanisms contributes savings independently; combining all three gives the largest reduction. If the agent is still stuck after a failure-loop note, TokenEconomizer "alerts the developer rather than stopping the work itself."
  - locator: full page
  - evidence_label: bounded empirical
  - limitations: full text (direct primary-source read); savings build with experience (early tasks in a new repository can cost more while the system learns); the three comparison plugins tested each helped in some repositories but not others, so no single built-in strategy is universal; security-auditing savings, the one setting without repository history, were smaller than the SWE-Bench range.
  - relationship to existing claims: A concrete, quantified, builder-side instance of T-01's harness-engineering pattern (alongside HarnessMM and HookEvo, C-0195): a plugin that learns and prunes per-repository without touching the model, directly relevant to I-0009's tool-surface-legibility hypothesis (tool pruning based on observed irrelevance is a cousin of naming the right tool call in error messages) and to I-0004's comparability concern (cost now additionally depends on an agent's own accumulated per-repository learning history, one more dimension a comparison view would need to pin, alongside harness version/budget/configuration).

## LayerLens relevance
- open question(s) touched: #1, #2, #7
- general: A further build caution for I-0004 (comparability guardrails): cost comparisons must now also account for how much per-repository learning history an agent has accumulated, not just harness/model/configuration identity — a cold-start agent and a warmed-up one on the same harness and model are not directly comparable on cost.
