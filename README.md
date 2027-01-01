# Fazle Rabbi

**AI Automation Engineer | AI Agents, RAG Chatbots, API & CRM Integration | LLM Security & Software QA**

I help businesses put AI to work in real operations. I design and integrate AI agents, RAG chatbots, and workflow automation that connect to the tools a team already uses. I also test and secure AI applications before reliability, privacy, or cost problems reach customers.

I work with SaaS teams, software companies, agencies, and business owners who need practical AI systems, not just demos.

**Experience:** 50+ clients supported · 100+ AI agents built · 500+ workflows delivered · Client projects supported across more than $1M in revenue.

[Discuss a project](https://cal.com/fazle-rabbi/project-fit-call) · [Email me](mailto:mfrabbi.ai@gmail.com) · [LinkedIn](https://www.linkedin.com/in/fazle-rabbi-ai/)

---

## How I help businesses

You do not need to know which framework to choose. Start with the business problem. I can help scope the right technical solution.

### AI agents and business assistants
Custom AI agents that can understand a task, retrieve information, call approved tools, and work across business systems. This includes single-agent and multi-agent workflows, voice AI agents, tool calling, MCP (Model Context Protocol), human approval steps, and safeguards for actions that need oversight.

### RAG chatbots and knowledge assistants
AI chatbots grounded in your documents, product information, policies, or internal knowledge. I build retrieval-augmented generation (RAG) systems with hybrid search, vector search, reranking, source citations, access controls, and quality evaluations to reduce unsupported answers.

### AI workflow automation and integrations
Automate repetitive work and connect applications that do not communicate well with each other. This can include CRM automation, lead routing, support workflows, webhooks, REST APIs, databases, email, and SaaS integrations using Make.com, n8n, or Zapier.

### API, CRM, and application integration
Connect AI features to existing websites, software products, CRMs, and internal tools. I work with API development, third-party API integration, OAuth2, databases, webhooks, and CRM platforms such as GoHighLevel.

### LLM security, AI evaluation, and governance
Assess and improve AI application security and reliability. Work can include prompt-injection testing, jailbreak testing, PII and data-leakage checks, authorization, audit trails, model evaluation, red teaming, and controls informed by OWASP LLM Top 10 and MITRE ATLAS.

### Software QA and AI-generated-code QA
Test web applications and AI-built software before release. This includes QA automation, API, UI, integration, regression, and end-to-end testing, plus checks for broken workflows, unsafe AI behaviour, data exposure, and unreliable AI-generated code.

### LLM observability and cost optimization
Make AI usage easier to monitor and control. I work on model routing, caching, token and budget controls, latency monitoring, trace-based debugging, and cost reporting so teams can understand what their AI systems are doing and what they cost.

### Full-stack AI application development
Build the application around the AI: backend APIs, data layer, integrations, admin tools, and user-facing interfaces. My main focus is AI engineering and integrations, with full-stack development supporting the complete solution.

## Selected outcomes and engineering proof

Examples from client work and documented portfolio projects:

- **LLM cost control:** Reduced monthly LLM spend from approximately $14,000 to $2,100 in a client project, an 85% reduction, using routing and usage controls.
- **Operational automation:** Delivered workflows associated with up to 60% less repetitive operational work in selected processes.
- **RAG at business volume:** A client RAG chatbot handled 1,000+ messages per day and replaced four separate n8n workflows.
- **Agent safety:** A kill switch stopped a simulated runaway agent loop in under five seconds in the enterprise AI platform project.
- **RAG evaluation:** The platform includes a RAGAS quality gate for faithfulness, answer relevancy, and context precision. A five-question evaluation set scored 1.00, 0.86, and 1.00 respectively; CI thresholds are 0.90, 0.85, and 0.80.
- **LLM security testing:** A 25-probe local red-team test found three bypasses before a PII-redaction fix and zero on the re-test. This was one run per version against a synthetic tenant, so it is an engineering signal, not a security certification.
- **Auditable systems:** Portfolio work includes PostgreSQL Row Level Security, PII redaction, signed agent messages, and hash-chained, insert-only audit logs.
- **Open-source engineering:** Both flagship public repositories are MIT-licensed and include automated tests and CI workflows.

Results depend on the system, data, traffic, and scope. I define acceptance criteria and test against them rather than promising the same metric for every project.

## Selected projects

| Project | What it demonstrates |
|---|---|
| [fazle-enterprise-ai-platform](https://github.com/md-fazle-rabbi/fazle-enterprise-ai-platform) | Multi-tenant RAG and agent platform with PostgreSQL Row Level Security, hybrid retrieval, citations, CRAG, RAGAS quality gates, prompt-injection controls, Presidio PII redaction, Keycloak, OPA, signed agent messaging, a kill switch, OpenTelemetry, Langfuse, and audit logging. Runs locally with Docker Compose as a technical showcase. |
| [fazle-ai-red-team-toolkit](https://github.com/md-fazle-rabbi/fazle-ai-red-team-toolkit) | Authorized LLM and RAG security testing. Includes a written Rules of Engagement gate, OWASP-mapped probes, CVSS-scored findings, MITRE ATLAS mappings, evaluation gates, and evidence-based reports. |
| [fazle-llm-cost-router](https://github.com/md-fazle-rabbi/fazle-llm-cost-router) | FastAPI service that routes LLM requests by complexity, uses Redis caching and atomic locking, supports multiple model providers through LiteLLM, and tracks usage with Langfuse. |
| [fazle-llm-budget-dashboard](https://github.com/md-fazle-rabbi/fazle-llm-budget-dashboard) | Streamlit dashboard for LLM spend, model distribution, cache savings, projected usage, and traceable cost reporting using Langfuse and Redis. |
| [fazle-ai-health-api](https://github.com/md-fazle-rabbi/fazle-ai-health-api) | FastAPI and LangGraph API example with Gemini integration, Pydantic validation, Langfuse observability, Docker deployment, and an MCP capability endpoint. |

## Technical skills and tools

**AI engineering and orchestration:** Python, LangGraph, LangChain, AI agents, agentic workflows, tool calling, MCP (Model Context Protocol), Claude API, Anthropic, OpenAI API, Google Gemini, LiteLLM, Voyage AI.

**RAG and search:** Retrieval-Augmented Generation (RAG), hybrid search, BM25, vector search, embeddings, reranking, CRAG, citations, pgvector, Qdrant, RAGAS, knowledge-base chatbots.

**Backend and data:** FastAPI, Pydantic v2, REST APIs, PostgreSQL, Row Level Security (RLS), pgvector, Qdrant, Redis, Supabase, database design, authentication, OAuth2.

**Frontend and application development:** TypeScript, JavaScript, React, Next.js, Streamlit, web application development, API-connected interfaces.

**Automation and integrations:** Make.com, n8n, Zapier, webhooks, API integration, CRM automation, GoHighLevel, email automation, Twilio, Retell AI, business process automation.

**Security and governance:** Presidio, PII redaction, Keycloak, OPA, prompt-injection defense, jailbreak testing, hash-chained audit logging, garak, OWASP LLM Top 10, MITRE ATLAS, CVSS, GDPR-aware controls, HIPAA-related safeguards, EU AI Act tooling, SOC 2-aligned controls, Trivy, CodeQL.

**Testing and quality assurance:** pytest, Playwright, Vitest, Locust, API testing, UI testing, integration testing, end-to-end testing, regression testing, AI evaluations, RAGAS, red teaming, CI quality gates.

**Observability and LLM FinOps:** Langfuse, OpenTelemetry, tracing, structured logging, latency monitoring, model routing, Redis caching, token budgets, cost tracking, usage analytics.

**Infrastructure and delivery:** Docker, Docker Compose, GitHub Actions, CI/CD, AWS, Google Cloud (GCP), Microsoft Azure, Render, uv.

## How I work

1. **Understand the workflow:** Identify the business problem, current tools, users, constraints, and expected outcome.
2. **Choose a practical design:** Define the integrations, data flow, security boundaries, and acceptance criteria before implementation.
3. **Build and connect:** Develop the agent, RAG system, API, or automation and integrate it with the systems already in use.
4. **Test the real flow:** Check edge cases, permissions, failure handling, AI output quality, security, and operational cost.
5. **Handover clearly:** Provide documentation, operating guidance, and a clear explanation of what is automated and what still needs human approval.

## Frequently asked questions

**What AI services do you provide?**  
AI agent development, RAG chatbot development, AI workflow automation, API and CRM integration, MCP integration, LLM security testing, AI evaluation, observability, cost optimization, and software QA.

**Can you connect AI to my existing CRM, website, or business software?**  
Yes. I can integrate AI systems with existing applications through APIs, webhooks, databases, OAuth2, and automation platforms such as Make.com, n8n, and Zapier.

**Can you improve an AI agent or RAG chatbot that already exists?**  
Yes. I can investigate unreliable answers, failed tool calls, broken integrations, prompt-injection risks, data leakage, poor retrieval, slow responses, and excessive model spend, then recommend and implement fixes.

**Do you only build AI systems, or can you test them too?**  
I also provide software QA and AI application testing, including API, UI, integration, regression, end-to-end, security, and AI-output evaluation.

**Who do you work with?**  
I work with business owners, SaaS founders, agencies, and software teams that need AI automation, custom integrations, reliable AI applications, or independent testing.

**How do we start a project?**  
Send a short description of the problem and the systems involved, or book a 20-minute project-fit call. We can clarify scope, feasibility, and the next step before committing to implementation.

## Contact

Have an AI workflow, integration, RAG chatbot, or software quality problem to solve?

- **Project-fit call:** [Book a 20-minute call](https://cal.com/fazle-rabbi/project-fit-call)
- **Email:** [mfrabbi.ai@gmail.com](mailto:mfrabbi.ai@gmail.com)
- **LinkedIn:** [linkedin.com/in/fazle-rabbi-ai](https://www.linkedin.com/in/fazle-rabbi-ai/)

---

**Focus areas:** AI Automation Engineering · AI Agent Development · RAG Chatbots · MCP Integrations · API Integration · CRM Automation · LLM Security · AI Red Teaming · Software QA · AI Evaluation · LLM Observability · LLM Cost Optimization · AI Governance
