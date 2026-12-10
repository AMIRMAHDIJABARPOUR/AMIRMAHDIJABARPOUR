# Amir Mahdi Jabbarpour

**Python Software Engineer · Backend Development & Data Engineering**

I build Python backends that manage workflows and make data useful. My work includes a deployed task management API and a Persian document analysis platform that turns unstructured files into searchable records with evidence from the original documents.

## About Me

I’m a Python developer interested in the decisions that connect backend and data engineering. I like working out how a workflow should behave, what belongs in the database, and how someone can investigate a result when it looks wrong.

I started with database-backed web applications and REST APIs. Building a task management system made me think carefully about how permissions change as work moves through a process. Developing the Persian document platform brought me closer to data engineering. I had to decide what to preserve from each document, which values to normalize, and how to expose the results so people could compare them across files.

Those projects taught me to pay attention to cases that are easy to overlook in a demo. A worker may attempt an action at the wrong stage. A batch may finish with some documents still unprocessed. Two records may use different spellings for the same organization. I enjoy turning those cases into explicit rules, useful error information, and tests.

I’ve spent approximately eight months working collaboratively on projects. That experience helped me coordinate implementation, explain technical decisions, and incorporate feedback into the code.

I’m open to **internships and junior engineering roles** in Python backend development and data engineering. I’m particularly interested in teams that build and operate APIs, relational databases, and data processing workflows.

## Contents

