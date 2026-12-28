# What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems

- authors_or_org: Max Ruiz Luyten, Rahul Duggal, Tomas Pfister, Mihaela van der Schaar, Jinsung Yoon
- canonical_url: https://arxiv.org/abs/2612.28759
- discovered_url: inbox/arxiv/2026-W52.md (cs.MA)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2612.28759v1
- version: v1
- published_at: 2026-12-17
- retrieved_at: 2026-12-28
- source_type: paper
- access_scope: abstract only (arxiv.org EGRESS_BLOCKED; no reachable mirror found this run)
- sections_read: abstract
- topics: single-agent vs multi-agent systems, optimized workflows, cost/latency, reasoning/business/document/SWE tasks

## Claims from this source
- C-xxxx (to be assigned): Across reasoning, business automation, document research, and SWE tasks, with Claude Sonnet 4.6/5, Gemini 3.8 Flash, and Qwen3-235B as backbones, an optimized single-agent system (SAS) matches or beats every tested multi-agent system (MAS) on the newest models (Sonnet 5, Gemini 3.8 Flash), usually at up to 3x lower cost and up to 3x lower median latency. When an optimizer is free to build either architecture, it usually returns a SAS because SAS candidates score best. On SWE-bench Lite, WideSearch, ADRS, and SkyDiscover, the optimized SAS also matches or beats human-designed published MAS, including systems claiming state-of-the-art or expert-level results. A MAS outperforms the best SAS only on older/weaker backbones (Sonnet 4.6, Qwen3-235B), where fresh subagent contexts counteract early stopping or accuracy plateaus on long trajectories.
  - locator: abstract
  - evidence_label: Bounded empirical evidence (controlled comparison across multiple task families and model backbones, with an explicit practical-default recommendation).
  - limitations: Abstract-only access; "optimized SAS" implies a real optimization effort was applied to the single-agent baseline — the comparison's fairness hinges on how comparable that optimization effort was to the MAS designs it's compared against, which is not stated in the abstract; results are backbone-dependent (the MAS advantage appears specifically on older/weaker models), so the finding is a conditional, not universal, claim.
  - relationship to existing claims: a significant, fairly large-scale empirical challenge to an implicit assumption behind much of this knowledge base's T-08 multi-agent cluster (that more agents generically help) — directly relevant to open question #12 (are Devon and Evan one person or two) adjacently, and squarely to open question #13 (multi-agent scope: does LayerLens's model extend to multi-agent systems at all). This is the first source in this knowledge base to argue, with a controlled comparison, that on modern backbones the multi-agent premise itself may be the wrong default, not just a design detail to get right.

## LayerLens relevance
- open question(s) touched: #13 (multi-agent scope) directly — this paper's finding (optimize a single-agent system first, add agents only when a controlled comparison shows they help) is a concrete, external, practically-stated answer to part of what open question #13 asks, and a reason for caution before building multi-agent-specific grading infrastructure as a priority bet.
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: Teams building agent systems often default to adding agents (specialized workflows, separate contexts) on the intuition that this should help, without a controlled comparison against an equally-optimized single-agent alternative.
  - **Their solution**: A controlled empirical comparison across four task domains and four backbones, finding SAS matches or beats MAS on modern models, cheaper and faster, and that an optimizer searching both architectures usually returns a SAS.
  - **Known limits**: The advantage is backbone-dependent (reverses on older/weaker models); the authors frame this as "optimize a SAS first, add agents only when a controlled comparison shows they help" — a practical default, not a universal rule.
  - **Our users' need**: LayerLens's own open question #13 asks whether the environment/verification model should extend to multi-agent systems at all, or stay single-agent-against-environment for now — this paper is independent, outside, falsifiable evidence directly bearing on that strategic call's cost/benefit, separate from (but complementary to) T-08's own evidence about multi-agent-specific *failure modes* (collusion, bias laundering) once a multi-agent system is built.
  - **LayerLens alternative (hypothesis, pending validation)**: No LayerLens-specific capability depends on this finding being true or false, but it is relevant context for whatever Javier eventually decides about open question #13 — if the market's own practical default (per this paper) is trending toward "optimize single-agent first," that may lower the near-term priority of building multi-agent-specific evaluation infrastructure, independent of T-08's separate argument that multi-agent systems, if and when built, would need dedicated failure-mode graders.
  - **The comparison that would validate it**: n/a directly actionable for LayerLens today; worth citing in any future internal discussion of open question #13 as one data point among several (alongside T-08's multi-agent-failure-mode evidence, which argues the opposite direction — that multi-agent systems, once they exist, need dedicated scrutiny).
- Action: investigate — flag explicitly for open question #13's internal discussion; this paper and T-08's cluster pull in different directions (this paper says "maybe don't build multi-agent as a default"; T-08 says "if you do build it, watch for these specific failure modes") and both are legitimate, non-contradictory data points about the same strategic question.
