# HookEvo: A Framework for Coordinated Plugin Evolution on Hook-Enabled Agent Runtimes

- authors_or_org: Shengze Huang, Yanyu Mao, Xiaofei Yu, Baoshen Guo, Xiaorui Wang, Zhiwen Wu et al.
- canonical_url: https://arxiv.org/abs/2611.27294v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27294v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0195: Repairing failures in tool-using agents can require coordinated changes to how the harness interprets tool receipts, assembles context, and checks actions. HookEvo uses an existing agent runtime's lifecycle hooks to evolve task-specific harnesses: in each round, a separate improver diagnoses failures from execution traces and proposes a candidate, HookEvo evaluates it against the current harness on matched tasks and carries the retained version forward, and a single candidate can jointly edit executable plugin handlers and the state they share within a task, so a tool receipt can inform context and control a later action. Instantiated on DeepSeek Harness with a frozen Qwen3-4B executor, the selected harnesses lead reported Qwen3-4B comparisons: 95.41% on ALFWorld, 70.56% on DBBench, 48.17% on WebShop, 41.67% on OSBench. Across three improvers and three edit scopes (skill text, single-component, coordinated executable edits), GPT-6.1 Sol shows the largest average gain from the broadest (coordinated) edit scope.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; a single frozen executor model (Qwen3-4B); harness self-evolution validated on established agent benchmarks, not a production system; whether evolved harnesses stay comparable/versioned across rounds is not addressed.
  - relationship to existing claims: A concrete, quantified instance of the T-01 harness-as-first-class-artifact pattern, from the builder's side (actively evolving the harness via its own lifecycle hooks) rather than the auditor's — joining HarnessMM and Microsoft's Agent Lightning as a third example of teams actively engineering around harness identity. Also a caution for T-01's comparability concern: a self-evolving harness is one more axis (beyond version, configuration, budget) that a LayerLens comparison view would need to pin.

## LayerLens relevance
- open question(s) touched: #1, #5
- general: Extends T-01's harness-engineering sub-cluster; a build caution for I-0004 (comparability guardrails): if an agent's own harness can self-evolve round to round, a comparison view needs to pin the harness's exact evolved state, not just a version label.
