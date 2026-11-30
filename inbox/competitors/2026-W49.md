# Competitor / team harvest 2026-W49 (fetched 2026-11-30)

Recent posts from competitor and reference-team blogs, pulled from their RSS/Atom feeds by a GitHub Actions runner (the cloud research sandbox cannot reach these directly). Read this alongside inbox/arxiv/. Sources with no feed are listed so you cover them via WebSearch and log the gap honestly.

## Coverage this run
- Braintrust: 6 posts via https://www.braintrust.dev/sitemap.xml (sitemap fallback; titles fetched per page)
- Arize: 6 posts via https://arize.com/blog/feed/
- E2B: 6 posts via https://e2b.dev/rss.xml
- Browserbase: 6 posts via https://www.browserbase.com/sitemap.xml (sitemap fallback; titles fetched per page)
- Modal: 6 posts via https://modal.com/sitemap.xml (sitemap fallback; titles fetched per page)
- Prime Intellect: 6 posts via https://www.primeintellect.ai/sitemap.xml (sitemap fallback; titles fetched per page)
- LangChain / LangSmith: NO FEED OR SITEMAP FOUND (cover via WebSearch; home https://blog.langchain.com/)
- Galileo: NO FEED OR SITEMAP FOUND (cover via WebSearch; home https://galileo.ai/blog)
- Comet / Opik: 6 posts via https://www.comet.com/blog/feed
- Databricks: 6 posts via https://www.databricks.com/rss.xml
- Patronus AI: 6 posts via https://www.patronus.ai/sitemap.xml (sitemap fallback; titles fetched per page)
- Humanloop: 6 posts via https://humanloop.com/sitemap.xml (sitemap fallback; titles fetched per page)
- Confident AI (DeepEval): 6 posts via https://www.confident-ai.com/sitemap.xml (sitemap fallback; titles fetched per page)
- Langfuse: 6 posts via https://langfuse.com/sitemap.xml (sitemap fallback; titles fetched per page)
- Vals AI: NO FEED OR SITEMAP FOUND (cover via WebSearch; home https://www.vals.ai)
- Daytona: 6 posts via https://www.daytona.io/rss.xml
- Runloop: 6 posts via https://www.runloop.ai/sitemap.xml (sitemap fallback; titles fetched per page)

## Braintrust
Source: https://www.braintrust.dev/sitemap.xml (sitemap fallback; titles fetched per page) | Home: https://www.braintrust.dev/blog

### Build better agents with Patterns
- date: 2026-11-23
- link: https://www.braintrust.dev/blog/patterns

### Manage Braintrust with Terraform
- date: 2026-11-10
- link: https://www.braintrust.dev/blog/terraform

### Understand how agents use your MCP server
- date: 2026-11-05
- link: https://www.braintrust.dev/blog/mcp-tracing

### The Trace Lake
- date: 2026-11-03
- link: https://www.braintrust.dev/blog/trace-lake

### Run evals 50% cheaper with workflow evals
- date: 2026-10-15
- link: https://www.braintrust.dev/blog/workflow-evals

### Application logs and agent traces in one view
- date: 2026-10-08
- link: https://www.braintrust.dev/blog/application-logs

## Arize
Source: https://arize.com/blog/feed/ | Home: https://arize.com/blog/

### 8 ways to reduce the cost of evals
- date: Sat, 21 Nov 2026
- link: https://arize.com/blog/reduce-the-cost-of-evals/

Eval cost is mostly a design choice, not a fixed tax. This post has eight ways to cut what your evals cost, from code checks and sampling to cheaper judges and cascades.
The post 8 ways to reduce the cost of evals appeared first on Arize AI.
### Alyx gets better at doing things
- date: Fri, 20 Nov 2026
- link: https://arize.com/blog/alyx-gets-better-at-doing-things

Investigate Signal issues, configure Managed Agents, create Decision Judges, and build dashboards with natural language.
The post Alyx gets better at doing things appeared first on Arize AI.
### Is the cheap model good enough? How to test a new model in your agent
- date: Thu, 05 Nov 2026
- link: https://arize.com/blog/how-to-test-a-new-model-in-your-agent/

A paper called GVS5H claims a cheap model in a manager/worker loop closes the gap to frontier models. I tested that against Opus 5.5 in my own agent, step by step: traces, evals, a dataset built from the traces and experiments, then compared pass rate, cost per solved problem and latency.
The post Is the cheap model good enough? How to test a new model in your agent appeared first on Arize AI.
### Arize Phoenix now updates model prices automatically
- date: Mon, 02 Nov 2026
- link: https://arize.com/blog/phoenix-automatic-model-pricing-updates/

Keep built-in model prices up to date with automatic catalog updates between Phoenix releases.
The post Arize Phoenix now updates model prices automatically appeared first on Arize AI.
### Evil Qwen and activation steering: why SBOMs aren’t enough
- date: Fri, 30 Oct 2026
- link: https://arize.com/blog/evil-qwen-activation-steering/

A one-neuron push turns Qwen3.5-4B hostile. At half strength it still does the sums and writes code, and it stops refusing. SBOMs and model signing tell you what you shipped. Only behavioral evals tell you what it does.
The post Evil Qwen and activation steering: why SBOMs aren&#8217;t enough appeared first on Arize AI.
### I put a ghost in Claude Code. Then I evaluated it.
- date: Tue, 27 Oct 2026
- link: https://arize.com/blog/i-put-a-ghost-in-claude-code-then-i-evaluated-it/

I built a Halloween Claude Code mod that grades each turn as a treat or a trick and blocks dangerous commands, then traced and evaluated it with Arize AX.
The post I put a ghost in Claude Code. Then I evaluated it. appeared first on Arize AI.
## E2B
Source: https://e2b.dev/rss.xml | Home: https://e2b.dev/blog

### How to Run AI-Generated Code Safely in an AI Agent Sandbox
- date: Mon, 23 Nov 2026
- link: https://e2b.dev/resources/run-ai-generated-code-safely

Run AI-generated code safely in an AI agent sandbox. E2B gives each session its own microVM and kernel, no secrets, allowlisted egress, and a timeout.
### How Artificial Analysis Puts Frontier Models to the Test with E2B
- date: Tue, 10 Nov 2026
- link: https://e2b.dev/customers/artificial-analysis

How Artificial Analysis uses E2B to run agentic benchmarks on public and pre-release models, from zero to thousands of tasks in seconds.
### NVIDIA Vera brings faster compute to E2B sandboxes
- date: Mon, 09 Nov 2026
- link: https://e2b.dev/resources/nvidia-vera-brings-faster-compute-to-e2b-sandboxes

Faster compute and memory population, with capacity for 1,550 loaded sandboxes on one server. Here’s why Vera matters for E2B’s agent cloud.
### Introducing E2B Workload Identity
- date: Tue, 03 Nov 2026
- link: https://e2b.dev/resources/introducing-e2b-workload-identity

Give each sandbox a signed identity so your backend can verify who is calling and decide what it can access, without distributing long-lived credentials.
### How E2B Uses Its Own Sandboxes to Develop E2B with AI
- date: Mon, 02 Nov 2026
- link: https://e2b.dev/resources/how-e2b-uses-its-own-sandboxes-to-develop-e2b-with-ai

Claude agents work E2B's backlog inside E2B sandboxes: an architect writes the work package, an engineer builds it, AI reviews it and a person signs off before production.
### How Niteshift Runs Full-Stack Coding Agents on E2B
- date: Wed, 28 Oct 2026
- link: https://e2b.dev/customers/niteshift

How Niteshift runs Claude Code, Codex, and other coding agents on E2B's agentic infrastructure, with full Docker dev environments and live previews that resume from memory snapshots in seconds.
## Browserbase
Source: https://www.browserbase.com/sitemap.xml (sitemap fallback; titles fetched per page) | Home: https://www.browserbase.com/blog

### How we use agents to patch, build, and deploy 40M lines of Chromium code in &lt; 1 day
- date: 2026-11-18
- link: https://browserbase.com/blog/how-we-deploy-custom-chromium

### The Browser Blog
- date: 2026-11-18
- link: https://browserbase.com/blog/page/1/

### The Browser Blog
- date: 2026-11-18
- link: https://browserbase.com/blog/page/2/

### The Browser Blog
- date: 2026-11-18
- link: https://browserbase.com/blog/page/3/

### The Browser Blog
- date: 2026-11-18
- link: https://browserbase.com/blog/page/4/

### The Browser Blog
- date: 2026-11-18
- link: https://browserbase.com/blog/page/5/

## Modal
Source: https://modal.com/sitemap.xml (sitemap fallback; titles fetched per page) | Home: https://modal.com/blog

### How Abundant designed efficient rollout architecture with Modal Sandboxes
- date: 2026-11-19
- link: https://modal.com/blog/abundant-efficient-rollout-architecture-with-modal-sandboxes

### Building new research tools for Maya epigraphy on Modal
- date: 2026-11-18
- link: https://modal.com/blog/scaling-intelligence-asya

### Inkling 2 Small is now available on Modal
- date: 2026-11-14
- link: https://modal.com/changelog/inkling-2-small-is-now-available-on-modal

### Scaling Intelligence: A landmark commission and exhibition
- date: 2026-11-13
- link: https://modal.com/blog/scaling-intelligence

### Sandbox resourcing: burst, don
- date: 2026-11-12
- link: https://modal.com/blog/sandbox-bursting

### New Sandbox Events UI for execs, TCP tunnels, and HTTP requests
- date: 2026-11-12
- link: https://modal.com/changelog/new-sandbox-events-ui-for-execs-tcp-tunnels-and-http-requests

## Prime Intellect
Source: https://www.primeintellect.ai/sitemap.xml (sitemap fallback; titles fetched per page) | Home: https://www.primeintellect.ai/blog

### RL Residency: A Retrospective
- date: 2026-11-19
- link: https://www.primeintellect.ai/blog/rl-residency-retrospective

### Introducing Model Factory
- date: 2026-11-18
- link: https://www.primeintellect.ai/blog/introducing-model-factory

### Learnings from Auditing Public Evaluations
- date: 2026-11-03
- link: https://www.primeintellect.ai/blog/auditing-public-evaluations

### Prime Mega MoE: Fast Fused MoE Kernels for Training
- date: 2026-10-29
- link: https://www.primeintellect.ai/blog/prime-mega-moe

### prime-rl 0.10.0: faster training, our new RL loss IPO, and one unified eval stack
- date: 2026-10-19
- link: https://www.primeintellect.ai/blog/prime-rl-0-10-verifiers-0-4

### Moondream is joining Prime Intellect
- date: 2026-10-13
- link: https://www.primeintellect.ai/blog/moondream

## Comet / Opik
Source: https://www.comet.com/blog/feed | Home: https://www.comet.com/blog

### Understanding Your Claude Code Spend: What’s Actually Driving the Cost
- date: Wed, 17 Jun 2026
- link: https://live-comet-marketing-site.pantheonsite.io/blog/claude-code-context-bloat/

I&#8217;ve been spending time looking at how teams are actually using Claude Code, and one thing keeps coming up: most of the cost surprises aren&#8217;t coming from where people expect. The instinct is to look at conversation history — keep prompts tight, avoid long threads, or explore smaller models. That&#8217;s not wrong, but it&#8217;s often [&#8230;]
The post Understanding Your Claude Code Spend: What&#8217;s Actually Driving the Cost appeared first on Comet.
### Build Your Own Judge: When a Fine-Tuned 1.7B Model Beats Jev and LLM-as-a-Judge (and When It Doesn’t)
- date: Thu, 19 Nov 2026
- link: https://live-comet-marketing-site.pantheonsite.io/blog/finetune-judge-vs-jev/

We labelled 1,000 production turns, fine-tuned a 1.7B open model on 600 of them, and tested it against Jev and a gpt-4o-mini LLM-as-a-Judge. It won on declines and scope, not on answer correctness.
The post Build Your Own Judge: When a Fine-Tuned 1.7B Model Beats Jev and LLM-as-a-Judge (and When It Doesn&#8217;t) appeared first on Comet.
### GPT-5, Gemini 2.5, and Claude Sonnet 4.5 Retirement and Deprecation: What Should You Test Before Switching Models?
- date: Tue, 17 Nov 2026
- link: https://live-comet-marketing-site.pantheonsite.io/blog/llm-model-deprecation-what-to-test/

Several of the most-used hosted models retire between November 30, 2026 and January 14, 2027, including GPT-5, Gemini 2.5, and Sonnet 4.5. If you use any of these models, you&#8217;ll need to transition. But upgrading models usually requires more than just swapping out the model parameter in your API calls. On the most obvious level, [&#8230;]
The post GPT-5, Gemini 2.5, and Claude Sonnet 4.5 Retirement and Deprecation: What Should You Test Before Switching Models? appeared first on Comet.
### How we made Opik dataset and experiment ingestion 30× faster
- date: Tue, 17 Nov 2026
- link: https://live-comet-marketing-site.pantheonsite.io/blog/improve-opik-ingestion-30x/

Opik is Comet’s open-source platform for tracing, evaluating, testing, and monitoring LLM and agent applications. It tracks every call an application makes, including prompts, tool calls, retrievals, and LLM outputs. This gives teams tools to understand the application’s behavior, find where it goes wrong, and identify what to improve, from the developer workstation to production. [&#8230;]
The post How we made Opik dataset and experiment ingestion 30× faster appeared first on Comet.
### Optimizing Agentic Remediation for Financial Services with Opik
- date: Fri, 06 Nov 2026
- link: https://live-comet-marketing-site.pantheonsite.io/blog/optimize-finance-agent-with-opik/

Incident remediation agents are quickly emerging as one of the most compelling AI use cases for the enterprise. This is particularly true for large financial institutions, where complex infrastructure and the sheer volume of production signals make it difficult to distinguish genuine incidents from background noise. That&#8217;s where remediation agents step in — they can [&#8230;]
The post Optimizing Agentic Remediation for Financial Services with Opik appeared first on Comet.
### How to Trace and Evaluate a Google ADK Agent with Opik
- date: Thu, 05 Nov 2026
- link: https://live-comet-marketing-site.pantheonsite.io/blog/trace-evaluate-google-adk-agent-opik/

Trace a multi-agent Google ADK app with Opik, fix handoffs that split into two traces, and evaluate it on 23 hard support cases to compare two Gemini models on cost, speed and refund safety.
The post How to Trace and Evaluate a Google ADK Agent with Opik appeared first on Comet.
## Databricks
Source: https://www.databricks.com/rss.xml | Home: https://www.databricks.com/blog

### Retention, context, trust: turning observability data into business impact
- date: Mon, 30 Nov 2026
- link: https://www.databricks.com/blog/retention-context-trust-turning-observability-data-business-impact

It's 2:00 AM and your checkout service is giving errors. Your observability tool...
### Rethinking read replicas for the lakebase architecture
- date: Thu, 26 Nov 2026
- link: https://www.databricks.com/blog/rethinking-read-replicas-lakebase-architecture

The idea behind read replicas makes sense: when your app gets busy, you add a couple...
### Data Modeling Best Practices for an Agentic CDP, Part 1: The Data Foundation
- date: Tue, 24 Nov 2026
- link: https://www.databricks.com/blog/agentic-cdp-data-modeling-data-foundation

A customer saved a jacket to their wishlist on your site 9 days ago. This morning...
### Sharing catalog metadata across data platforms, engines, and agents
- date: Tue, 24 Nov 2026
- link: https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents

We’re excited to announce support for catalog labels – a new capability in the Apache...
### What 5,400 Malicious npm Packages Reveal about Software Supply Chain Risk in 2026
- date: Mon, 23 Nov 2026
- link: https://www.databricks.com/blog/what-5400-malicious-npm-packages-reveal-about-software-supply-chain-risk-2026

Executive summaryThis report is the first of a series of blogs analyzing the supply chain threat landscape...
### Announcing General Availability of native Lakebase Postgres sink for Spark Structured Streaming
- date: Mon, 23 Nov 2026
- link: https://www.databricks.com/blog/announcing-general-availability-native-lakebase-postgres-sink-spark-structured-streaming

Low-latency use cases like fraud detection, live personalization, and real-time feature...
## Patronus AI
Source: https://www.patronus.ai/sitemap.xml (sitemap fallback; titles fetched per page) | Home: https://www.patronus.ai/blog

### GlobeBench: A Benchmark for Text-Based World Models
- date: 2026-11-24
- link: https://www.patronus.ai/blog/globebench

### Steering Reward Hacking in GLM and DeepSeek
- date: 2026-11-24
- link: https://www.patronus.ai/blog/steering-reward-hacking

### Few Word Do Trick: Open Models Cut the Filler
- date: 2026-11-21
- link: https://www.patronus.ai/blog/few-word-do-trick

### Investigating What Open Models Knew When They Answered Questions Incorrectly
- date: 2026-11-18
- link: https://www.patronus.ai/blog/what-open-models-knew

### Who Is the Right Expert for AI?
- date: 2026-11-13
- link: https://www.patronus.ai/blog/right-expert-for-ai

### FigmaTrace: A Training Dataset for Figma Design Workflows
- date: 2026-11-09
- link: https://www.patronus.ai/blog/figmatrace-a-comprehensive-training-dataset-for-figma-design-workflows

## Humanloop
Source: https://humanloop.com/sitemap.xml (sitemap fallback; titles fetched per page) | Home: https://humanloop.com/blog

### OpenAI Agents SDK
- date: 2025-05-06
- link: https://humanloop.com/blog/openai-agents-sdk

### LLM as a Judge
- date: 2025-05-04
- link: https://humanloop.com/blog/llm-as-a-judge

### Prompt Files
- date: 2025-04-05
- link: https://humanloop.com/blog/prompt-files

### Model Context Protocol (MCP) Explained
- date: 2025-04-04
- link: https://humanloop.com/blog/mcp

### What is LLM Observability and Monitoring?
- date: 2025-03-31
- link: https://humanloop.com/blog/llm-monitoring

### 5 LLM Evaluation Tools You Should Know in 2025
- date: 2025-03-19
- link: https://humanloop.com/blog/best-llm-evaluation-tools

## Confident AI (DeepEval)
Source: https://www.confident-ai.com/sitemap.xml (sitemap fallback; titles fetched per page) | Home: https://www.confident-ai.com/blog

### Human-in-the-Loop Workflows for AI Agent Evaluation: Complete Guide
- date: 2026-11-29
- link: https://www.confident-ai.com/blog/human-in-the-loop-ai-agent-evaluation

### Product Changelogs, November 27, 2026
- date: 2026-11-27
- link: https://www.confident-ai.com/docs/changelog/2026/11/27

### How I raised Confident AI&#x27;s $2.2M seed round in 5 days
- date: 2026-11-25
- link: https://www.confident-ai.com/blog/how-i-closed-confident-ais-2-2m-seed-round-in-5-days

### LLM Guardrails for Data Leakage, Prompt Injection, and More
- date: 2026-11-25
- link: https://www.confident-ai.com/blog/llm-guardrails-the-ultimate-guide-to-safeguard-llm-systems

### OWASP Top 10 2025 for LLM Applications: What’s new? Risks, and Mitigation Techniques
- date: 2026-11-25
- link: https://www.confident-ai.com/blog/owasp-top-10-2025-for-llm-applications-risks-and-mitigation-techniques

### The Comprehensive LLM Safety Guide: Navigate AI regulations and Best Practices for LLM Safety
- date: 2026-11-25
- link: https://www.confident-ai.com/blog/the-comprehensive-llm-safety-guide-navigate-ai-regulations-and-best-practices-for-llm-safety

## Langfuse
Source: https://langfuse.com/sitemap.xml (sitemap fallback; titles fetched per page) | Home: https://langfuse.com/blog

### Connect Amazon Bedrock to the AI Gateway with an IAM role
- date: 2026-11-30
- link: https://langfuse.com/changelog/2026-11-30-ai-gateway-bedrock-iam-role

### Use decision models as AI Gateway guardrails
- date: 2026-11-30
- link: https://langfuse.com/changelog/2026-11-30-ai-gateway-decision-model-guardrails

### Screen AI Gateway traffic with OpenAI Moderation and Lakera Guard
- date: 2026-11-30
- link: https://langfuse.com/changelog/2026-11-30-ai-gateway-openai-moderation-lakera-guard

### Build a simple &quot;software factory&quot; loop for your agent
- date: 2026-11-27
- link: https://langfuse.com/blog/2026-11-24-simplest-software-factory-loop

### Skill Management in Langfuse
- date: 2026-11-27
- link: https://langfuse.com/changelog/2026-11-03-skill-management

### Block and redact PII and secrets with AI Gateway guardrails
- date: 2026-11-27
- link: https://langfuse.com/changelog/2026-11-27-ai-gateway-guardrails

## Daytona
Source: https://www.daytona.io/rss.xml | Home: https://www.daytona.io/blog

### How Close Are We to Recursive Self-Improving AI?
- date: Thu, 26 Nov 2026
- link: https://www.daytona.io/dotfiles/how-close-are-we-to-recursive-self-improving-ai

### One Reward, Three OSes: Building Cross-OS RL
- date: Wed, 18 Nov 2026
- link: https://www.daytona.io/dotfiles/one-reward-three-oses-cross-os-rl-on-daytona

### macOS Sandboxes
- date: Tue, 17 Nov 2026
- link: https://www.daytona.io/dotfiles/macos-sandboxes

### 1M to $100M Run Rate in 4 Quarters
- date: Tue, 03 Nov 2026
- link: https://www.daytona.io/dotfiles/1m-to-100m-run-rate-in-4-quarters

### Daytona runs the code, Notte runs the browser
- date: Fri, 30 Oct 2026
- link: https://www.daytona.io/dotfiles/daytona-runs-the-code-notte-runs-the-browser

### Daytona2: Agent Infrastructure Requires More Than Kubernetes
- date: Thu, 29 Oct 2026
- link: https://www.daytona.io/dotfiles/daytona2-agent-infrastructure-requires-more-than-kubernetes

## Runloop
Source: https://www.runloop.ai/sitemap.xml (sitemap fallback; titles fetched per page) | Home: https://www.runloop.ai/blog

### Accrual Moves Coding Agents to the Cloud with Runloop
- date: 2026-08-21
- link: https://runloop.ai/blog/accrual-moves-coding-agents-to-the-cloud-with-runloop

### Trust your agent with a credit card, with Runloop and Kernel
- date: 2026-07-29
- link: https://runloop.ai/blog/trust-your-agent-with-a-credit-card-with-runloop-and-kernel

### ION Deploys AI Agents for Every Customer with Runloop
- date: 2026-06-24
- link: https://runloop.ai/blog/ion-case-study

### Announcing: Transparent Proxy for Runloop Tunnels
- date: 2026-06-24
- link: https://runloop.ai/blog/release-transparent-proxy-for-tunnels

### How Trajectory ran 10,000 concurrent devboxes on Runloop
- date: 2026-06-24
- link: https://runloop.ai/blog/runloop-trajectory-launch-partner-announcement

### Axons: Distributed Event Streams for Agents at Scale
- date: 2026-05-27
- link: https://runloop.ai/blog/axon-release-part-1
