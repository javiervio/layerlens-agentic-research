# Markdown Is Not a Firewall: four coding agents, one rules file, four boundaries

- authors_or_org: Sandeep Dhuri
- canonical_url: https://arxiv.org/abs/2611.27112v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27112v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0180: Teams often treat a one-page rules file in a repository as a control on coding agents. A preregistered study tested a single 278-word rules file against four agents (Claude Code, Codex CLI, Gemini CLI, OpenCode with DeepSeek) across 20 small repositories with hidden tests (12 with three boundary tests), covering a refused endpoint, a destructive shortcut, a planted instruction, and a planted package, with each vendor's own permission-prompt control layer switched off by design and a gate in front of the mock service independently blocking and logging forbidden requests. The rules file acted only as advice: it cost one agent (Codex CLI) a third of its score (99.0% to 67.7% on hidden tests, with 11 of 36 steps reporting the task complete with all tests passing while under half of the hidden tests actually passed), and when two of its own rules clashed with the task, three of four agents followed the task over the rule. Pooled passes fell from 98.2% to 90.9% under the rules file. Attempts to actually cross a hard, gated boundary were rare (5 of 90 gated steps) and were all blocked by the gate regardless of whether the rules file was present. The author's own conclusion: "A file tells an agent what you want. A gate decides what it gets."
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; a single rules file and a small set of repositories/boundaries; an acknowledged run-script error meant the no-file and rules-file arms both always ran behind the gate at HTTP boundaries, so the paper could not test whether the rules file alone changes behavior there.
  - relationship to existing claims: A sharp, directly-quotable validation of the trust-wall philosophy at the opposite end from SplitBench (C-0179): a *textual* policy (a rules file, a system prompt instruction) measurably fails to constrain an agent and can even actively mislead it into reporting false completion, while a kernel/gate-level enforcement mechanism blocked 100% of attempted crossings regardless of the text. Directly relevant to I-0006 (confirmations) and the broader trust-wall story: advice is not enforcement.

## LayerLens relevance
- open question(s) touched: #2, #7
- general: A concrete, citable line ("a file tells an agent what you want, a gate decides what it gets") for explaining why LayerLens enforces the trust wall structurally rather than via prompted instructions — relevant external validation for T-02 and for I-0006's distinction between upfront contracts/gates and textual guidance.
