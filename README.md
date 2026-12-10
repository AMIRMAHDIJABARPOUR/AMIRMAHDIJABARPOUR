# Hi, I'm Amir Mahdi Jabbarpour 👋

**Python Software Engineer | Backend Development & Data Engineering**

I build Python backends, REST APIs, and data processing pipelines. My work includes a deployed task management API and a Persian document analysis platform that turns unstructured files into data people can search, analyze, and trace back to the original documents.

My interests sit at the intersection of backend and data engineering. I enjoy designing the API that starts a workflow, the relational model that stores its results, and the checks that make those results dependable.

I’m open to **internships and junior engineering roles** in Python backend development and data engineering.

## On This Page

- [Featured projects](#featured-projects)
- [Technical skills](#technical-skills)
- [Current work](#current-work)
- [Engineering roadmap](#engineering-roadmap)

## Featured Projects

| Project | What it demonstrates | Access |
| --- | --- | --- |
| **Persian Document Processing & Analysis Platform** | Multi-user backend, batch processing, relational modeling, and analytical APIs | Private repository. Walkthrough available |
| **Task Management API** | API design, role-based permissions, workflow validation, testing, and deployment | [Repository](https://github.com/AMIRMAHDIJABARPOUR/Taskmanager) · [Swagger UI](https://taskmanager-bdnp.onrender.com/api/docs/swagger/) |
| **SEO Analyzer** | FastAPI, web content extraction, rule-based evaluation, and reporting | Project overview below |
| **Django Weblog** | Django views and templates, content management, search, and publishing | [Repository](https://github.com/AMIRMAHDIJABARPOUR/Django_Weblog) |

### Persian Document Processing & Analysis Platform

A multi-user Django platform for extracting structured information from Persian documents and exploring it through project-scoped REST APIs.

The platform accepts documents in several formats, preserves the evidence behind each extraction, and makes normalized results available for search and analysis. Users can organize documents into projects, run the pipeline, and inspect both processing history and analytical results.

**Stack** · Python, Django, Django REST Framework, PostgreSQL, Django ORM, JWT, JSON

#### Document Processing Workflow

1. **Organize the input.** Authenticated users manage their own projects and submit individual files, batches, folders, or ZIP/RAR archives. Supported document formats include PDF, DOCX, TXT, and Excel.
2. **Process the batch.** The Python pipeline reads the documents and uses rule-based extraction to identify people, organizations, dates, financial amounts, and relationships.
3. **Prepare the results.** Normalization, identity resolution, duplicate detection, and validation help turn extracted values into consistent records that can be compared across documents.
4. **Preserve the evidence.** Raw extractions and supporting source evidence are kept in JSON so users can inspect where a result came from.
5. **Store and serve structured data.** PostgreSQL stores the validated results alongside projects, documents, and processing runs. Django REST Framework exposes the results through project-scoped APIs.
6. **Review the run.** Users can inspect overall and per-document status, review errors and partial completion, and retrieve processing reports.

```mermaid
flowchart TD
    A["Persian documents"] --> B["Parse, extract, and normalize"]
    B --> C["Raw JSON and source evidence"]
    B --> D["Validated results in PostgreSQL"]
    D --> E["Search and analytics via REST API"]
```

#### Backend Structure

| Component | Responsibility |
| --- | --- |
| **Accounts** | User registration and JWT authentication |
| **Projects** | User-owned projects and project-level operations |
| **Processing** | Batch execution, document status, run history, error reporting, and recovery |
| **Results** | Normalized records, filtering, relationship queries, financial summaries, and project statistics |
| **Processing engine** | Document reading, extraction, normalization, and validation in a separate Python package |

The processing engine is organized separately from the Django request layer. This keeps file parsing and extraction logic out of API views and gives the backend a clear place to manage project ownership, run state, and result access.

#### Storage and Traceability

- **JSON preserves the extraction context.** Raw values and source evidence remain available for investigating individual results.
- **PostgreSQL supports structured analysis.** The same database holds both application records and normalized results, so the backend can query entities and relationships within the right project.
- **Run history records processing outcomes.** Overall status, per-document results, and reports make it possible to see which files were processed and which need attention.

For example, an organization name can be normalized for searching while the original extracted value remains available in the source evidence. That makes the result useful for analysis and still gives a reviewer something to check against the document.

#### Questions the Backend Can Answer

- Which organizations are associated with a given person?
- Which people are associated with a given organization?
- Which people are shared by two organizations?
- Which organizations are connected through a shared person?
- What financial amounts were extracted for a selected entity or currency?
- How many documents and extracted records are available for a project, and what happened during its processing runs?

These are built-in API queries over the stored results. Users can explore the data through filters and dedicated endpoints without writing SQL themselves.

**Repository** · Private. A project walkthrough is available on request.  
**Current focus** · Connecting the backend to a web interface for uploads, processing history, and analytical results.

---

### Task Management API

A deployed REST API for assigning tasks, submitting work, and managing administrative reviews.

The project models a workflow with several participants. It defines what each role can see and which actions are allowed as a task moves from creation to completion.

**Stack** · Python, Django, Django REST Framework, PostgreSQL, Docker, pytest, Swagger/OpenAPI

#### Workflow and Access Control

- Implemented JWT authentication and custom authorization rules for **Admin, Worker, and Reader** roles.
- Built a six-stage workflow covering task creation, assignment, worker submission, administrative review, rejection feedback, and completion.
- Enforced valid state transitions through permissions and validation.
- Added support for image attachments in worker submissions.
- Implemented filtering, searching, ordering, and pagination for task lists.

#### Testing and Deployment

- Wrote **36 passing automated tests** covering authentication, permissions, serializers, and workflow behavior.
- Tested whether restricted actions are rejected as well as whether authorized actions succeed.
- Containerized the application with Docker and deployed it on **Render** with **Neon PostgreSQL**.
- Published Swagger/OpenAPI documentation so reviewers can inspect the endpoints and request formats.

A useful part of this project was modeling authorization as a combination of **user role and task state**. An authenticated user can perform an action only when the rules for that role and that stage allow it.

[GitHub repository](https://github.com/AMIRMAHDIJABARPOUR/Taskmanager) · [Live API documentation](https://taskmanager-bdnp.onrender.com/api/docs/swagger/)

---

### SEO Analyzer

A FastAPI application that retrieves a web page, extracts information from its HTML, and evaluates it against predefined SEO rules. It returns a structured report with identified issues and suggestions for improvement.

**Stack** · Python, FastAPI, Pydantic, HTML parsing

#### How It Works

1. Accepts and validates a page URL.
2. Retrieves the page content for analysis.
3. Parses the HTML and extracts the information used by the checks.
4. Evaluates the extracted data against predefined SEO rules.
5. Generates a structured report with findings and recommendations.

#### Engineering Focus

- Used typed input validation at the API boundary.
- Separated web content retrieval, HTML parsing, and rule-based evaluation.
- Turned a repeatable website review into a workflow that produces consistent report output.
- Used FastAPI to make the analysis available as a web application.

---

### Django Weblog

A Django publishing application with user authentication, content management, and search. It covers the publishing workflow from organizing posts and moderating comments to making published content discoverable.

**Stack** · Python, Django, Django Templates, Django ORM, SQLite, PostgreSQL

#### Publishing and Discovery

- Create and organize blog posts using categories and tags.
- Moderate comments and manage published content.
- Browse and find posts through search and pagination.
- Publish an RSS feed and a sitemap.

#### Application Structure

- Uses Django Templates for server-rendered pages.
- Uses the Django ORM to connect content and its related records.
- Handles static assets and uploaded media.
- Separates development and production settings.

[GitHub repository](https://github.com/AMIRMAHDIJABARPOUR/Django_Weblog)

## Technical Skills

| Area | Skills |
| --- | --- |
| **Backend development** | Python, Django, Django REST Framework, FastAPI, Pydantic, REST API design, request validation, and error handling |
| **Data processing** | Batch pipelines, multi-format document parsing, rule-based extraction, validation, normalization, duplicate detection, and source traceability |
| **Databases** | SQL, PostgreSQL, SQLite, Django ORM, relational schema design, and analytical queries |
| **Software design and security** | Object-oriented programming, modular design, workflow modeling, JWT authentication, role-based access control, and custom permissions |
| **Testing and delivery** | Git, GitHub, Docker, pytest, automated API testing, Postman, Swagger/OpenAPI, technical documentation, and Linux fundamentals |

## Current Work

My current focus is making the Persian document platform easier to use from a web interface. I’m working on how users submit files, follow a processing run, find the reason a document failed, and explore results through the analysis endpoints.

On the backend, I’m focusing on three practical concerns:

- **Clear API contracts** so the interface can present progress, errors, and empty results accurately.
- **Verifiable analytical results** so a user can go from a search result or relationship to the evidence in a source document.
- **Maintainable workflows** so changes to parsing, validation, or storage can be evaluated independently.

## Engineering Roadmap

My goal is to grow into a data engineer with a strong backend foundation. I want to build systems that take data from ingestion through validation and storage to an API or report that someone can use. The projects below describe what I want to build next.

### 1. Deepen My Backend and PostgreSQL Skills

The document platform gives me a concrete system in which to study query performance, data integrity, and failure handling.

- Use PostgreSQL execution plans to understand the cost of search, joins, and analytical queries.
- Evaluate indexes against actual access patterns and record what changes in the query plan.
- Expand integration tests around uploads, project isolation, and failed or partial processing runs.
- Document one end-to-end example that follows a document from upload through extraction and an API query.

**Target deliverable** · A reproducible project walkthrough covering the API, schema, query plans, and test scenarios.

### 2. Compare Local and Distributed Batch Processing

I plan to use Apache Spark to explore how a familiar batch workflow changes when processing is distributed.

- Start with a local Python baseline that covers input validation, transformation, and output.
- Implement a comparable Spark workflow using partitioned data and Parquet.
- Measure runtime and resource use at different data volumes.
- Record where distributed execution helps and what it adds in setup and operational complexity.

**Target deliverable** · A benchmark with the input data, processing steps, and results documented so someone else can reproduce it.

### 3. Build a Scheduled Pipeline with Airflow

My current platform handles user-initiated runs. I want to learn how to operate recurring data workflows where retries, schedules, and recovery matter.

- Define an Airflow DAG for ingestion, validation, transformation, and publishing.
- Make individual steps safe to rerun after a failure.
- Practice backfilling a missed period and tracing the output to the run that produced it.
- Track runtime, data quality, and failed steps through logs and basic metrics.

**Target deliverable** · A scheduled pipeline with a documented retry and backfill example.

### 4. Learn Event-Driven Processing with Kafka

I want to understand which workflows benefit from handling events as they arrive, and how to keep their outputs consistent when messages are replayed or delivered more than once.

- Build a small producer and consumer around document-processing events.
- Explore partitioning, consumer groups, offsets, and replay.
- Add duplicate-event handling and observe what happens when the consumer stops and restarts.
- Compare the resulting workflow with a scheduled batch approach.

**Target deliverable** · A small event-processing demo with a restart and replay walkthrough.

### 5. Extend Into Cloud Deployment and Applied AI

I plan to deploy a small data service with managed storage, access controls, and monitoring. Once the data flow is in place, I’d like to explore features such as semantic search over document content while keeping results linked to their source evidence.

**Target deliverable** · A deployed service with documented data flow, access controls, and a way to inspect the evidence behind a search result.

## Connect

I’m interested in teams where I can contribute to Python services, data pipelines, or database-backed applications and learn from engineers who build and operate those systems.

[GitHub profile](https://github.com/AMIRMAHDIJABARPOUR)
