# Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents

- authors_or_org: Aymen Fakhreddine
- canonical_url: https://arxiv.org/abs/2612.26947
- discovered_url: inbox/arxiv/2026-W52.md (cs.MA)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2612.26947v1
- version: v1
- published_at: 2026-12-16
- retrieved_at: 2026-12-28
- source_type: paper
- access_scope: abstract only (arxiv.org EGRESS_BLOCKED; no reachable mirror found this run)
- sections_read: abstract
- topics: semantic entropy, prompt injection, delegation, monitor validity, human oversight

## Claims from this source
- C-xxxx (to be assigned): In a controlled delegation pipeline (a scripted manager asks an LLM worker to pick a hotel meeting three client requirements, under clear instructions, unclear instructions, or clear instructions plus an indirect prompt injection in a hotel listing), semantic entropy at a worker step fails to flag deviations caused by prompt injection across 2,700 worker steps / two model families / three task seeds (thresholds set on half the tasks, results reported on the other half). It is at chance for Qwen2.5-7B (AUROC 0.49) and below chance for Llama-3.1-8B (0.29; 0.35 against clean compliant steps only) — the latter model followed the injection in ~90% of tasks and was *more* confident when it did. A step-by-step LLM judge detects the same deviations (AUROC 0.81-0.83) but only when the violated requirement is present in the judge's own input; when the requirement was lost before reaching the worker, the judge has no signal or points the wrong way. Combining both monitors with an OR rule catches *fewer* deviations under injection than the judge alone.
  - locator: abstract
  - evidence_label: Bounded empirical evidence (a controlled, two-model, three-seed experiment with pre-registered-style threshold/test splitting).
  - limitations: Abstract-only access; small model scale (7B/8B); a single task domain (hotel selection); the "OR rule catches fewer" result is counterintuitive and worth confirming the mechanism behind in a full read.
  - relationship to existing claims: directly extends T-05's "reliable judges are not necessarily valid judges" cluster (C-0027) and T-02's monitor-validity sub-thread (C-0045, C-0068) with a sharp, concrete negative result specifically for *confidence/uncertainty-based* monitoring under adversarial injection — a model being more confident exactly when it has been successfully manipulated is a vivid, citable instance of why confidence alone cannot be trusted as a safety signal, directly relevant to I-0010's confidence-exposure hypothesis.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution — a confident-but-wrong worker step is its own nameable failure category, distinct from an unconfident wrong one) and #7 (human control and recovery — oversight of delegated agents).
- Problem -> solution -> limits -> need -> alternative -> validation chain:
  - **Documented problem**: Monitors that flag suspicious agent steps for human audit are a basic safeguard against delegated agents being redirected by third-party content (e.g. a prompt-injected hotel listing); model uncertainty/confidence is often proposed as a cheap signal for such monitors.
  - **Their solution/finding**: A controlled test showing semantic entropy fails (at or below chance) to flag exactly the deviations it's meant to catch under injection, while a step-by-step LLM judge works but only when it can see the violated requirement directly — combining the two can make things worse, not better.
  - **Known limits**: Small models, single domain; the judge's own blind spot (losing the requirement before it reaches the worker) is itself a distinct, nameable failure mode this paper names but does not solve.
  - **Our users' need**: Evan (evaluation owner) and Riley (reviewer) need to know that a confidence-based escalation/flagging design (the core of I-0010's hypothesis) can fail precisely under adversarial content, not just under benign ambiguity — this paper's finding ("a confident agent is not necessarily a loyal one") is a sharp caution to weigh alongside I-0010's existing build cautions (C-0163's miscalibration, C-0238's training-objective dependence).
  - **LayerLens alternative (hypothesis, pending validation)**: LayerLens's deterministic Graders remain load-bearing specifically because they do not rely on a model's own self-reported confidence — this paper is independent, outside evidence reinforcing why that design choice matters under exactly the kind of untrusted-content-injection scenario a LayerLens system type (e.g. a Gmail or Salesforce record containing attacker-controlled text) could expose an agent to.
  - **The comparison that would validate it**: If LayerLens's own Judges/Scorers ever expose a confidence signal (I-0010), test it specifically under an injected-content scenario analogous to this paper's hotel-listing injection, not just under benign task variation.
- Action: investigate — add as a build caution to I-0010 (confidence-aware judge verdicts): confidence/uncertainty signals can fail specifically under adversarial injection, the exact condition where a safeguard matters most.
