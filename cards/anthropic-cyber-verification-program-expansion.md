# Anthropic: Expanding the Cyber Verification Program

- authors_or_org: Anthropic
- canonical_url: https://www.anthropic.com/news/cyber-verification-program
- discovered_url: https://www.anthropic.com/news/cyber-verification-program
- discovered_via: feed
- doi_or_arxiv_id: n/a
- version: n/a
- published_at: 2026-11-18
- retrieved_at: 2026-11-30
- source_type: post
- access_scope: full text (direct WebFetch read)
- sections_read: full page
- topics: agentic environments, evaluation, trust, attribution

## Claims from this source
- C-0205: Anthropic's expanded Cyber Verification Program (CVP) merges two earlier efforts (Project Glasswing, for critical-software organizations; the original CVP, for vetted teams) into three access tiers, each including Claude Opus 5.5, Sonnet 5.5, and Mythos 5.1: Defense Access (defensive work — security ops, incident response, reverse-engineering, vulnerability analysis; broad eligibility including individual researchers with a reported-vulnerability track record; review in a few days); Red Team Access (adds authorized penetration testing/red-teaming against systems the org is authorized to test; real-time blocks remain for e.g. deploying ransomware or testing high-risk safety systems; review takes weeks, individual researchers not eligible); and Specialized Access (fewest blocks, limited to verified organizations red-teaming systemically important infrastructure like power grids/flight systems/telecom, reviewed in depth with the US government; existing Glasswing members transition here). On CyScenarioBench (10 multi-stage cyber-operation challenges, 5 attempts each per tier): without CVP, every task was blocked on the first prompt; Defense Access saw 46/50 trials blocked at some point (4 succeeded); Red Team Access saw zero blocks and completed 34/50 tasks, which Anthropic states is "effectively equivalent" to the model's 67.6% success rate with no safeguards at all. Reported real-world impact: Glasswing partners found at least 129,000 verified software vulnerabilities (April-July 2026); Anthropic's own open-source scanning found 5,500 more (April-October 2026); over 33,000 rated critical/high severity; Anthropic believes the true impact is at least 5x higher given incomplete partner disclosure (fewer than 50% of partners disclosed patched numbers). Named partners include Booz Allen and Comcast.
  - locator: full page
  - evidence_label: documented capability
  - limitations: full text (direct primary-source read); Anthropic's own program description and self-reported impact figures, explicitly stated by Anthropic itself to be an undercount with inconsistent cross-partner triage methodology; CyScenarioBench is a single model, 10 challenges, small trial count.
  - relationship to existing claims: A real-world, frontier-lab-scale instance of tiered, verified access as a trust mechanism — directly relevant to T-02's verification-by-construction theme and to I-0014 (reviewer-facing attestation): Anthropic's own tiering (Defense/Red Team/Specialized) and its explicit acknowledgment that reported vulnerability-discovery numbers are an undercount (with a stated reason — partner non-disclosure) is a model of honest confidence-labeling that LayerLens's own evidence-presentation story could cite as a positive example (naming the undercount and why, not silently presenting a possibly-rosier number).

## LayerLens relevance
- open question(s) touched: #3, #11
- general: A useful, citable example of a frontier lab publicly naming both its own evidence strengths (CyScenarioBench numbers showing graduated access correlates with graduated real capability) and its evidence weaknesses (an acknowledged undercount with a stated cause) in the same release — relevant positioning material for how LayerLens might present its own readiness-report confidence levels (open question #10).
