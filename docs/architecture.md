# IAM Reference — Architecture

## 1. Purpose

This document describes the current and planned architecture of the IAM Reference project.

The system is being developed as a modular IAM platform that separates identity management, authorization logic, policy evaluation, auditing, and administrative functionality.

The architecture will evolve as individual components are implemented.

## 2. Architectural Goals

The architecture is designed around the following goals:

* Clear separation of authentication and authorization concerns.
* Independent RBAC and ABAC evaluation components.
* Fine-grained policy evaluation.
* Explicit and auditable access decisions.
* Testable authorization logic.
* Separation of the main IAM application from the standalone policy service.
* Clear boundaries between backend, policy service, and administrative UI.
* Support for incremental development without tightly coupling unrelated components.

## 3. High-Level Architecture

The planned system is organized into the following major components:

```text
                         ┌──────────────────────┐
                         │      Admin UI        │
                         │    React / Vite      │
                         └──────────┬───────────┘
                                    │
                                    │ REST API
                                    ▼
                  ┌──────────────────────────────────┐
                  │        Spring Boot Backend       │
                  │                                  │
                  │  Authentication                  │
                  │  User / Role / Permission APIs  │
                  │  Policy Management APIs          │
                  │                                  │
                  │       Authorization Layer        │
                  │       ┌───────────────┐          │
                  │       │     RBAC      │          │
                  │       └───────┬───────┘          │
                  │               │                  │
                  │               ▼                  │
                  │       ┌───────────────┐          │
                  │       │     ABAC      │          │
                  │       └───────┬───────┘          │
                  │               │                  │
                  │               ▼                  │
                  │       Combined Decision          │
                  │          Engine                  │
                  │                                  │
                  │       Audit Logging              │
                  └──────────────┬───────────────────┘
                                 │
                                 │
                         ┌───────▼────────┐
                         │   PostgreSQL    │
                         │                 │
                         │ IAM data        │
                         │ Policies        │
                         │ Audit records   │
                         └─────────────────┘

                                 │
                                 │ Policy evaluation
                                 ▼
                       ┌────────────────────┐
                       │ .NET Policy Service│
                       │                    │
                       │ Policy evaluation  │
                       └────────────────────┘
```

The diagram represents the **planned architecture**. Components will become active as their implementation is completed.

## 4. Spring Boot Backend

The Spring Boot application is the primary IAM backend.

Its responsibilities include:

* Authentication-related functionality.
* IAM domain management.
* RBAC functionality.
* ABAC functionality.
* Authorization decision orchestration.
* REST API endpoints.
* Audit logging.

The backend is initially organized as a modular application rather than immediately splitting every component into an independent service.

## 5. Domain Model

The core domain model will provide the shared foundation for authorization.

The initial model is expected to contain concepts such as:

```text
User
Role
Permission
AbacPolicy
AccessDecisionLog
```

The exact relationships, constraints, and persistence mappings will be defined during implementation of the domain model.

Both the RBAC and ABAC components will depend on the shared domain model.

## 6. RBAC Engine

The RBAC engine is responsible for evaluating permissions derived from roles.

Planned responsibilities include:

* Role hierarchy.
* Role relationships.
* Permission inheritance.
* Effective-permission calculation.
* Role hierarchy validation.
* Cycle detection.

The RBAC engine will be implemented as a distinct authorization component inside the backend.

## 7. ABAC Engine

The ABAC engine evaluates policies using attributes and conditions.

A custom condition language is planned for policy conditions.

The planned processing pipeline is:

```text
Policy Condition
       │
       ▼
Tokenizer
       │
       ▼
Parser
       │
       ▼
Expression Representation
       │
       ▼
Evaluator
       │
       ▼
ABAC Decision
```

The condition engine is intended to provide deterministic and testable policy evaluation.

## 8. Combined Authorization Decision

RBAC and ABAC are intended to participate in a combined authorization pipeline.

The planned flow is:

```text
Access Request
      │
      ▼
Authentication / Identity
      │
      ▼
RBAC Evaluation
      │
      ▼
ABAC Evaluation
      │
      ▼
Combined Decision
      │
      ├── ALLOW
      └── DENY
```

The exact decision semantics will be defined and implemented jointly as the authorization engine is developed.

## 9. Policy Service

A standalone .NET policy service is planned as a separate component.

Its purpose is to provide an independently deployable policy-evaluation capability.

The service will communicate with the IAM backend through a defined interface once the policy-service boundary is implemented.

## 10. Audit Logging

The system will maintain audit information for security-sensitive operations and authorization decisions.

The planned audit data will support questions such as:

* Who performed an action?
* What resource or operation was involved?
* What decision was made?
* Why was the decision made?
* When did the event occur?

Audit logging will be integrated with the authorization flow as the decision engine is implemented.

## 11. Persistence

PostgreSQL is used as the relational database.

Flyway is used to manage database schema migrations.

The intended development model is:

```text
Java Domain Model
       │
       ▼
Flyway Migration
       │
       ▼
PostgreSQL Schema
```

Hibernate is configured to validate the schema rather than silently creating or modifying it.

Each developer uses a separate local PostgreSQL database during development.

Database credentials are local developer configuration and are not committed to Git.

## 12. Frontend

A React/Vite administrative interface is planned.

The UI will provide administrative functionality for areas such as:

* User management.
* Role management.
* Permission management.
* ABAC policy management.
* Policy simulation.

The frontend will communicate with the Spring Boot backend through REST APIs.

## 13. Repository Architecture

The repository is organized to keep major system components separated:

```text
iam-reference/
│
├── backend/
│   └── Spring Boot application
│
├── policy-service/
│   └── .NET policy service (planned)
│
├── frontend/
│   └── React/Vite administrative UI (planned)
│
├── docs/
│   └── Architecture and project documentation
│
├── README.md
├── LICENSE
└── .gitignore
```

Only the backend currently contains implemented application code. The other top-level components will be introduced as their implementation begins.

## 14. Development and Integration Strategy

Development uses a shared integration branch:

```text
main
  │
  └── dev
       │
       ├── feature/domain-model
       ├── feature/rbac-engine
       ├── feature/abac-engine
       ├── feature/policy-service
       └── ...
```

Each contributor develops on their own feature branch.

Changes are merged into `dev` through Pull Requests.

`main` is reserved for stable project states and releases.

## 15. Current Implementation Status

At the initial documentation stage:

### Implemented

* Repository structure.
* Git branch workflow.
* Spring Boot backend skeleton.
* Java 17.
* Maven.
* PostgreSQL connectivity.
* Flyway infrastructure.
* Local database configuration.
* Initial application context test.

### In development

* Core IAM domain model.
* RBAC engine.
* ABAC engine.

### Planned

* Combined authorization decision engine.
* Audit logging.
* REST API expansion.
* .NET policy service.
* Policy simulation.
* React administrative UI.
* Complete test suite.
* Production/deployment configuration.

This document will be updated as implementation progresses.
