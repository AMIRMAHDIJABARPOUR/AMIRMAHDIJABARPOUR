# Amir Mahdi Jabbarpour

**Python Software Engineer | Backend Development & Data Engineering**

I build database-backed APIs and data-processing systems in Python, with an emphasis on clear architecture, access control, data integrity, and automated testing. My work includes a deployed task management API and a multi-user Persian document analysis platform that converts unstructured documents into searchable, source-linked data.

I'm a Computer Engineering undergraduate (expected graduation: August 2027), with approximately eight months of collaborative project work. I'm open to internships and junior software engineering roles in backend development and data engineering.

[Explore my repositories](https://github.com/AMIRMAHDIJABARPOUR?tab=repositories) · [Task Management API source code](https://github.com/AMIRMAHDIJABARPOUR/Taskmanager) · [Live API documentation](https://taskmanager-bdnp.onrender.com/api/docs/swagger/)

## Featured Projects

| Project | Engineering focus | Access |
| --- | --- | --- |
| [Persian Document Processing & Analysis Platform](#persian-document-processing--analysis-platform) | Document ingestion, data pipelines, multi-user architecture, analytical APIs | Private repository |
| [Task Management API](#task-management-api) | REST APIs, JWT, role-based permissions, workflow validation, testing, deployment | [Code](https://github.com/AMIRMAHDIJABARPOUR/Taskmanager) · [Swagger UI](https://taskmanager-bdnp.onrender.com/api/docs/swagger/) |
| [SEO Analyzer](#seo-analyzer) | FastAPI, web data extraction, rule-based evaluation, structured reporting | Overview below |
| [Django Weblog](#django-weblog) | Server-rendered web applications, content management, relational modeling | [Code](https://github.com/AMIRMAHDIJABARPOUR/Django_Weblog) |

### Persian Document Processing & Analysis Platform

A multi-user application for processing and analyzing Persian documents. The platform connects a modular Python data pipeline to a Django backend, preserving the evidence behind extracted information while making validated results available for SQL queries and analytical dashboards.

**Tech stack:** Python, Django, Django REST Framework, PostgreSQL, Django ORM, JWT, JSON, pytest

**What the platform does**

- Accepts Persian PDF, DOCX, TXT, and Excel documents, including batch uploads and ZIP/RAR archives.
- Manages user-owned projects, documents, processing runs, and individual document outcomes.
- Extracts people, organizations, dates, financial amounts, and relationships using rule-based methods.
- Normalizes and validates extracted values, resolves entity identities, and detects duplicate records.
- Preserves original extracted values and source evidence in JSON alongside normalized relational data.
- Provides project-scoped search, filtering, pagination, relationship graphs, financial dashboards, and reports.

#### Architecture and data flow

```mermaid
flowchart TD
    U["Authenticated user"] --> A["Django / DRF: project ownership and access control"]
    A --> D["Document ingestion and processing runs"]
    D --> P["Modular Python batch-processing pipeline"]
    P --> E["Rule-based extraction"]
    E --> J["Raw JSON and source evidence"]
    E --> V["Normalization, entity resolution and validation"]
    V --> R["PostgreSQL: normalized results"]
    D --> R
    R --> Q["Project-scoped APIs and analytical queries"]
    Q --> UI["Search, relationship graphs, financial summaries, reports"]
    J --> UI
```

#### Key engineering decisions

| Decision | Why it matters |
| --- | --- |
| **Project-level data isolation** | Authorization and project-scoped queries keep document access and analytical results within the correct project boundaries. |
| **Modular processing pipeline** | Separates document parsing and extraction logic from HTTP endpoints and application-level orchestration. |
| **Raw evidence + normalized records** | Makes extracted information queryable while retaining the original values and evidence needed to investigate results. |
| **Validation, entity resolution and deduplication** | Reduces inconsistent or repeated records when multiple documents refer to the same entities. |
| **Transactions and repeatable processing** | Transaction boundaries, rollback mechanisms, and recovery handling help protect data integrity during failed or repeated processing runs. |

**Testing:** Automated tests cover access control, project isolation, document processing, result APIs, and integration and recovery scenarios.

**Repository:** Private. A project walkthrough is available on request.

---

### Task Management API

A deployed REST API that manages the lifecycle of a task, from administrative creation and assignment to worker submission, review, rejection feedback, and final completion.

**Tech stack:** Python, Django, Django REST Framework, PostgreSQL, Docker, pytest, Swagger/OpenAPI

```mermaid
flowchart LR
    C["Create"] --> A["Assign"] --> S["Submit"] --> R["Review"]
    R -->|"Accepted"| F["Complete"]
    R -->|"Rejected"| B["Feedback"] --> S
```

- Implemented JWT authentication and custom role-based permissions for **Admin, Worker, and Reader** roles.
- Enforced workflow state transitions so access rights and the current task status determine which operations are allowed.
- Added filtering, search, ordering, pagination, and image-based submissions.
- Wrote **36 passing automated tests** covering authentication, permissions, serializers, and workflow behavior.
- Containerized the application using Docker and deployed it on Render with Neon PostgreSQL and Swagger/OpenAPI documentation.

[Source code](https://github.com/AMIRMAHDIJABARPOUR/Taskmanager) · [Live Swagger UI](https://taskmanager-bdnp.onrender.com/api/docs/swagger/)

---

### SEO Analyzer

A FastAPI application that validates URLs, retrieves and parses HTML, applies predefined SEO rules, and returns structured findings and recommendations.

**Tech stack:** Python, FastAPI, Pydantic, HTML parsing

- Separates input validation, web data extraction, rule-based analysis, and report generation.
- Demonstrates how an automated analysis workflow can be exposed through an API with structured outputs.

---

### Django Weblog

A server-rendered publishing application with user authentication, posts, categories, tags, moderated comments, search, and pagination.

**Tech stack:** Python, Django, Django Templates, Django ORM, SQLite, PostgreSQL

- Uses relational models and server-rendered templates to manage and present content.
- Includes RSS, sitemap generation, static and media handling, and separate development and production settings.

[Source code](https://github.com/AMIRMAHDIJABARPOUR/Django_Weblog)

## Technical Skills

| Area | Technologies and concepts |
| --- | --- |
| **Backend engineering** | Python, Django, Django REST Framework, FastAPI, Pydantic, REST API design, HTTP/JSON, request validation, error handling |
| **Data engineering** | Batch processing, ETL concepts, multi-format document parsing, rule-based extraction, data normalization, validation, entity resolution, deduplication, source traceability |
| **Databases** | SQL, PostgreSQL, SQLite, SQL Server, Django ORM, relational data modeling, transactions, data integrity, analytical queries |
| **Software design and security** | OOP, modular architecture, workflow design, JWT, RBAC, custom permissions, project-level data isolation |
| **Testing and delivery** | Git, GitHub, Docker, pytest, automated API testing, Postman, Swagger/OpenAPI, debugging, technical documentation, Linux fundamentals |

## How I Approach Engineering

- **Correctness before complexity:** define workflow rules, validate inputs, and enforce meaningful data constraints before adding features.
- **Traceable results:** retain source evidence so an extracted value or analytical result can be investigated rather than accepted without context.
- **Failure-aware design:** test rejected operations, invalid inputs, retries, and interrupted workflows, not only successful requests.
- **Maintainability:** separate responsibilities, document technical decisions, and incorporate feedback during collaborative development.
- **AI-assisted development:** use AI tools to explore solutions, review code, and support development while verifying their outputs through reasoning and tests.

## Current Focus & Learning Roadmap

My goal is to deepen my backend expertise while progressing toward reliable data engineering systems. The following are learning goals, not claims of professional experience with these tools:

| Focus | Planned work |
| --- | --- |
| **PostgreSQL and performance** | Measure query behavior, compare indexing strategies, and expand transaction and recovery testing. |
| **Apache Spark** | Build a reproducible batch pipeline, compare it with a local Python implementation, and benchmark performance across input sizes. |
| **Apache Airflow** | Learn scheduling, retries, backfills, and repeatable pipeline execution. |
| **Apache Kafka** | Explore event processing, consumer groups, offsets, duplicate deliveries, and replay. |
| **Cloud data services and applied AI** | Learn deployment, monitoring, and evidence-backed document retrieval through focused practical projects. |

---

[View all my GitHub repositories](https://github.com/AMIRMAHDIJABARPOUR?tab=repositories)
