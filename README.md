<p align="center">
  <img src="assets/branding/hero-banner.png" alt="TestNova AI — Intelligent Quality Engineering" width="100%">
</p>

<h1 align="center">TestNova AI</h1>

<p align="center">
  <a href="https://testnova.duckdns.org/">Visit the live website</a>
</p>

<p align="center">
  <strong>Project-scoped AI Quality Engineering</strong>
</p>

<p align="center">
  Evidence-grounded retrieval · Structured test generation · Human-reviewed workflows
</p>

<p align="center">
  TestNova AI connects project documentation, requirements, test-case generation and review,
  configured API checks, and quality analytics in one browser-based workspace.
</p>

<p align="center">
  <a href="#product-tour">Explore the product</a> ·
  <a href="#documentation">Read the documentation</a> ·
  <a href="#implementation-status">Implementation status</a>
</p>

---

## Contents

- [About TestNova AI](#about-testnova-ai)
- [The problem](#the-problem)
- [What TestNova AI does](#what-testnova-ai-does)
- [Product tour](#product-tour)
- [Core capabilities](#core-capabilities)
- [Eight specialized agents](#eight-specialized-agents)
- [Orchestration and workflow lifecycle](#orchestration-and-workflow-lifecycle)
- [RAG and evidence-grounded retrieval](#rag-and-evidence-grounded-retrieval)
- [System architecture](#system-architecture)
- [Technology stack](#technology-stack)
- [Testing and evaluation](#testing-and-evaluation)
- [Deployment notes](#deployment-notes)
- [Implementation status](#implementation-status)
- [Roadmap](#roadmap)
- [Documentation](#documentation)
- [Project information](#project-information)

## About TestNova AI

TestNova AI is a project-scoped quality engineering platform for organizing QA work around project evidence. It supports a flow from uploaded project documents and retrieved source material through requirements analysis, structured test candidates, deterministic checks, advisory review, and quality reporting.

This repository is the **public product showcase**, not the private application source. The technical and product descriptions in this README are grounded in the accompanying documentation PDFs. Their audits are primarily static source inspections; implemented code paths do not by themselves certify runtime behavior or production readiness.

## The problem

The project overview frames a common QA workflow challenge: specifications, requirement notes, test cases, execution records, and release checklists can be spread across different places. Teams then have to repeatedly find context and manually connect evidence to requirements and tests.

The documents describe TestNova AI as a way to keep those records in project context and make evidence easier to retrieve and review. The problem statement is the documentation's framing of the product workflow, not a separately validated customer-research finding.

## What TestNova AI does

The documented user journey connects these activities:

1. **Organize** work in projects scoped to the signed-in owner's workspace.
2. **Ingest** supported project documents, then process and embed them for search.
3. **Understand** project evidence through retrieval, assistant Q&A, and requirements analysis.
4. **Generate** structured test-case candidates with requirement and evidence references.
5. **Review** candidates with deterministic checks and advisory AI findings, while keeping approval with a human.
6. **Observe** persisted execution records, analytics, risk signals, and advisory release-readiness concerns.

The application can also execute explicitly configured HTTPS API checks for approved cases through a backend API. The inspected frontend does not expose a control to start those checks; this is not browser automation or a general-purpose test runner.

## Product tour

These are original application screenshots supplied with the showcase. They illustrate product areas and sample workspace data; screenshot values are not product-wide metrics or performance claims.

### Workspace and orchestration

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong>Overview</strong></p>
      <img src="assets/screenshots/dashboard/overview.png" alt="TestNova AI overview with project context and agent workflow activity" width="100%">
      <p>Project focus, workflow activity, and quality-workspace navigation.</p>
    </td>
    <td width="50%" valign="top">
      <p><strong>Agent orchestration</strong></p>
      <img src="assets/screenshots/dashboard/agent%20orchestration.png" alt="Persisted agent orchestration graph with tasks, dependencies, and review feedback" width="100%">
      <p>A visual view of task states, dependencies, and reviewer feedback.</p>
    </td>
  </tr>
</table>

### Projects and knowledge

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong>Project portfolio</strong></p>
      <img src="assets/screenshots/projects/projects.png" alt="Project portfolio and new project form" width="100%">
      <p>Create, list, select, and delete owned projects from the project area.</p>
    </td>
    <td width="50%" valign="top">
      <p><strong>Upload Center</strong></p>
      <img src="assets/screenshots/upload%20center/upload%20center.png" alt="Upload Center with project document upload and processing status" width="100%">
      <p>Choose a project and document category, upload a file, and inspect its processing status.</p>
    </td>
  </tr>
</table>

### Test cases and QA workflows

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong>Saved test cases</strong></p>
      <img src="assets/screenshots/test%20cases/saved%20test%20cases.png" alt="Saved test cases with priority, severity, and review status" width="100%">
      <p>Review saved candidates and open case details.</p>
    </td>
    <td width="50%" valign="top">
      <p><strong>Workflow setup</strong></p>
      <img src="assets/screenshots/qa%20workflow/workflow%20setup.png" alt="QA workflow setup with project, workflow type, requirements, and scenario choices" width="100%">
      <p>Configure a workflow with project context, prompts, and scenario categories.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong>Workflow history</strong></p>
      <img src="assets/screenshots/qa%20workflow/workflow%20history.png" alt="Workflow history with task states, dependencies, and evidence references" width="100%">
      <p>Inspect persisted workflow stages, task results, and cited evidence.</p>
    </td>
    <td width="50%" valign="top">
      <p><strong>Generated evidence</strong></p>
      <img src="assets/screenshots/qa%20workflow/generated%20evidence.png" alt="Generated test cases with linked requirements and source citations" width="100%">
      <p>Review generated cases alongside requirement links and source references.</p>
    </td>
  </tr>
</table>

### Analytics, release review, and assistant

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong>Quality analytics</strong></p>
      <img src="assets/screenshots/quality%20analytics/analytics%201.png" alt="Test-case statistics and requirement traceability analytics" width="100%">
      <p>Explore persisted test-case distributions and recorded requirement links.</p>
    </td>
    <td width="50%" valign="top">
      <p><strong>Release readiness</strong></p>
      <img src="assets/screenshots/release%20readiness/release%20readiness%201.png" alt="Evidence-based release-readiness concerns and test-case status" width="100%">
      <p>An advisory assessment that explicitly requires human review.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong>AI Assistant</strong></p>
      <img src="assets/screenshots/ai%20assistant/ai%20assistant.png" alt="Project-scoped assistant conversation and workspace panel" width="100%">
      <p>Ask project-scoped questions and inspect conversation threads.</p>
    </td>
    <td width="50%" valign="top">
      <p><strong>Knowledge metrics</strong></p>
      <img src="assets/screenshots/dashboard/knowledge%20metrics.png" alt="Document, chunk, and embedding counts with workspace coverage" width="100%">
      <p>Inspect document processing counts and embedding coverage in the sample workspace.</p>
    </td>
  </tr>
</table>

## Core capabilities

The feature list and user guide classify capabilities by how they are wired in the inspected source and UI. These statuses are not runtime certification.

| Area | Documented capability | Status and qualification |
| --- | --- | --- |
| Projects | Create, list, select, and delete owner-scoped projects. | **Implemented in UI and backend**; project updates are backend-only. |
| Document knowledge | Upload, parse, chunk, embed, search, and manage supported project documents. | **Implemented in source**; the upload journey runs separate sequential processing steps. |
| Project assistant | Project-scoped questions, persisted chat sessions, and retrieved source context for document questions. | **Implemented**; answer quality and runtime provider availability are not verified. |
| Requirements analysis | Extract explicit and inferred requirements, acceptance criteria, ambiguities, and risks from cited evidence. | **Implemented in source**; completeness depends on evidence and model output. |
| Test generation | Produce structured test candidates with steps, expected results, priority, severity, and requirement/evidence links. | **Implemented** through QA workflows; review remains separate. |
| Test-case review | Inspect, edit, evaluate, approve, reject, or delete saved cases. | **Implemented**; AI review is advisory and approval is a human action. |
| QA workflows | Start and inspect five workflow templates, tasks, dependencies, attempts, and recovery of eligible runs. | **Implemented**; execution is in-process, not dispatched through a durable external queue. |
| Configured API checks | Execute an explicitly configured HTTPS request for an approved case, with a host allowlist and network checks. | **Backend only**; no frontend execution control. Not browser automation. |
| Analytics and release review | View document, test-case, traceability, execution, risk, and workflow information. | **Implemented**; release-readiness outputs are advisory, not a validated release gate. |

Supported upload formats documented in the feature list and user guide are **TXT, CSV, JSON, PDF, DOCX, and XLSX**. Document ingestion, processing, and embedding are distinct backend operations; a successful upload alone does not mean a document is searchable.

## Eight specialized agents

The agent names and responsibilities below follow the official feature list, multi-agent architecture document, and project overview.

| Agent | Documented responsibility |
| --- | --- |
| `KnowledgeAgent` | Retrieves relevant, project-scoped knowledge through `RetrievalService`; it does not make a direct LLM call. |
| `RequirementsAnalysisAgent` | Extracts evidence-cited requirements, acceptance criteria, ambiguities, and risks. |
| `TestGenerationAgent` | Coordinates structured test-case generation and persistence through the generation service. |
| `ReviewAgent` | Evaluates saved test cases and returns advisory findings and recommendations; human approval is separate. |
| `ChangeRiskAgent` | Assesses supplied change context against retrieved project evidence. Its risk score is not a calibrated metric. |
| `TestAnalysisAgent` | Analyzes persisted test-execution history and failure patterns; output validation is partial. |
| `QualityInsightAgent` | Combines project, document, and execution analytics into advisory quality insights. |
| `BugAnalysisAgent` | Correlates bug-report evidence, failed executions, requirements, and candidate test cases; it is not a verified defect detector. |

<p align="center">
  <img src="assets/architecture/Multi-Agent%20Architecture%20Overview.png" alt="Multi-agent architecture overview" width="100%">
</p>
<p align="center"><sub>Multi-agent architecture overview. The documented agent names and responsibilities are listed above.</sub></p>

The agents share a `BaseAgent.run(AgentContext) → AgentResult` contract in the documented backend. They are Python classes within a single backend, not separately deployed agent services. Some agents are invoked through workflow history; selected direct API calls do not create a unified agent-execution history record.

## Orchestration and workflow lifecycle

The Orchestrator classifies a request into one of five documented templates. `WorkflowService` persists workflow runs, tasks, and attempts, then schedules dependency-ready tasks. Independent ready tasks may run concurrently in a process-local thread pool. Agents do not directly message one another; the orchestrator routes discrete tasks and passes assembled context.

| Workflow template | Documented flow |
| --- | --- |
| `full_qa_workflow` | Requirements analysis, change-risk analysis, and test analysis start independently; bug analysis and quality insights follow their dependencies; generation, deterministic validation, advisory review, and aggregation complete the flow. |
| `test_generation` | Requirements analysis → test generation → deterministic validation → advisory review → aggregation. |
| `bug_analysis` | Bug analysis → aggregation. |
| `change_risk_analysis` | Change-risk analysis → aggregation; requires a change summary. |
| `quality_insights` | Test analysis → quality insights → aggregation. |

### Workflow lifecycle

1. **Start:** an authenticated, project-scoped request selects a template and supplies optional requirements, documents, categories, or change context.
2. **Persist and schedule:** the backend creates the run and task records, then queues in-process background execution.
3. **Resolve dependencies:** dependency-ready tasks run; failed prerequisites can block or skip dependent tasks.
4. **Generate and validate:** generated cases pass deterministic structure, reference, coverage, duplicate, and completeness checks.
5. **Review:** an agent provides advisory findings. A person retains approval or rejection authority.
6. **Aggregate and inspect:** outputs, task states, attempts, and evidence references are persisted for workflow and analytics views.
7. **Resume eligible runs:** failed or partially completed workflows can be rescheduled through the resume operation.

<p align="center">
  <img src="assets/architecture/TestNova%20AI%20Agent%20Workflow%20Infographic.png" alt="Agent workflow lifecycle" width="100%">
</p>
<p align="center"><sub>Agent workflow illustration; the documented workflow templates and execution boundaries are described above.</sub></p>

The documented generation lifecycle allows up to three generation attempts (the initial attempt plus two regenerations based on validation findings). Selected retryable review failures can receive one additional retry. These are workflow-level controls and are separate from LLM provider retries.

**Operational boundary:** workflow execution uses FastAPI in-process background tasks and a process-local thread pool, not a durable external queue. Process termination can interrupt work, and recovery is request-driven. Workflow status labels describe persisted records; they do not prove reliability across restarts or multiple workers.

## RAG and evidence-grounded retrieval

The documented retrieval-augmented generation pipeline is project-scoped and stores vector data in the application database rather than a separate vector-database service.

<p align="center">
  <img src="assets/architecture/TestNova%20AI%20RAG%20Pipeline%20Architecture.png" alt="RAG pipeline architecture" width="100%">
</p>
<p align="center"><sub>RAG pipeline illustration; implementation details and limitations are documented in the table below.</sub></p>

| Stage | Documented implementation |
| --- | --- |
| Validate and store | Validates file extension, MIME type, filename, byte limits, and content structure; uploaded files are stored on the backend's local filesystem. |
| Extract text | Supports TXT, CSV, JSON, PDF, DOCX, and XLSX. PDF extraction is text-based; image-only PDF OCR is not implemented. |
| Chunk | Word-based chunks default to 120 words with 30 words of overlap. Chunking is not semantic or tokenizer-aware. |
| Embed | Sentence Transformers `all-MiniLM-L6-v2` produces normalized 384-dimensional vectors. |
| Persist | SQLAlchemy models store documents, chunks, and embeddings in PostgreSQL with pgvector. |
| Retrieve | Project-scoped cosine-distance search supports optional document and source-type filters; default top-k is 4, with a documented maximum of 20. |
| Build context | Retrieved chunks retain citation metadata; the shared context builder deduplicates chunk IDs and uses an approximate character budget (about four characters per token). |
| Ground outputs | Assistant responses and selected agent tasks use project context. Test generation validates cited chunk IDs against retrieved project evidence and persists evidence links. |

Upload, document processing, and embedding generation are separate synchronous operations. The user interface chains them sequentially, but a mid-flow failure may require inspection before retrying. The knowledge-base readiness endpoint reports counts and readiness; it does not perform indexing or guarantee that every chunk has an embedding.

### Retrieval and evidence limitations

- The RAG audit found no operational pgvector similarity index established by the inspected migrations; production-scale retrieval speed is therefore unverified.
- Retrieval evaluation code computes Precision@K, Recall@K, MRR, and source-attribution accuracy over supplied arrays, but no labeled-corpus benchmark against production retrieval was established.
- A valid evidence ID confirms the reference exists in the retrieved evidence set; it does not establish that the text semantically entails a generated claim.
- Image-only PDF OCR, hybrid retrieval, reranking, query expansion, and calibrated similarity thresholds are not documented as implemented.
- Prompt-injection protections are not uniform across all retrieval consumers, and transient chat context is not durably recorded in every case.

## System architecture

The software architecture document describes TestNova AI as a **layered modular monolith**: a React single-page application communicates over HTTP with one FastAPI backend. Domain services, agent classes, retrieval, and LLM adapters run within that backend; there are no independently deployed agent microservices or external distributed worker tiers in the inspected source.

```text
Browser
  React SPA (Vite, React Router, Axios)
      │ HTTP / configured /api proxy
      ▼
FastAPI modular monolith
  Routers → Pydantic validation/auth → domain services
      ├── Agent Orchestrator + WorkflowService
      ├── Document processing + retrieval + context building
      ├── LLMService → LLMRouter → Gemini / Groq adapters
      └── SQLAlchemy → configured SQL database (PostgreSQL + pgvector documented)

Backend local filesystem: uploaded files and local telemetry/artifacts
```

<p align="center">
  <img src="assets/architecture/TestNova%20AI%20System%20Architecture.png" alt="TestNova AI system architecture" width="100%">
</p>
<p align="center"><sub>System architecture illustration; refer to the architecture description above for the source-audited components and boundaries.</sub></p>

The backend uses synchronous SQLAlchemy sessions and service-layer database access; no separate repository abstraction is documented. Alembic is used for migrations, but the architecture audit reports that the migration history is not a complete empty-database baseline.

### Database schema

<p align="center">
  <img src="assets/architecture/TestNova%20AI%20Database%20Schema%20Architecture.png" alt="TestNova AI database schema architecture" width="100%">
</p>
<p align="center"><sub>Database schema illustration; persistence technologies and documented migration limitations are summarized above.</sub></p>

## Technology stack

| Layer | Technologies identified in the PDFs |
| --- | --- |
| Frontend | React 19 (JSX), Vite, React Router, Axios, Tailwind CSS, Motion, Lucide, Recharts |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Persistence | SQLAlchemy, PostgreSQL, Alembic, pgvector |
| Embeddings and retrieval | Sentence Transformers `all-MiniLM-L6-v2`; 384-dimensional vectors and cosine-distance retrieval |
| LLM integration | Provider-neutral LLM service/router with Gemini and Groq adapters |
| Workflow execution | FastAPI background tasks and a process-local thread pool |
| File and telemetry storage | Backend local filesystem; in-memory and optional local JSONL telemetry |

<p align="center">
  <img src="assets/technology/TestNova%20AI%20Technology%20Stack.png" alt="TestNova AI technology stack illustration" width="100%">
</p>
<p align="center"><sub>Technology stack illustration; the verified stack is listed in the table above.</sub></p>

These are technologies reported by the source-audit PDFs, not independently verified versions or a guarantee about a particular deployment.

## Testing and evaluation

The Testing & Evaluation Report is explicit about its evidence limits: its counts are static source inventories. The audit did not execute the test suites, build, lint, coverage collection, migrations, database checks, or external LLM calls.

| Evidence in the documentation | Result and qualification |
| --- | --- |
| Backend test inventory | 45 test modules and 481 declared functions/methods; declarations are not pass results. |
| Frontend test inventory | 11 files and 43 declared test/`it` cases; build and lint checks are not UI tests. |
| Test-generation evaluation | Deterministic checks cover schema, evidence-ID linkage, requirement coverage, duplicate detection, completeness, and diversity. Synthetic benchmark scoring exists; structural proxies do not prove semantic correctness or usefulness. |
| Retrieval evaluation | Metric helpers cover Precision@K, Recall@K, MRR, and source-attribution accuracy over supplied inputs. A representative labeled-corpus run against production retrieval is not established. |
| Agent-level evaluation | Implementation or workflow tests exist for some agents, but dedicated human-rated semantic benchmarks are not established across all eight agents. |
| Current test status | Current pass status and coverage are unverified. No current test execution result or coverage percentage is claimed. |

The report recommends executing backend and frontend suites in a controlled environment, separating test results from build/lint, adding coverage and CI, evaluating retrieval on labeled project data, and expanding agent-specific, end-to-end, restart-recovery, and multi-worker evaluations. Retained historical benchmark artifacts described in the PDFs are not proof of reproducibility or production representativeness.

## Deployment notes

The PDFs describe both repository configuration and an owner-reported deployment. These are separate evidence types and neither is presented here as an independently audited live environment.

### Configuration documented in the source audit

- `vercel.json` configures a frontend build and an `/api/*` rewrite to a Python function that invokes FastAPI. This records a configured target; it does not establish the active deployment.
- Local development proxies `/api` to a backend at `localhost:8000`.
- Uploaded files are stored on the backend's local filesystem. The architecture audit notes that this conflicts with ephemeral serverless storage unless persistent storage is separately provided.
- No Docker/Compose or repository Nginx deployment setup was found in the inspected tree. The PDFs do not provide a complete deployment runbook in this showcase.

### Owner-reported deployment notes

The Project Overview reports a deployment at [testnova.duckdns.org](https://testnova.duckdns.org) on an Oracle Cloud Ubuntu VM, with Nginx, Uvicorn managed by systemd, and PostgreSQL/Supabase. It also records owner-reported HTTPS renewal and reboot checks. These reports were not independently verified by the static audit; a full database restore test and automated backup schedule were not completed.

## Implementation status

The labels below follow the documentation's definitions: **Implemented** means a source-code path was identified; **Partially implemented** means a material user-facing or operational step is missing; **Unverified** means static inspection cannot establish runtime or production behavior.

| Capability | Documented status | Boundary |
| --- | --- | --- |
| Project and document flows | **Implemented in source** | Runtime behavior and production database behavior were not verified in the audits. |
| Knowledge base and semantic search | **Implemented in source** | Retrieval quality, production indexing performance, and labeled-corpus results are unverified. |
| Requirements analysis, generation, and review | **Implemented in source** | Review findings are advisory; semantic quality and human approval remain separate. |
| Workflow orchestration and persisted tasks | **Implemented in source** | Dispatch is in-process and non-durable across process loss. |
| Project management | **Partially implemented** | Backend project update exists; the inspected frontend has no edit flow. |
| Configured API test execution | **Partially implemented / backend only** | Endpoint exists for approved cases; no frontend trigger is exposed. |
| Human-review annotation persistence | **Partially implemented** | Migration groundwork exists without a complete ORM, API, or UI integration. |
| Production readiness | **Unverified** | The PDFs do not certify production operation, release fitness, or security compliance. |

The documents identify no specific work items as **currently in progress**. For that reason, partial integrations are labeled as such rather than presented as active development.

## Roadmap

This section separates existing source capabilities from recommendations recorded in the architecture, RAG, and testing audits. Recommendations are **not delivery commitments**; no schedule or owner is published in these PDFs.

### Implemented foundations (static source audit)

- Project-scoped knowledge ingestion, retrieval, and cited evidence paths.
- Eight agent classes and five dependency-aware workflow templates.
- Structured test generation with deterministic validation and separate human approval.
- Persisted workflow tasks, attempts, execution records, and project analytics.

### In progress

The documentation does not identify any roadmap item as currently in progress.

### Planned or recommended future work

| Priority in source documents | Recommended work |
| --- | --- |
| P0 in testing report | Run backend and frontend suites in a controlled environment; record commit-linked results and separate build/lint output. |
| High / P1 | Add durable workflow dispatch and restart-safe recovery; validate concurrency across workers. |
| High / P1 | Resolve local-filesystem uploads for the hosting model, and establish a complete, tested migration baseline. |
| P1 | Build a versioned labeled retrieval benchmark against production retrieval; evaluate semantic citations and all agents consistently. |
| P1 | Add coverage reporting and CI, and make provider/model comparison runs reproducible. |
| P2 / Medium | Expand frontend component and end-to-end coverage; test process-restart and multi-worker workflow behavior. |
| Additional audit recommendations | Calibrate tokenizer-aware context budgets, provision/document a vector index, improve upload readiness and recovery, standardize structured output validation, and strengthen prompt-injection defenses. |
| Additional operational recommendations | Add shared rate limiting and centralized observability; establish automated backups and tested restore procedures; evaluate team collaboration/RBAC and complete human-review annotation integration. |

## Documentation

The following PDFs are existing repository documents. Their filenames are preserved; links use URL-encoded spaces and punctuation for reliable GitHub rendering.

| Document | What it covers |
| --- | --- |
| [TestNova AI — Project Overview.pdf](docs/TestNova%20AI%20%E2%80%94%20Project%20Overview.pdf) | Product scope, user journey, architecture, RAG, stack, status, and owner-reported deployment notes. |
| [TestNova AI — Official Feature List.pdf](docs/TestNova%20AI%20%E2%80%94%20Official%20Feature%20List.pdf) | Capability inventory and implemented/partial boundaries. |
| [TestNova AI — Multi-Agent Architecture Documentation.pdf](docs/TestNova%20AI%20%E2%80%94%20Multi-Agent%20Architecture%20Documentation.pdf) | Agent responsibilities, workflow templates, orchestration, LLM routing, and operational limits. |
| [TestNova AI — RAG Pipeline Architecture & Evaluation.pdf](docs/TestNova%20AI%20%E2%80%94%20RAG%20Pipeline%20Architecture%20%26%20Evaluation.pdf) | Document ingestion, embeddings, retrieval, evidence traceability, and evaluation gaps. |
| [TestNova AI — Software Architecture Documentation.pdf](docs/TestNova%20AI%20%E2%80%94%20Software%20Architecture%20Documentation.pdf) | Component boundaries, system architecture, persistence, security, configuration, and deployment findings. |
| [TestNova AI — Testing & Evaluation Report.pdf](docs/TestNova%20AI%20%E2%80%94%20Testing%20%26%20Evaluation%20Report.pdf) | Static test inventory, AI evaluation status, retained benchmark artifact qualifications, and validation recommendations. |
| [TestNova AI — API Documentation.pdf](docs/TestNova%20AI%20%E2%80%94%20API%20Documentation.pdf) | Declared FastAPI routes, request schemas, authentication, response conventions, and API limitations. Static audit only; live endpoints and OpenAPI availability are unverified. |
| [TestNova AI — User Guide.pdf](docs/TestNova%20AI%20%E2%80%94%20User%20Guide.pdf) | User-facing setup, project and document flows, workflows, test-case review, assistant, and feature availability. |

## Project information

- **Repository purpose:** Public showcase; the private application source is not included here.
- **Documentation basis:** PDFs dated 25 November 2026 and based primarily on static source inspection. Owner-reported deployment notes are identified separately.
- **Human oversight:** AI review and release-readiness outputs are advisory. Human approval remains a distinct action, and a release-readiness assessment is not deployment approval.
- **Results and metrics:** No product-wide performance, benchmark, or quality claim is made. Values visible in screenshots represent example workspace snapshots.
- **License:** No license is specified in this showcase repository.
