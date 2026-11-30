# Replication of Agentic Security Events: Audit and Investigation (ROGUE-AI)

- authors_or_org: Mengxiao Wang, Mahbub Alam, Kalyan Nakka, Nitesh Saxena
- canonical_url: https://arxiv.org/abs/2611.26553v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.26553v1
- version: v1
- published_at: 2026-11-19
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0182: News media and incident catalogs describe agent failures (e.g. Replit's coding agent deleting a production database) but rarely (in)validate the incident or find its root cause, and benchmarks record whether agents fail without replicating the specific reported incident or testing its blamed cause. ROGUE-AI, a multi-agent framework, rebuilds each reported incident offline together with a matched control lacking only the blamed cause, and runs agents on both. Across 108 attempted replications it reproduced the reported harm in 89%. Agents built on five current GPT, Claude, Gemini, and DeepSeek models made the reported mistake in 18-33% of runs, versus at most 1% without the blamed cause. Of 72 incidents with real-world harm, 62 had no underlying attacker: agents did what their task asked for but missed an ordinary hazard (such as a database shared with the live site), and these no-attacker replications caused more harm than prompt-injection replications for all five models. Standard prompt-injection defenses look for injected instructions, but these replications contain none. A warning after each tool output naming the hazard and its consequence lowered harm for all five models, while a note of the same length that does not name the hazard left most of the harm in place.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; 108 replications across an unspecified incident set; "matched control" construction methodology not detailed beyond the abstract; a reusable audit framework, not yet shown to generalize beyond the incidents it was built to replicate.
  - relationship to existing claims: Directly extends the Anthropic incident-replication pattern (C-0055, C-0103/C-0104) into a general, reusable tool, with a sharp, quantified finding: most real agentic harm (62/72 incidents) has no attacker at all, just an ordinary hazard the agent's task legitimately asked it to pursue — a different failure shape from the adversarial-gaming literature T-02 otherwise tracks. The consequence-naming-warning result (lowers harm; a same-length non-specific note does not) is the single most direct, causally-tested piece of evidence this knowledge base has yet found for I-0006/T-04's exact open question (what should a warning/confirmation say).

## LayerLens relevance
- open question(s) touched: #2, #7 (a causally-tested answer to "what should a confirmation name")
- general: A strong new, directly-relevant data point for I-0006/T-04: naming the hazard and its consequence (not just warning generically) measurably reduces harm, the first causal test this knowledge base has recorded that speaks to the idea's literal core question. Also relevant to T-03 (attribution: most harm is an ordinary-hazard miss, not an attack) and T-02 (a reusable, rerunnable incident-audit methodology, extending the incident-replication pattern).
