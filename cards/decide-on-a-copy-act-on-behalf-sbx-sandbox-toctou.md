# Decide on a Copy, Act on Behalf: What a Process Sandbox Can and Cannot Guarantee for Self-Evolving Agents

- authors_or_org: Yusheng Zheng, Wenhui Zhang, Cong Wang
- canonical_url: https://arxiv.org/abs/2612.20339
- discovered_url: inbox/arxiv/2026-W52.md (cs.OS)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2612.20339v1
- version: v1
- published_at: 2026-12-13
- retrieved_at: 2026-12-28
- source_type: paper
- access_scope: abstract only (arxiv.org EGRESS_BLOCKED; no reachable mirror found this run)
- sections_read: abstract
- topics: sandbox containment, TOCTOU races, self-evolving agents, Landlock/seccomp, credential isolation

## Claims from this source
- C-xxxx (to be assigned): SBX is an unprivileged Linux process sandbox for self-evolving agents (agents that write/run code over private data, persist successful scripts as skills, and call hosted services with a secret key) combining Landlock, seccomp with staged writes, and proxy-side credential injection. Its central contribution is naming and closing a time-of-check-to-time-of-use (TOCTOU) race in user notification: after a supervisor checks pointer arguments and permits a syscall, the kernel may reread attacker-modified memory. SBX's mediation discipline is to decide on a supervisor-owned copy, execute network calls/file opens on the worker's behalf, and continue only where Landlock or a sandbox-wide ptrace freeze protects the kernel's reread. Adversarial race harnesses found a naive check-then-continue baseline allowed 25,108 of 100,000 racing connections to reach forbidden destinations and 2,237 of 9,000 racing execs to execute forbidden arguments; SBX blocked every tested thread-based attack. SBX also tests credential injection against malicious uploads, revocation of network/file authority, and rollback of staged skill changes without ptrace. SBX starts in a median 1.62ms, versus 191ms for a Docker container.
  - locator: abstract
  - evidence_label: Bounded empirical evidence (adversarial race-harness testing with concrete attack-success counts for the baseline, zero for SBX).
  - limitations: Abstract-only access; claims apply specifically to the TOCTOU race class and the specific attack harnesses tested — the paper's own "authority model identifies the conditions for these guarantees and where process confinement must be complemented by agent-level state and effect control" suggests the guarantees are scoped, not a complete containment solution.
  - relationship to existing claims: a new, concrete instance of T-02's "declared isolation is not verified isolation" lesson (alongside Connection Escrow C-0102, Tracekit Box C-0112, PIEQ C-0211) — specifically naming a TOCTOU race in the *supervisor's own check* as the gap, a mechanism distinct from (though related to) Prime Intellect's inference-layer side-channel (C-0051) and Connection Escrow's kernel-level eBPF approach. The 25,108/100,000 naive-baseline attack-success number is one of the largest concrete demonstrated-exploit counts in this cluster.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution — a TOCTOU-exploited containment failure is an infrastructure/policy category, not agent reasoning or environment misbehavior) and the trust-wall design-review checklist this knowledge base has built across T-02 (declared isolation must be demonstrable, not just asserted).
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: A supervisor that checks a syscall's arguments and then permits it to continue can be raced by an attacker-steered agent that modifies the checked memory between the check and the kernel's actual reread — a generic TOCTOU gap in any "check-then-continue" containment design, not unique to any one framework.
  - **Their solution**: Mediate every decision on a supervisor-owned copy and execute the call on the worker's behalf (rather than letting the worker's own memory be re-read after approval), closing the exact race window.
  - **Known limits**: Scoped to process-level containment; the authors explicitly note agent-level state and effect control is needed beyond what process confinement alone guarantees.
  - **Our users' need**: Devon (agent engineer building/auditing an environment's trust boundary) needs to know whether LayerLens's own trust wall is vulnerable to this specific TOCTOU class — a naive "check the agent's proposed action, then let it proceed" pattern is exactly what this paper demonstrates can be raced.
  - **LayerLens alternative (hypothesis, pending validation)**: Unknown whether LayerLens's own agent-facing-key boundary ever performs a check-then-continue style authorization on a value the agent could race-modify between check and use — worth a design-review item alongside the existing trust-wall checklist (Connection Escrow, Tracekit Box, Ring-0/AaOS) this knowledge base already tracks.
  - **The comparison that would validate it**: Have someone with product access check whether any LayerLens authorization step reads a value, decides, then re-reads a mutable source for the actual action — if so, test it against SBX's own race-harness methodology (racing connections/execs against a window between check and continue).
- Action: investigate — add to the trust-wall design-review checklist as a specific named race class (TOCTOU in user notification) distinct from the inference-layer and kernel-level side-channels already tracked.
