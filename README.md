<!-- Albano Nebula — GitHub Profile -->

<div align="center">

  <a href="mailto:henrialbano@hotmail.com">
    <img src="https://img.shields.io/badge/✉_Email-080c14?style=for-the-badge&color=00d4ff" />
  </a>
  
  <a href="https://linkedin.com/in/henrialbano">
    <img src="https://img.shields.io/badge/LinkedIn-080c14?style=for-the-badge&color=a78bfa" />
  </a>
  
  <a href="https://noalab.vercel.app/">
    <img src="https://img.shields.io/badge/Website-080c14?style=for-the-badge&color=ffb020" />
  </a>

</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/Heinric/galaxy-profile/main/assets/generated/galaxy-header.svg" width="850"/>
</div>

### Hi, I'm Henrique 👋

Senior software engineer with 13 years building backend and cloud-native systems. I work mostly with
**Python and Go** on **AWS, Kubernetes, and Terraform**: event-driven microservices, data pipelines, and
generative AI in production (Amazon Bedrock, RAG, tool use). Previously Principal Engineer, leading a
team of 6; most recently a platform engineer on multi-cloud Python services and cloud cost optimization
at SAP. My background in information security shapes how I design: security is part of the architecture,
not a final step. Based in Florianópolis, Brazil.

**Featured projects**

The AI and security projects are study labs with synthetic data. All six have tests, evals where an LLM
is involved, and a CI pipeline with security checks (gitleaks, CodeQL, Semgrep, and dependency and
container scanning).

*AI engineering*

- [**payment-dispute-agent**](https://github.com/Heinric/payment-dispute-agent): LangGraph agent for Pix
  and card disputes at a digital bank. RAG over internal policies, evals in CI that reward abstaining over
  guessing, analyst feedback stored as memory, and `interrupt()` so no dispute opens without human approval
- [**review-insights-agent**](https://github.com/Heinric/review-insights-agent): multi-tenant review analysis
  with map-reduce summarization (about 78% smaller final prompt), hybrid search on PostgreSQL + pgvector,
  a reply agent with human review, an MCP server, and OpenTelemetry tracing with token counts
- [**finops-rightsizing**](https://github.com/Heinric/finops-rightsizing): finds idle and oversized resources
  in AWS, Azure, and GCP cost exports (FOCUS schema), estimates savings with deterministic rules, and uses
  an LLM only to explain each change to the owning team
- [**kafka-llm-pipeline**](https://github.com/Heinric/kafka-llm-pipeline): Go producer and Python consumer
  that classify reviews with an LLM in micro-batches over Kafka, with per-tenant ordering, idempotent writes
  to PostgreSQL, retries with backoff, and a replayable dead-letter queue

*Security*

- [**llm-guardrails**](https://github.com/Heinric/llm-guardrails): input, output, and tool-call checks for
  LLM apps, measured in CI against attacks based on the OWASP Top 10 for LLM Applications (2025)
- [**owasp-top10-api**](https://github.com/Heinric/owasp-top10-api): store API (FastAPI) with a control
  and an attack test for each OWASP Top 10:2025 category, plus a written threat model

*Platform*

- [**platform-lab**](https://github.com/Heinric/platform-lab): multi-cloud platform lab with Terraform,
  Helm, and Kubernetes (AWS, Azure, and GCP simulated locally), plus tested Python automation and CI
- [**NoAlab website**](https://github.com/Noalab-Develop/platform): bilingual Next.js site with Terraform-managed
  Vercel environments and CI ([live](https://noalab.vercel.app/))

<br/>

<div align="center">
  <img src="https://raw.githubusercontent.com/Heinric/galaxy-profile/main/assets/generated/stats-card.svg" width="850"/>
</div>

<br/>

<div align="center">
  <img src="https://raw.githubusercontent.com/Heinric/galaxy-profile/main/assets/generated/tech-stack.svg" width="850"/>
</div>

<br/>

<div align="center">
  <img src="https://raw.githubusercontent.com/Heinric/galaxy-profile/main/assets/generated/about-card.svg" width="850"/>
</div>

<br/>

<div align="center">
  <img src="https://raw.githubusercontent.com/Heinric/galaxy-profile/main/assets/generated/projects-constellation.svg" width="850"/>
</div>

