# TimeTravelContainer: A Live Forking Sandbox for Stateful Agent Exploration

- authors_or_org: Zizheng Guo, Yanqing Zhang, Nathaniel Pinckney, Cunxi Yu, Brucek Khailany
- canonical_url: https://arxiv.org/abs/2611.32255v1
- discovered_url: inbox/arxiv/LATEST.md (2026-W49)
- discovered_via: feed
- doi_or_arxiv_id: arXiv:2611.32255v1
- version: v1
- published_at: 2026-11-24
- retrieved_at: 2026-12-07
- source_type: paper
- access_scope: abstract only (verbatim, read directly from the arXiv inbox)
- sections_read: abstract
- topics: environment lifecycle, sandbox infrastructure, checkpoint/branch

## Claims from this source
- C-0212: TimeTravelContainer (TTC) is a rootless container runtime that live-forks an entire running container (processes, memory, filesystem, network) with copy-on-write semantics, addressing the problem that cloning a live session for stateful tools (interactive shells, design environments, simulation engines) today requires serializing in-memory state to disk or relaunching from scratch, both prohibitively slow for interactive exploration; existing microVM/kernel-patch sandboxes either serialize full guest memory or need privileged deployment, limiting use on shared or restricted environments. TTC needs no kernel modifications, hardware virtualization, or root privileges, running on Linux, macOS (Apple Silicon), and Windows (WSL 2). On two agentic EDA workloads (MAGE/Innovus, EvoDRC/KLayout), TTC achieves 84.1x environment-cloning speedup, 31-72% memory reduction, and 1.7-9.4x end-to-end speedup.
  - locator: abstract
  - evidence_label: bounded empirical
  - limitations: abstract only; evaluated on two EDA-specific stateful-tool workloads, not a general agent-sandbox benchmark; no claim about compensating external/remote side effects (the branch is local sandbox state only, consistent with every other source in this cluster).
  - relationship to existing claims: A further, independent local-sandbox-state mechanism for T-06, alongside Crab/DeltaBox/Daytona/the self-hosted-Wasm-runtime paper (C-0203) — rootless, cross-platform, and specifically targeting multi-fork exploration rather than single-path checkpoint/restore. Continues the commoditization pattern this cluster has tracked since 2026-10.

## LayerLens relevance
- open question(s) touched: #3 (deterministic replayability), #7 (recovery)
- general: I-0007/F-0007 — another concrete local-sandbox-state mechanism (now well into double digits of independent teams), reinforcing that the hard, undifferentiated part of checkpoint/branch is commoditizing fast while the remote/external-state branch (LayerLens's own system-type shape) remains the open opportunity.
