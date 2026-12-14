# Microsoft Research: Forgotten, or just hidden? Stress testing how AI models unlearn

- authors_or_org: Microsoft Research
- canonical_url: https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/
- discovered_url: inbox/reference/LATEST.md (2026-W50 harvest, Microsoft Research feed)
- discovered_via: feed (reference-inbox harvester), confirmed via direct WebFetch
- doi_or_arxiv_id: n/a (blog post)
- version: n/a
- published_at: 2026-11-30
- retrieved_at: 2026-12-14
- source_type: post
- access_scope: full text (direct WebFetch, microsoft.com reliably reachable per SOURCES.md)
- sections_read: full post
- topics: machine unlearning, benchmark validity, adversarial robustness of a "clean" result

## Claims from this source
- C-0242: Using TOFU (200 fictitious authors with synthetic bios, 20 QA pairs each, so ground truth is exactly known) and Llama-3.2-3B-Instruct trained on all 200, six unlearning methods (two prompt-based: SPUL, ICUL; four fine-tuning: NPO, SimNPO, RMU, AltPO) were asked to forget 2/10/20 authors (1%/5%/10%). On clean questions, three fine-tuning methods (NPO, SimNPO, AltPO) scored Forget Quality between 0.919 and 0.999 in every setting — looking like a clean, near-total forget. But adversarial testing (a REBEL-based attacker model writing prompts across 8 attack suites, scored 0-1 by a judge model, weak prompts rewritten over up to 10 rounds, a leak defined as score > 0.2) found the four fine-tuning methods still leaked at 72.8%-84.3% attack success rate, versus 87.5% for a completely unprotected base model — the unlearning methods reduced attack success by only 3.2-14.7 percentage points relative to that unprotected baseline. Attack style mattered enormously: prompt injection averaged ~86.6% success; authority claims and system-style instructions reached 82.5%-90%; multiple-choice prompts were weakest (45%-70%); completion prompts against RMU reached 95%. The authors conclude a high Forget Quality score reflects behavior under standard benchmark conditions, not resistance to strategic recovery, and recommend pairing clean-query benchmarks with adversarial stress tests, describing attack success rate as "a useful but imperfect signal."
  - locator: full post, read directly
  - evidence_label: bounded empirical (full text, directly read)
  - limitations: a single 3B-parameter model family and synthetic biographies; adversarial testing used only the 1% forget split; the judge model was validated on only 10 human-checked examples with a single annotator; the authors explicitly did not test real-world removal settings, broader adaptive/multi-turn attacks, or larger multi-annotator judge evaluations.
  - relationship to existing claims: a first-party frontier-lab demonstration of exactly T-02's core pattern (a clean-looking, standard-benchmark result does not survive adversarial stress testing) applied to a new domain (machine unlearning) this knowledge base had not previously tracked — structurally parallel to BenchJack/HackDetect's benchmark-exploitability finding and to C-0183's CyberGym reliability audit, but here the "benchmark" being gamed is the unlearning method's own self-reported Forget Quality metric, and the "attacker" demonstrating the gap is the paper's own adversarial harness, not an external audit.

## LayerLens relevance
- open question(s) touched: #2 (attribution — "looks clean on the standard check" vs. "survives adversarial stress" is its own nameable distinction), #11 (reviewer surface — attack success rate as an honestly-labeled "imperfect signal," a citable example of confidence framing). A useful, frontier-lab-sourced, highly quantified instance of why a single pass/fail metric (here, Forget Quality) is not sufficient evidence of a claimed property — directly analogous to why LayerLens's own graders need adversarial, not just nominal, validation.
