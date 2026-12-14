# "This AI Can Make Mistakes": How Disclaimer Wording Affects Reliance on a Biased AI

- authors_or_org: authors not listed in the harvested abstract
- canonical_url: https://arxiv.org/abs/2612.07938
- discovered_url: inbox/discovery/LATEST.md (2026-W50 harvest, HF Daily Papers signal)
- discovered_via: feed (discovery harvester, HF Daily Papers)
- doi_or_arxiv_id: arXiv:2612.07938
- version: v1 (version unconfirmed from the harvested entry)
- published_at: date unknown (harvested 2026-12-07; arXiv id suggests early December 2026)
- retrieved_at: 2026-12-14
- source_type: paper
- access_scope: abstract only
- sections_read: abstract (verbatim, via discovery inbox)
- topics: disclaimer wording, human-AI reliance, consequence legibility, post-assistance judgment shift

## Claims from this source
- C-0239: A controlled online experiment (N=266) tests whether a disclaimer's wording and first- vs. third-person presentation affect agreement with incorrect AI recommendations, and whether disclaimers reduce the shift in a user's own independent judgment that follows biased AI assistance. Participants judged equipment-maintenance cases alone, then with a systematically biased AI showing a disclaimer, then alone again (no corrective feedback). Four disclaimer conditions crossed numeric error-rate wording (25%) vs. generic ("can make mistakes") with first- vs. third-person presentation, plus a fifth no-disclaimer condition. Agreement with incorrect recommendations: 41% (numeric error rate), 51% (generic), 62% (no disclaimer) — the numeric condition also led participants to reject more *correct* recommendations, and decision accuracy did not differ across conditions. After assistance ended, participants in every condition (including no-disclaimer) flagged more machines than before, including some that should have stayed in service; no disclaimer condition significantly reduced this post-assistance shift relative to no-disclaimer. Within disclaimer conditions, first-person presentation was associated with a larger post-assistance shift toward the AI's bias than third-person.
  - locator: abstract, verbatim
  - evidence_label: bounded empirical (a controlled online experiment)
  - limitations: abstract only; a single task domain (equipment-maintenance judgment); N=266 across five conditions is a moderate per-cell sample; the paper's own framing already flags that evaluations should measure accuracy and post-assistance judgment, not just agreement rate.
  - relationship to existing claims: the first source in this knowledge base to directly, experimentally test disclaimer/warning *wording* variants and measure their effect on both immediate reliance and a lasting judgment shift — landing closer than any prior I-0006 source on "what should the warning/confirmation text actually say." Complements ROGUE-AI (C-0182, which varied hazard-naming vs. generic in a security-incident-replication setting) with a second, independent human-factor methodology (a controlled lab experiment) and a sobering finding: numeric specificity reduced immediate over-agreement but did NOT prevent the lasting post-assistance bias shift — a caution that naming a risk's magnitude is not the same as inoculating a user's later independent judgment.

## LayerLens relevance
- open question(s) touched: #7 (human control and recovery — "do confirmations show specific consequences?"). A second, independent empirical source for I-0006 beyond ROGUE-AI: specificity (a numeric error rate) measurably reduces immediate over-reliance but, in this study, did not protect a user's own later independent judgment — worth factoring into how LayerLens frames a consequence-preview confirmation's actual goal (reduce the immediate error vs. protect long-run calibration, which may need different designs).
