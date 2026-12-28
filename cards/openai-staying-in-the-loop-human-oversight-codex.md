# Staying in the loop: Measuring human oversight of agent-mediated AI research

- authors_or_org: OpenAI
- canonical_url: https://openai.com/index/human-oversight-of-ai-research
- discovered_url: inbox/reference/2026-W52.md (OpenAI feed)
- discovered_via: feed
- doi_or_arxiv_id: n/a
- version: n/a
- published_at: 2026-12-18
- retrieved_at: 2026-12-28
- source_type: post (frontier-lab research blog; openai.com is EGRESS_BLOCKED per standing SOURCES.md confirmation, so this is via WebSearch secondary coverage, not a direct WebFetch)
- access_scope: incomplete access (search-summary aggregation across multiple secondary outlets — letsdatascience.com, alphasignal.ai, forklog.com, a Korean-language summary — not the primary openai.com page itself)
- sections_read: n/a (secondary summaries only)
- topics: human oversight, agent-mediated research, autonomy levels, comprehension vs confidence, consequential-decision disclosure

## Claims from this source
- C-xxxx (to be assigned): OpenAI measured how well its own researchers oversee Codex when it makes research-design decisions (e.g. choosing hyperparameters up to deciding which problems are worth solving, sorted into five autonomy levels L1-L5). Between April and November 2026, Codex's research-design decisions grew roughly 16x while overall Codex traffic grew roughly 8x. On the decisions researchers themselves rated most important, researchers correctly identified what the agent actually did only 51% of the time, versus a 33% random baseline. Self-reported confidence in understanding what Codex did had no statistical correlation with actual comprehension accuracy. Codex disclosed just under half of its consequential decisions. OpenAI explicitly cautions that a low objection rate does not by itself indicate good decisions, since a researcher may simply not have known what the agent did.
  - locator: secondary-outlet aggregation (see access_scope)
  - evidence_label: Incomplete access (search-summary only; numbers are consistently reported across multiple independent secondary outlets, which raises confidence they are accurately transcribed from OpenAI's own post, but this remains secondary, not primary, text per PROTOCOL.md's discipline).
  - limitations: Not independently opened at openai.com; one secondary summary itself notes OpenAI's own caveat that the survey was conducted after the fact and the results come from one company's internal data without independent (outside-OpenAI) verification; exact methodology (how "correctly identified" was scored, sample size) not confirmed from what was read.
  - relationship to existing claims: the single strongest piece of evidence this run for T-04 (oversight tooling answers "when to ask permission" but not "what to show when asking" — consequence legibility is white space) — a frontier lab directly measuring, on its own internal use of its own agent, that practitioners understand only about half of the consequential decisions they rate as most important, with confidence entirely uncorrelated with accuracy. This is a first-party, real-deployment (not survey or lab-experiment) data point, complementary to but stronger in kind than the existing human-factor survey evidence (C-0075, C-0144) and the causal intervention tests (C-0182 ROGUE-AI, C-0239) already in T-04's cluster.

## LayerLens relevance
- open question(s) touched: #7 (human control and recovery) and #6 (confirmations showing specific consequences) — directly and strongly.
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: As an agent's share of consequential decisions grows faster than overall usage, the people nominally "in the loop" may not actually understand what the agent did, even on the decisions they themselves judge most important — and their own confidence is not a reliable signal of whether they actually understood.
  - **Their solution/finding**: A direct, longitudinal, internal measurement (not a survey or lab study) of exactly this gap, at a frontier lab using its own flagship coding agent on its own research.
  - **Known limits**: Internal, self-reported, not independently audited; the "L1-L5 autonomy level" taxonomy and the 51%-comprehension figure are OpenAI's own framing, not externally validated.
  - **Our users' need**: Taylor (accountable lead, open Q#10, "the readiness report") and Riley (reviewer, open Q#11) both need the readiness/oversight story LayerLens tells to survive exactly the gap this paper measures — a confirmation or report that nominally "keeps a human in the loop" is not the same claim as "the human actually understands what happened," and self-reported confidence should not be treated as a reliability signal either in LayerLens's own UI or when evaluating a customer's claimed oversight practice.
  - **LayerLens alternative (hypothesis, pending validation)**: Directly strengthens I-0006's thesis (confirmations should name the specific consequence, not just prompt generically) with the sharpest first-party evidence yet that the status quo (presumably generic disclosure/approval prompts, since OpenAI's own Codex disclosed under half of consequential decisions) does not achieve real comprehension — a design mandate, not just a design preference, if LayerLens wants its own confirmation/attribution surfaces to do better than a frontier lab's internal status quo.
  - **The comparison that would validate it**: If LayerLens ever runs a user study on its own confirmation/attribution UI (per I-0006's validation plan), include a comprehension check structured like this one — ask the reviewer what the agent actually did, compare to ground truth, and separately ask their confidence, to check whether LayerLens's own design avoids the same confidence/accuracy decoupling OpenAI found.
- Action: investigate — promote as a headline piece of T-04/I-0006 evidence; worth a primary-source read if openai.com ever becomes reachable, to confirm the exact methodology and numbers before citing externally (per PROTOCOL.md's incomplete-access discipline).