- [Projects](#projects)
- [Technical Skills](#technical-skills)
- [Current Focus](#current-focus)
- [Engineering Roadmap](#engineering-roadmap)

## Projects

| Project | Engineering focus | Access |
| --- | --- | --- |
| [Persian Document Processing & Analysis Platform](#persian-document-processing--analysis-platform) | Multi-user backend, batch processing, data modeling, and analytical APIs | Private repository |
| [Task Management API](#task-management-api) | Workflow modeling, permissions, automated testing, and deployment | [Repository](https://github.com/AMIRMAHDIJABARPOUR/Taskmanager) · [Swagger UI](https://taskmanager-bdnp.onrender.com/api/docs/swagger/) |
| [SEO Analyzer](#seo-analyzer) | FastAPI, web content extraction, rule-based evaluation, and reporting | Project details below |
| [Django Weblog](#django-weblog) | Server-rendered publishing, content management, and search | [Repository](https://github.com/AMIRMAHDIJABARPOUR/Django_Weblog) |

### [Persian Document Processing & Analysis Platform](#document-processing-workflow)

A multi-user Django platform for analyzing Persian documents. Users organize files into projects, submit them for batch processing, review processing outcomes, and explore the resulting entities, relationships, and financial records through project-scoped REST APIs.

I developed the processing pipeline and integrated it with a Django backend for accounts, project ownership, document uploads, processing history, structured storage, and analysis.

**Stack** · Python, Django, Django REST Framework, PostgreSQL, Django ORM, JWT, JSON

#### Document Processing Workflow

1. **Upload documents to a project.** The backend accepts individual files, multiple files, folders, and ZIP/RAR archives. Supported document formats include PDF, DOCX, TXT, and Excel.
2. **Read and extract information.** The Python pipeline uses rule-based extraction to identify people, organizations, dates, financial amounts, and relationships.
3. **Preserve source evidence.** Raw extraction values and supporting evidence are kept in JSON so a result can be checked against its source.
4. **Prepare structured records.** The pipeline normalizes values, checks for duplicates, resolves entity identities, and validates the data.
5. **Store and serve results.** PostgreSQL stores the validated results alongside projects, documents, and processing runs. The API exposes results for search and analysis.
6. **Review processing outcomes.** Run history, per-document statuses, and reports show what was processed and which files need attention.

#### Architecture at a Glance

```mermaid
flowchart TD
    A["Project documents"] --> B["Django REST Framework API"]
    B --> C["Python pipeline: parse and extract"]
    C --> D["Raw JSON and source evidence"]
    C --> E["Normalize and validate"]
    E --> F["Structured data in PostgreSQL"]
    F --> G["Search and analytics APIs"]
```

#### Backend Responsibilities

| Component | Responsibility |
| --- | --- |
| **Accounts** | User registration and JWT authentication |
| **Projects** | User-owned projects and project-level operations |
| **Processing** | Upload handling, batch execution, document status, and run history |
| **Results** | Access to extracted records, analytical queries, and project statistics |
| **Python processing package** | Document reading, extraction, normalization, and validation |

Django handles the lifecycle of a project and its processing runs. The pipeline handles document content. Keeping those responsibilities separate makes it easier to change a parsing or extraction rule without changing how clients use the API.

#### Data Modeling and Traceability

- **PostgreSQL connects application records and results.** Projects, documents, and processing runs provide the context for querying normalized entities, relationships, and financial records.
- **Raw JSON preserves the extraction context.** A reviewer can inspect original values and the supporting evidence behind a structured result.
- **Run history records the outcome of each batch.** Overall status, per-document results, and reports help explain what succeeded and what needs investigation.

For example, normalizing an organization name helps users find related records across documents. Preserving the original extracted value gives them a way to verify how the organization appeared in the source.

#### Analytical Capabilities

The backend implements project-scoped queries that clients can use through API endpoints. Examples include:

- Find organizations associated with a person.
- List people associated with an organization.
- Identify people shared by two organizations.
- Find organizations connected through a shared person.
- Filter extracted financial records and request summary statistics.
- Browse results with search, filtering, and pagination.
- Review project statistics and processing history.

**Repository** · Private. A project walkthrough is available on request.

### [Task Management API](https://github.com/AMIRMAHDIJABARPOUR/Taskmanager)

A deployed REST API for assigning tasks, submitting work, and managing administrative reviews. It models what each participant can do as a task moves from creation to completion.

**Stack** · Python, Django, Django REST Framework, PostgreSQL, Docker, pytest, Swagger/OpenAPI

#### Workflow and Access Control

1. An administrator creates a task.
2. The task is assigned to a worker.
3. The worker submits the work and can attach an image.
4. An administrator reviews the submission.
5. A rejected submission receives feedback.
6. An accepted task can be marked complete.

I implemented JWT authentication and custom permissions for **Admin, Worker, and Reader** roles. An action is allowed when both the user’s role and the task’s current state permit it.

The API also supports filtering, search, ordering, and pagination so clients can retrieve the tasks relevant to their workflow.

#### Testing and Deployment

- Wrote **36 passing automated tests** covering authentication, permissions, serializers, and workflow behavior.
- Covered permitted actions and cases where the API should reject an action.
- Containerized the application with Docker.
- Deployed the API on **Render** with **Neon PostgreSQL**.
- Published Swagger/OpenAPI documentation so reviewers can inspect the endpoints and request formats.

[View repository](https://github.com/AMIRMAHDIJABARPOUR/Taskmanager) · [Explore the API in Swagger UI](https://taskmanager-bdnp.onrender.com/api/docs/swagger/)

### [SEO Analyzer](#analysis-workflow)

A FastAPI application that retrieves a web page, extracts information from its HTML, and evaluates it against predefined SEO rules. It returns a structured report with findings and recommendations.

**Stack** · Python, FastAPI, Pydantic, HTML parsing

#### Analysis Workflow

1. Accept and validate a page URL.
2. Retrieve the page content.
3. Parse the HTML and extract the information required by the checks.
4. Evaluate the extracted data against predefined SEO rules.
5. Assemble the findings into a report that identifies issues and suggests improvements.

This project gave me practice designing a repeatable workflow around an external input. It combines request validation, content retrieval, parsing, and evaluation while giving the API client a consistent report format.

### [Django Weblog](https://github.com/AMIRMAHDIJABARPOUR/Django_Weblog)

A server-rendered Django application for publishing and discovering content. It covers the workflow from organizing posts and moderating comments to making published material searchable.

**Stack** · Python, Django, Django Templates, Django ORM, SQLite, PostgreSQL

#### Publishing Features

- User authentication and content management.
- Blog posts organized by categories and tags.
- Comment moderation.
- Search and pagination for published content.
- RSS feed and sitemap.

#### Application Structure

- Uses Django Templates to render pages on the server.
- Uses the Django ORM to model content and its relationships.
- Handles static assets and uploaded media.
- Separates development and production settings.

The weblog gave me hands-on experience building a Django application across models, views, templates, and configuration, from content management through the pages readers use.

[View repository](https://github.com/AMIRMAHDIJABARPOUR/Django_Weblog)

## Technical Skills

| Area | Skills |
| --- | --- |
| **Python and backend development** | Python, Django, Django REST Framework, FastAPI, Pydantic, REST API design, request validation, and error handling |
| **Data processing** | Batch pipelines, multi-format document parsing, rule-based extraction, validation, normalization, deduplication, and source traceability |
| **Databases and analytics** | SQL, PostgreSQL, SQLite, Django ORM, relational data modeling, and analytical queries |
| **Software design and access control** | Object-oriented programming, modular design, workflow modeling, JWT authentication, role-based access control, and custom permissions |
| **Testing and delivery** | Git, GitHub, Docker, pytest, automated API testing, Postman, Swagger/OpenAPI, technical documentation, and Linux fundamentals |

## Current Focus

I’m working on the web interface for the Persian document platform. The aim is to connect three parts of the existing backend into a practical user workflow:

- **Upload documents and start processing** within a project.
- **Follow processing history** and understand which files were processed and which need attention.
- **Explore analytical results** through filters, relationship queries, and financial summaries.

On the backend, I’m interested in making API responses easier to consume, keeping project boundaries explicit, and making it possible to connect a result to the evidence that produced it.

## Engineering Roadmap

I want to grow into a data engineer with a strong backend foundation. My aim is to take a workflow from raw inputs through validation and storage to an API or report that someone can use. The next steps build on the problems I’ve already worked on, including inconsistent inputs, repeatable processing, and traceability.

### 1. Deepen My PostgreSQL and Backend Skills

I plan to use the document platform to study performance and reliability in a system I already understand.

- Read execution plans for search, joins, and relationship queries.
- Compare indexes against the filters and joins the API actually uses.
- Expand integration tests around uploads, project isolation, and partial processing.
- Document one example from document upload through extraction, storage, and an analytical query.

**Target** · An end-to-end walkthrough with API requests, schema explanations, and measured query behavior.

### 2. Compare Local and Distributed Batch Processing with Spark

I want to understand when distributed processing is worth its operational cost. I plan to compare local Python and Spark implementations using the same inputs and transformations.

- Establish a repeatable local baseline.
- Explore partitioning, joins, and Parquet as the dataset grows.
- Measure runtime and resource use at different data volumes.
- Record where distributed execution helps and where a local process remains a good fit.

**Target** · A reproducible benchmark with documented inputs, processing steps, and results.

### 3. Learn Scheduling and Recovery with Airflow

My current platform handles user-initiated runs. I also want experience with recurring jobs that need to recover predictably after a failure.

- Build a DAG for ingestion, validation, transformation, and publishing.
- Make individual tasks safe to retry.
- Backfill a missed period and verify that the results are consistent.
- Trace a published dataset to the run and input that produced it.

**Target** · A scheduled pipeline with a documented failure, retry, and backfill example.

### 4. Explore Event Processing with Kafka

I plan to build a small Kafka project to study what happens when events arrive continuously, arrive more than once, or need to be replayed.

- Work with producers, partitions, consumer groups, and offsets.
- Make the consumer handle duplicate deliveries consistently.
- Stop and restart the consumer and inspect what happens to pending events.
- Compare the resulting workflow with a scheduled batch approach.

**Target** · An event processing demo with a restart and replay walkthrough.

### 5. Operate a Cloud Data Service

I want hands-on experience with what happens after a service is deployed, including configuration, access control, monitoring, and recovery.

I’m also interested in applied AI features such as semantic search over document content. For that kind of feature, I’d evaluate retrieval against example queries and keep results linked to source documents so people can inspect the evidence.

**Target** · A deployed data service with documented data flow, monitoring, and an evidence-backed search feature.

## Find Me on GitHub

[Browse my repositories](https://github.com/AMIRMAHDIJABARPOUR?tab=repositories)
