# DSArena: Evaluating LLMs as Data Science Agents through Human Preferences

- authors_or_org: (authors not listed in discovery-inbox excerpt)
- canonical_url: https://arxiv.org/abs/2611.36888
- discovered_url: inbox/discovery/LATEST.md (2026-W49, hf-daily signal)
- discovered_via: feed (discovery harvester, HF Daily Papers upvote signal)
- doi_or_arxiv_id: arXiv:2611.36888
- version: v1
- published_at: 2026-11-26 (approx., per arXiv id)
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the discovery inbox)
- sections_read: abstract
- topics: evaluation, judges, human preference, LLM-judge divergence

## Claims from this source
- C-0220: DSArena is an online platform evaluating LLM data-science agents through human preference: users submit their own tasks/datasets and compare two complete analyses in randomized, blinded A/B positions. Applying Bradley-Terry estimation to 2,038 votes from 779 users across 12 LLMs, Claude Opus 5 leads, followed by GPT-5.6 Sol and DeepSeek V4.1 Flash. Comparing human votes with three LLM judges on 500 sampled pairs reveals a systematic gap: humans select reports with more figures and pages 13.0% and 11.3% more often than the judge mean, while LLM judges more often favor more tool calls, generated files, and emphasize validation/numerical consistency/statistical support over presentation.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; a single real-world-task-submission platform (779 users, 12 models), not a controlled benchmark; "humans most often cite completeness" is self-reported voting rationale, not independently verified against the actual report content.
  - relationship to existing claims: A concrete, quantified instance of T-05's judge-bias concern from a new angle: not same-family preference, but a systematic human-vs-LLM-judge divergence in what each rewards (presentation/volume for humans, validation/tool-use for LLM judges). Directly relevant to any LayerLens Judge/Scorer calibrated against human labels, since the calibration target itself may reward different things than a human reviewer actually would.

## LayerLens relevance
- open question(s) touched: #2 (judge confidence/attribution)
- general: I-0005/I-0010 — a build caution that calibrating a Judge/Scorer against human preference labels is not the same as calibrating it against "what an LLM judge would say," and the two can diverge systematically (humans valuing presentation more, LLM judges valuing validation/tool-use more) — worth checking if LayerLens's own Judge-calibration-against-team-labels loop ever surfaces this kind of divergence.
