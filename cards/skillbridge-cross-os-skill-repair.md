# SkillBridge: Cost-Aware Diagnosis and Repair of Cross-OS Compatibility Defects in Agent Skills

- authors_or_org: Anjie Xu, Zixing Wang, Yifeng Cai, Leye Wang
- canonical_url: https://arxiv.org/abs/2611.26256v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.26256v1
- version: v1
- published_at: 2026-11-19
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0200: LLM agents reuse executable capabilities through "skills," but a skill working on one OS may fail on another because OS assumptions are spread across guide text, scripts, metadata, install contracts, and local entrypoints. Diagnosing this by running every skill on every OS is expensive. SkillBridge, a contract-based workflow (static analysis, dynamic validation, repair), screens 3,270 skill-target-OS cases (1,090 skills across Linux/macOS/Windows) to find OS-sensitive contract evidence, runs dynamic tasks and root-cause review on selected cases to confirm an OS-related failure, and repairs the contract field that caused it. Repair raises the reviewer-judged target-task pass rate from 30.6% to 38.4% (a 7.8-point gain). A retrospective Linux/macOS budget analysis shows SkillBridge reaches 38 confirmed OS issues with 185 dynamic validations, where uniform random selection would require about 865 validations in expectation (a roughly 4.7x efficiency gain).
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; a specific skill-reuse ecosystem and OS set; the 7.8-point pass-rate gain, while real, leaves most target-task failures unresolved (still well under 50%).
  - relationship to existing claims: A second independent mechanism (after SchemaShield-Lite's interface-drift repair, C-0078) for I-0009's core hypothesis that the tool/skill interface itself, not model reasoning, is often where cross-context failures live — here specifically cross-*OS* rather than cross-deployment schema drift, and with a concrete cost-efficiency number (4.7x fewer validations needed via targeted screening) directly useful if LayerLens ever needs to audit its own system-type tool surfaces across environments cheaply.

## LayerLens relevance
- open question(s) touched: #2, #7
- general: Strengthens I-0009 (already L2) with a cost-efficient diagnostic methodology (static contract screening before expensive dynamic validation) worth considering for how LayerLens itself might audit its own shipped system types' tool surfaces for environment-sensitive assumptions.
