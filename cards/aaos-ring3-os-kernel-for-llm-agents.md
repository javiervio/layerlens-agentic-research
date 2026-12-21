# The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS)

- authors_or_org: Aichun Huang, Xiang Li, Kaiwen Shen, Haixin Duan, Zheli Liu
- canonical_url: https://arxiv.org/abs/2612.14107
- discovered_url: inbox/arxiv/2026-W51.md
- discovered_via: feed
- doi_or_arxiv_id: 2612.14107v1
- version: v1
- published_at: 2026-12-09
- retrieved_at: 2026-12-21
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via inbox/arxiv/2026-W51.md)
- topics: trust wall, reference monitor, sandbox escape, indirect prompt injection, declared vs verified isolation

## Claims from this source
- C-NEW: Today's agent defenses live inside the agent (policing its text or individual tools), so the agent can influence them, a shell bypasses them, and nothing recalls an effect once it leaves the machine. AaOS is an operating-system kernel that runs an LLM agent as an untrusted ring-3 program beneath a root daemon deciding every effect by deterministic rules, never model-written text: (i) process-level mediation confining typed tools/shells/child processes to one kernel-controlled boundary; (ii) transactions that hold irreversible effects in an outbox until commit, classified by whether the world can undo them; (iii) capabilities that only shrink under delegation; (iv) a taint gate and hash-chained log written before every effect. Five invariants are proven with Alloy and TLA+ and fuzzed against the running kernel. Across ten attacks on five models from three families plus AgentDojo and everyday tasks: zero of the attacks succeed under AaOS on any model, versus an unprotected agent (25/50 succeed) and production Claude Code (14/30 succeed) with the same models and prompts; even Claude Code's strict sandbox lets one irreversible request out mid-task, and a perfect snapshot alone would still leave 9/15 executed attacks standing.
  - locator: abstract
  - evidence_label: bounded empirical (abstract only — a concrete, named adversarial comparison against a real production agent, with formally verified invariants; methodology/proofs not read in full)
  - limitations: abstract only; "zero succeed" is against this paper's own ten attacks plus AgentDojo, not an exhaustive attack surface; a kernel-level reference monitor is a heavier architectural commitment than a serving-layer one (cf. this run's Escrow card) and the abstract does not report overhead/throughput.
  - relationship to existing claims: this is the working implementation of the design this knowledge base already tracks as C-0113 (Ring-0 by Default: Agents as Operating Systems), which was a systematic gap-mapping (116 OS mechanisms, 65 missing, abstract only, no implemented system) by an overlapping author set (Xiang Li, Aichun Huang, Zheli Liu). C-0113 predicted the gap; this paper closes it with a built, formally-verified kernel and a direct adversarial comparison against Claude Code specifically — a strong, named instance of "declared isolation is not verified isolation" (T-02) now demonstrated as fixable, not just diagnosed. The finding that even Claude Code's own sandbox lets one irreversible request out mid-task is a concrete, named-product data point for the trust-wall design question.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution — a kernel-enforced boundary makes "agent vs. environment" attribution structural rather than inferred), #3 (the hash-chained log and outbox-until-commit design is a concrete attestation/reproduce-affordance primitive), #7 (irreversible-vs-reversible classification is exactly the distinction a consequence-preview confirmation needs), #11 (the reviewer surface — a formally verified, fuzzed kernel invariant is a stronger evidence chain than a badge).
