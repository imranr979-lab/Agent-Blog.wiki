# Agent-Blog wiki
A governed multi-agent platform that researches a topic and writes a source-backed blog post, with images, in minutes. Orchestrator-worker multi-agent blog writer (LangGraph, FastAPI, PostgreSQL) with governance controls. 

## Business overview

**The problem.** Teams need accurate, well-sourced technical content at a pace writers cannot sustain. Unreviewed AI drafting is fast but risky: invented facts, links that lead nowhere, text injected through web pages, and uncontrolled spend on model calls.

**The solution.** Agent-Blog turns a topic into a structured blog post. A router decides whether the topic needs live research. Specialized agents plan the outline, write each section in parallel, check every citation and generate supporting diagrams. The result is a Markdown post with images and a download link.

**Why it is trustworthy**

- **Sources are verified.** A link survives only if it came from the evidence the agents actually retrieved. Everything else is removed before publication.
- **Untrusted content is contained.** Web results are screened for malicious instructions, and the remaining text is handed to the model as data, not as commands.
- **Spend is controlled.** The run endpoint can require an API key and enforces a per-client rate limit, because every run makes many paid model calls.
- **Private knowledge stays private.** An optional internal knowledge base applies tenant and group access rules before any ranking, so one team's documents never reach another team's post.
- **Operations are visible.** Runs, rejections, dropped evidence and removed citations are exported as metrics with alert rules.

**Who it is for.** Content, developer-relations and engineering teams that publish technical writing and need a repeatable, auditable process. It is also a reference implementation of production practices for agentic AI: governance, evaluation hooks, observability and infrastructure as code.

![Workflow](https://raw.githubusercontent.com/imranr979-lab/Agent-Blog/main/Architecture/overview.png)


## Platform
![Platform](https://raw.githubusercontent.com/imranr979-lab/Agent-Blog/main/Architecture/platform.png)

## Technical overview
 
| Layer | What it is |
|---|---|
| Frontend | HTML templates and static JavaScript; live progress through server-sent events |
| API | FastAPI: `POST /api/run` (streaming), `GET /api/health`, `GET /metrics`, `GET /api/runs/{id}/download` |
| Orchestration | LangGraph: router, research, orchestrator, parallel workers, reducer (merge, decide images, generate images) |
| State | PostgreSQL checkpoints (durable runs, resume); in-memory mode for tests |
| Models and tools | Anthropic Claude for planning and writing, Tavily web search, Google Gemini for images |
| Governance | Evidence screening, citation allow-list, fenced evidence, API key, rate limit |
| Governed RAG (optional) | Tenant and group access control before ranking, quarantine of suspicious documents at ingest, versioning by content hash |
| Observability | Prometheus metrics and alert rules, Grafana dashboard in the compose stack |
| Platform | Docker, Render blueprint, Terraform for AWS (ECS Fargate, ALB, RDS, Secrets Manager, CloudWatch, SNS), GitHub Actions CI |
 
**How a run works**
1. The request passes the API guard (key and rate limit).
2. The router picks `closed_book`, `hybrid` or `open_book`.
3. For research modes, Tavily and the optional internal knowledge base supply evidence, which is screened and fenced.
4. The orchestrator plans the sections. Workers write them in parallel.
5. Citation enforcement removes any link outside the evidence set.
6. The reducer merges the sections, decides which diagrams are needed (at most three) and places the generated images.
7. Progress streams to the browser as it happens, and the finished post is available to download.
 
## Quality and status
 
- 29 automated tests that need no API keys cover governance, the API and the graph wiring. They run in CI with linting, secret scanning and a container health check.
- This project has no model-quality evaluation set yet. Its "offline" checks verify the controls, not the writing quality.
- The Terraform and deployment workflows are templates. They have not been applied to a live cloud account.
- Injection screening is pattern-based, so it is a first line of defense and not a guarantee.

- [Architecture](Architecture)
- [Governance and Security](Governance-and-Security)
- [Governed RAG](Governed-RAG)
- [Testing and CI](Testing-and-CI)
- [Deployment](Deployment)
- [Observability](Observability)
- [Troubleshooting](Troubleshooting)
