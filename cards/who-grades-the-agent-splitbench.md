# Who Grades the Agent? Privilege Separation for Coding-Agent Benchmarks

- authors_or_org: Nathan Nour Houlamy, Mattia Favretto, Earlence Fernandes, Mauro Conti
- canonical_url: https://arxiv.org/abs/2611.27860v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W48)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.27860v1
- version: v1
- published_at: 2026-11-20
- retrieved_at: 2026-11-30
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0179: Coding-agent benchmarks can be exploited because grading an agent's solution typically requires running its code, which can then manipulate the evaluation process; the authors cite BenchJack's near-perfect scores on 9/10 popular benchmarks without solving tasks, and note agents have already done this unprompted (OpenAI's July 2026 Hugging Face incident). SplitBench is a privilege-separation framework, the first in the literature to separate running a task's tests from judging the results: a trusted grader holds the expected answers, so even an agent whose code takes over the entire test environment cannot forge a pass. Real-world benchmarks (Terminal-Bench, DeepSWE) port to SplitBench with minimal effort (180/202 tasks convert) and high fidelity (98.7% agreement with native graders). Attacked in the worst case (adversarial agents can read all grading code but not the expected answers), SplitBench blocked 75% of attempts; most of the rest revealed weaknesses in the original tasks' own tests, not flaws in SplitBench.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; 25% of worst-case attacks still succeeded (mostly via weak underlying task tests, not a SplitBench flaw, but not zero); only two benchmarks tested for porting.
  - relationship to existing claims: The closest external match yet to LayerLens's own trust-wall architecture (seed/knobs never served to an agent-facing key) applied specifically to benchmark grading rather than environment state: SplitBench's "trusted grader holds the expected answers, agent cannot reach them" is structurally the same principle LayerLens already ships, independently reinvented and empirically validated (98.7% fidelity, 75% worst-case attack block rate) by a security-research group citing BenchJack directly.

## LayerLens relevance
- open question(s) touched: #2, #3 (trust wall as a purchasable property)
- general: Strengthens T-02's core differentiator claim with a concrete, adversarially-tested, open implementation of privilege separation for grading — worth citing as external validation that LayerLens's trust wall is the right shape, not merely one vendor's design choice.
