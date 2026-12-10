# Amir Mahdi Jabbarpour

**Python Software Engineer · Backend Development & Data Engineering**

I build Python backends that manage multi-step workflows and turn data into results people can use. My projects include a deployed task management API and a Persian document analysis platform that makes information from unstructured files searchable, queryable, and traceable to its source.

## About Me

I’m a Python developer interested in the decisions that connect backend engineering with data engineering. I enjoy working out how an API should represent a workflow, how its data should be modeled, and how someone can verify the result when something goes wrong.

I started with database-backed web applications and REST APIs. Building a task management system taught me to think about permissions in the context of a workflow. A user’s role matters, and so does the current state of the task. Developing the Persian document platform brought a different set of questions. How do you normalize inconsistent information across documents? How do you keep enough evidence to check an extracted value? What should the system show when only part of a batch succeeds?

I’ve spent approximately eight months working collaboratively on projects. That experience helped me explain technical decisions, coordinate implementation with others, and incorporate feedback into the code. I care about making a project understandable to the next person who has to test, debug, or extend it.

I’m open to **internships and junior engineering roles** in Python backend development and data engineering. I’m particularly interested in teams that build database-backed services, document or data processing workflows, and APIs that make the resulting data useful.

## Contents

- [Projects](#projects)
- [Technical Skills](#technical-skills)
- [Current Focus](#current-focus)
- [Engineering Roadmap](#engineering-roadmap)

## Projects

| Project | Engineering focus | Access |
| --- | --- | --- |
| [Persian Document Processing & Analysis Platform](#persian-document-processing--analysis-platform) | Multi-user backend, document ingestion, relational modeling, and analytical APIs | Private repository |
| [Task Management API](#task-management-api) | Role-based access, workflow validation, automated tests, and deployment | [Repository](https://github.com/AMIRMAHDIJABARPOUR/Taskmanager) · [Swagger UI](https://taskmanager-bdnp.onrender.com/api/docs/swagger/) |
| [SEO Analyzer](#seo-analyzer) | FastAPI, HTML parsing, rule-based evaluation, and reporting | Project overview below |
| [Django Weblog](#django-weblog) | Server-rendered publishing, content management, and search | [Repository](https://github.com/AMIRMAHDIJABARPOUR/Django_Weblog) |

### Persian Document Processing & Analysis Platform

A multi-user Django platform for analyzing Persian documents. Users create projects, upload documents, start processing through the API, and inspect the resulting entities, relationships, and financial records.

The project grew from a Python document-processing pipeline into a web backend with user accounts, project ownership, processing history, structured data storage, and dedicated APIs for analysis.

**Stack** · Python, Django, Django REST Framework, PostgreSQL, Django ORM, JWT, JSON

#### Inputs and Results

| Input or output | What the platform handles |
| --- | --- |
| **Documents** | Persian PDF, DOCX, TXT, and Excel files |
| **Upload options** | Individual files, batches, folders, and ZIP/RAR archives |
| **Extracted information** | People, organizations, dates, financial amounts, and relationships |
| **Structured results** | Validated and normalized records in PostgreSQL |
| **Source evidence** | Raw extraction values and supporting evidence preserved in JSON |
| **Run records** | Processing history, document-level status, and reports |

#### Backend Architecture

```mermaid
flowchart TD
    USER["Authenticated user"] --> API["Django REST Framework API"]

    API --> ACC["Accounts and JWT authentication"]
    API --> PROJ["User-owned projects"]
    PROJ --> DOCS["Documents and project uploads"]
    PROJ --> RUN["Processing execution and run tracking"]

    DOCS --> READ["Read and parse documents"]
    RUN --> READ
    RUN --> STATUS["Run history and document status"]

    READ --> EXTRACT["Rule-based entity and relationship extraction"]
    EXTRACT --> RAW["Raw JSON and source evidence"]
    EXTRACT --> CLEAN["Normalize values and resolve identities"]
    CLEAN --> VALIDATE["Validate results and check for duplicates"]
    VALIDATE --> DB["PostgreSQL"]
    STATUS --> DB
    PROJ --> DB

    RUN --> REPORTS["Processing reports"]
    DB --> RESULTS["Project-scoped result APIs"]
    RAW --> REVIEW["Evidence and report access"]
    REPORTS --> REVIEW

    RESULTS --> SEARCH["Search, filters, and pagination"]
    RESULTS --> REL["Relationship queries"]
    RESULTS --> FIN["Financial summaries and project statistics"]
```

#### Responsibilities Across the Django Apps

- **Accounts** handles user registration and JWT authentication.
- **Projects** manages user-owned projects and the API operations associated with them.
- **Processing** coordinates document ingestion and execution, records per-document outcomes, and maintains run history.
- **Results** provides access to stored entities, relationships, evidence, and analytical queries.
- **The Python processing package** contains the document-reading, extraction, normalization, and validation logic used by the backend.

This structure keeps project ownership and API behavior in Django while giving document-processing logic its own place to evolve. The API can manage who can start a run and what results they can access without putting parsing or extraction rules inside endpoint code.

#### Data Modeling and Traceability

The backend uses one PostgreSQL database for application records and normalized results. Projects, documents, and processing runs provide the context for the entities and relationships users query.

Raw extractions are preserved separately in JSON. The structured result can therefore be normalized for comparison and search while the originally extracted value remains available for review. For example, an organization name can be standardized across documents while the evidence still shows the source wording.

I also worked on duplicate detection and identity resolution. These address two different problems: repeated source documents and multiple references that may refer to the same person or organization. Both affect how reliably users can compare results across a project.

#### How People Can Explore the Results

The platform includes project-scoped endpoints for search, filters, pagination, and analytical summaries. The query logic runs in the backend, so a client can request an answer without constructing SQL.

Examples include:

- Find organizations associated with a person.
- List people associated with an organization.
- Find people shared by two organizations.
- Identify organizations connected through a shared person.
- Filter extracted financial records and request summary statistics.
- Review project statistics, processing history, and individual document outcomes.

**Repository** · Private. A project walkthrough is available on request.

---

### Task Management API

A deployed REST API for managing task creation, assignment, worker submissions, and administrative review. The project translates a multi-stage workflow into API operations with explicit role permissions and state-transition rules.

**Stack** · Python, Django, Django REST Framework, PostgreSQL, Docker, pytest, Swagger/OpenAPI

#### Workflow and Permissions

1. An administrator creates a task.
2. The task is assigned to a worker.
3. The worker submits their work, including an image when needed.
4. An administrator reviews the submission.
5. The administrator can reject it and record feedback.
6. An accepted task can be marked complete.

I implemented JWT authentication and custom authorization rules for **Admin, Worker, and Reader** roles. The API checks whether the role permits the action and whether the task is in a state that allows it.

Task lists support filtering, search, ordering, and pagination. I used these capabilities to make it easier for clients to retrieve the subset of tasks relevant to their workflow.

#### Testing and Deployment

- Wrote **36 passing automated tests** covering authentication, permissions, serializers, and workflow behavior.
- Covered both permitted actions and cases where the API should reject an action.
- Containerized the application with Docker.
- Deployed the API on **Render** with **Neon PostgreSQL**.
- Published Swagger/OpenAPI documentation so reviewers can inspect the endpoints and request formats.

[GitHub repository](https://github.com/AMIRMAHDIJABARPOUR/Taskmanager) · [Live API documentation](https://taskmanager-bdnp.onrender.com/api/docs/swagger/)

---

### SEO Analyzer

A FastAPI application that analyzes web pages and produces structured reports about SEO findings and potential improvements.

**Stack** · Python, FastAPI, Pydantic, HTML parsing

#### Analysis Workflow

1. Validate the submitted URL.
2. Retrieve the page content.
3. Parse the HTML and extract the information needed for analysis.
4. Apply predefined SEO rules to the extracted values.
5. Generate a report with findings and recommendations.

This project gave me practice designing an API around a repeatable analysis task. It also helped me separate the concerns involved in a single request: validating the input, fetching an external resource, interpreting its contents, and returning results in a structured format.

---

### Django Weblog

A server-rendered Django application for publishing and discovering content. It covers the workflow from organizing posts and moderating comments to making published material searchable.

**Stack** · Python, Django, Django Templates, Django ORM, SQLite, PostgreSQL

#### Publishing Features

- User authentication and content management.
- Blog posts organized by categories and tags.
- Moderated comments.
- Search and pagination for published content.
- RSS feed and sitemap.

#### Application Structure

- Uses Django Templates to render pages on the server.
- Uses the Django ORM to model content and its relationships.
- Handles static assets and uploaded media.
- Separates development and production settings.

The weblog gave me hands-on experience building a complete Django application across models, views, templates, and configuration. It remains a useful example of how I work with Django beyond API development.

[GitHub repository](https://github.com/AMIRMAHDIJABARPOUR/Django_Weblog)

## Technical Skills

| Area | Skills |
| --- | --- |
| **Python and backend development** | Python, Django, Django REST Framework, FastAPI, Pydantic, REST API design, request validation, and error handling |
| **Data processing** | Batch pipelines, multi-format document parsing, rule-based extraction, validation, normalization, deduplication, and source traceability |
| **Databases and analytics** | SQL, PostgreSQL, SQLite, Django ORM, relational data modeling, and analytical queries |
| **Software design and access control** | Object-oriented programming, modular design, workflow modeling, JWT authentication, role-based access control, and custom permissions |
| **Testing and delivery** | Git, GitHub, Docker, pytest, automated API testing, Postman, Swagger/OpenAPI, technical documentation, and Linux fundamentals |

## Current Focus

I’m developing the Persian document platform’s web interface around three user workflows:

- **Submit documents** and start processing within a project.
- **Follow processing history** and understand which documents succeeded, failed, or need review.
- **Explore analytical results** through search, filters, relationship queries, and financial summaries.

The backend work behind these screens is just as important to me. I’m interested in making API responses predictable, keeping project boundaries explicit, and making it easy to investigate a result using the evidence that produced it.

## Engineering Roadmap

I want to grow into a data engineer with a strong backend foundation. My aim is to build data systems that people can run repeatedly, investigate when they fail, and use through a clear API or analytical interface.

### Near Term · Strengthen PostgreSQL and Backend Engineering

I plan to use the document platform to study the behavior of a system I already know in detail.

- Examine execution plans for search, joins, and relationship queries.
- Compare indexing approaches against actual filters and query patterns.
- Expand integration tests for project boundaries, failed uploads, and partial batches.
- Document one end-to-end example that follows a document from upload through extraction, persistence, and analysis.

**What I want to produce** · A walkthrough with the schema, API examples, test scenarios, and measured query behavior.

### Next · Build a Reproducible Batch Pipeline with Spark

I want to understand where distributed processing helps and what it costs to operate. My plan is to start with a local Python pipeline and build a comparable Spark implementation using the same inputs and transformations.

- Establish a baseline with input validation and repeatable output.
- Explore partitioning, joins, and Parquet as the dataset grows.
- Measure runtime and resource use across multiple input sizes.
- Document where the simpler local implementation remains a practical choice.

**What I want to produce** · A benchmark that another engineer can reproduce and use to explain the trade-offs.

### Next · Practice Scheduling and Recovery with Airflow

After building pipelines that users trigger directly, I want to work with jobs that run on a schedule and have to recover predictably after a failure.

- Build a DAG for ingestion, validation, transformation, and publishing.
- Make individual tasks safe to retry.
- Backfill a missed period and verify that the results are consistent.
- Trace a published dataset to the run and input that produced it.

**What I want to produce** · A scheduled pipeline with a documented failure, retry, and backfill example.

### Longer Term · Explore Event Processing with Kafka

I plan to build a small Kafka project to learn how producers and consumers behave when events arrive continuously or have to be replayed.

- Work with partitions, consumer groups, and offsets.
- Make a consumer handle duplicate deliveries consistently.
- Stop and restart the consumer and inspect what happens to pending events.
- Compare event processing with scheduled batch jobs for the same use case.

**What I want to produce** · A small event pipeline with a restart and replay walkthrough.

### Longer Term · Operate a Cloud Data Service

I want hands-on experience with the work that happens after a service is deployed: managing configuration, monitoring data flows, controlling access, and recovering from failures.

I’m also interested in applying AI to a narrow, useful problem such as semantic search over document content. I’d evaluate retrieval against example queries and keep results linked to source documents so people can inspect the evidence.

**What I want to produce** · A deployed data service with a documented data flow, monitoring, and an evidence-backed search feature.

## Find Me on GitHub

[Browse my repositories](https://github.com/AMIRMAHDIJABARPOUR?tab=repositories)
