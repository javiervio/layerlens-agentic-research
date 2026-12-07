# CypherMAS: Benchmarking Routing Reliability in LLM-Based Multi-Agent Systems

- authors_or_org: Danil Kostromin, Andrey Sakhovskiy, Semen Budennyy
- canonical_url: https://arxiv.org/abs/2611.33242v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.33242v1
- version: v1
- published_at: 2026-11-24
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: multi-agent systems, attribution, reliability, trajectories

## Claims from this source
- C-0213: CypherMAS is a synthetic benchmark isolating communication and routing from open-domain reasoning in multi-agent systems, on the grounds that coupling the two (as existing evaluations do) makes it impossible to tell whether a failure is reasoning, malformed tool use, a lost message, or a forgotten request. Agents in fixed chain/star/bipartite/ring graphs route cyphered messages to remote peers holding matching decoders; because the optimal route is known in advance, redundant LLM calls and routing failures can be measured directly. Across eleven open-weight models (4B-753B parameters), small models fail at routing and tool use, dense models above 27B degrade as graph diameter grows, and even successful runs exceed the minimum number of LLM calls needed.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; synthetic communication task (cyphered messages on fixed graph topologies), not a real multi-agent application; no numeric routing-failure rates were retrieved from the abstract, only qualitative scaling trends.
  - relationship to existing claims: A purpose-built isolation instrument for T-03's attribution concern, specifically within multi-agent systems — the "communication reliability as a distinct scaling bottleneck" framing is structurally close to MASCope's topology-based diagnosis (C-0067) but isolates the cause experimentally (known-optimal-route benchmark) rather than inferring it post hoc from traces.

## LayerLens relevance
- open question(s) touched: #2 (failure attribution), #13 (multi-agent scope)
- general: Strengthens T-03's attribution framing with a controlled instrument specifically for isolating communication/routing faults from reasoning faults in multi-agent settings — relevant background if LayerLens's attribution model is ever extended to multi-agent systems (open Q#13, undecided).
