# vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture

- authors_or_org: Hengbin Zhang, Dong Du, Erhu Feng, Ming Fu, Yubin Xia, Haibo Chen
- canonical_url: https://arxiv.org/abs/2612.20556
- discovered_url: inbox/arxiv/2026-W52.md (cs.OS)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2612.20556v1
- version: v1
- published_at: 2026-12-13
- retrieved_at: 2026-12-28
- source_type: paper
- access_scope: abstract only (arxiv.org EGRESS_BLOCKED; no reachable mirror found this run)
- sections_read: abstract
- topics: agent harness bugs, async safety, formal verification (Verus), microkernel architecture, Pi and DeepSeek Harness

## Claims from this source
- C-xxxx (to be assigned): Agent harnesses (which control what an LLM sees and can do locally) have real, documented bugs that silently corrupt agent reasoning or execution — mis-paired tool results causing wasted repeated work, or unrevoked tool calls modifying files after user cancellation. The authors define "async safety" as a new correctness property for harnesses and note that achieving it is as error-prone as concurrent programming, since events can mutate shared control state mid-I/O-wait. They present vHarness, which isolates the stateful control logic governing async safety in a small, formally-verified per-session kernel (in Verus) via a three-layer verification architecture (interrupt-safe causal refinement per run-to-completion call; induction over call sequences for safety across async interruptions; composition with a model of the asynchronous host), while unverified host services (UIs, plugins) perform I/O asynchronously around it. Applied to two real harnesses (Pi, DeepSeek Harness) to build veriPi and veriDSH: all 17,719 upstream tests pass, all 63 evaluated failure scenarios are blocked, vHarness prevents 440 of 846 (52.0%) historical bugs in the two harnesses, and adds only ~1ms of turn latency (<0.5% overhead end to end).
  - locator: abstract
  - evidence_label: Bounded empirical evidence (a real formally-verified implementation applied to two production-scale open-source harnesses, with a historical-bug-fix rate reported).
  - limitations: Abstract-only access; the 52.0% historical-bug-prevention rate implies roughly half of historical bugs are *not* covered by async-safety verification alone (i.e. other bug classes remain); verification applies to the per-session control-logic kernel specifically, not the entire harness ecosystem (UIs, plugins remain unverified by design).
  - relationship to existing claims: a working, large-scale formal-verification instance directly extending both T-01 (harness as a first-class, under-engineered artifact — Ring-0/AaOS, C-0113) and T-09 (proof-based verification as a structurally different alternative to testing) — notably the first source in either cluster to apply formal verification to the harness's *own* async control logic specifically (rather than the agent's sandboxed actions, as AaOS/Ring-0 does), and to report a concrete historical-bug-fix rate against two named, real, widely-used harnesses rather than a synthetic benchmark.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution — a harness async-safety bug is its own nameable failure category, distinct from agent reasoning error or environment misbehavior) and indirectly #3 (deterministic replayability — async-safety bugs like "mis-paired tool results causing repeated work" directly threaten trace/replay integrity).
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: Agent harnesses have real, silent correctness bugs from asynchronous event handling (not model/reasoning errors), and these bugs are hard to prevent because async-safety is as error-prone as general concurrent programming.
  - **Their solution**: A microkernel split — formally verify the small, stable, async-safety-critical control core; leave the large, fast-evolving ecosystem (UIs, plugins) unverified and asynchronous around it.
  - **Known limits**: Covers async-safety bugs specifically (52% of historical bugs in the two studied harnesses), not all harness defect classes; verification effort (Verus, Lean-style proof engineering) is substantial and specific to each harness's control-state model.
  - **Our users' need**: Devon (agent engineer) needs confidence that a failure attributed to "the agent" or "the environment" in a LayerLens scorecard is not actually a silent harness-level bug (a mis-paired tool result, an unrevoked action after cancellation) masquerading as either — exactly the kind of failure this paper's taxonomy names and its verified kernel prevents.
  - **LayerLens alternative (hypothesis, pending validation)**: LayerLens's own attribution story (agent vs environment vs grader) does not currently name "harness async-safety bug" as a fourth category the way this paper's taxonomy implies it should be — worth a design-review note: if LayerLens's own system types or integrations run inside a harness subject to the same async hazards (mis-paired tool results, late-arriving cancellations), an attribution surface that only distinguishes agent/environment/grader could misattribute a harness bug to one of those three.
  - **The comparison that would validate it**: A product check on whether any LayerLens-integrated harness (for its own system types, or for any reference harness it tests against) has documented async-safety bugs of this class, and whether LayerLens's attribution UI would currently surface such a bug correctly or misattribute it.
- Action: investigate — worth a direct read if arxiv.org or a reachable mirror becomes available, specifically to extract the full historical-bug taxonomy (the other ~48% of bugs not covered) for a more complete picture of what a harness-level attribution category would need to cover.
