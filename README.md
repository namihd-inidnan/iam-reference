# IAM Reference

A reference implementation of a Zero Trust Identity and Access Management (IAM) system focused on role-based access control (RBAC), attribute-based access control (ABAC), policy evaluation, and auditability.

## Overview

This project is being developed as a practical reference implementation of an IAM system. It is designed to demonstrate how authentication, authorization, policy evaluation, and auditing can be combined into a structured access-control platform.

The project is being developed incrementally, with the core IAM domain model forming the foundation for the RBAC and ABAC engines.

## Goals

* Model users, roles, permissions, and access-control policies.
* Implement hierarchical RBAC with effective-permission evaluation.
* Implement an ABAC condition language with tokenization, parsing, and evaluation.
* Combine RBAC and ABAC decisions into a unified authorization pipeline.
* Provide APIs for managing authorization data and performing access checks.
* Record authorization and security-related decisions through audit logging.
* Provide a standalone policy service for policy evaluation.
* Provide an administrative interface for IAM management.
* Maintain a clear, testable, and documented architecture.

## Current Status

The repository currently contains the initial Spring Boot backend foundation and development infrastructure.

Implemented:

* Git/GitHub repository and collaborative development workflow.
* Spring Boot backend skeleton.
* Java 17 configuration.
* Maven build configuration.
* PostgreSQL development database configuration.
* Flyway migration infrastructure.
* Initial Spring application context test.
* Local database configuration separated from committed repository configuration.

The RBAC engine, ABAC engine, combined authorization pipeline, policy service, APIs, audit logging, and administrative UI are being developed incrementally.

## Technology Stack

### Backend

* Java 17
* Spring Boot
* Spring Web
* Spring Security
* Spring Data JPA
* Maven

### Database

* PostgreSQL
* Flyway

### Other planned components

* React-based administrative UI
* Standalone .NET policy service

## Repository Structure

```text
iam-reference/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   ├── pom.xml
│   ├── mvnw
│   └── mvnw.cmd
│
├── docs/
│
├── README.md
├── LICENSE
└── .gitignore
```

Additional components and documentation will be added as development progresses.

## Local Development

### Prerequisites

* Java 17
* PostgreSQL 18 or a compatible PostgreSQL version
* Git

### Database

Create a local PostgreSQL database named:

```text
iam_reference
```

The application uses a local Spring profile for developer-specific database configuration.

Create:

```text
backend/src/main/resources/application-local.properties
```

using the committed example as a template:

```text
backend/src/main/resources/application-local.properties.example
```

The local configuration file contains developer-specific database credentials and must not be committed.

### Run Tests

From the `backend` directory:

```bash
mvnw test
```

On Windows:

```cmd
mvnw.cmd test
```

### Run the Backend

From the `backend` directory:

```cmd
mvnw.cmd spring-boot:run
```

## Development Workflow

The repository uses the following branch strategy:

```text
main
  │
  └── dev
       │
       ├── feature/...
       ├── fix/...
       └── docs/...
```

* `main` contains stable project states.
* `dev` is the integration branch.
* Feature and documentation work is performed on dedicated branches.
* Changes are submitted through Pull Requests.
* Pull Requests are reviewed before being merged into `dev`.

## Architecture

See [Architecture Documentation](docs/architecture.md) for the current system architecture and planned component boundaries.

## Contributors

### Theepash Mani

Primary areas of contribution:

* Core IAM domain model
* ABAC condition engine
* ABAC API endpoints
* Standalone .NET policy service
* Joint authorization decision pipeline

### Project Teammate

Primary areas of contribution:

* Repository and project scaffold
* RBAC engine
* RBAC API endpoints
* Policy simulation
* Project documentation
* Joint authorization decision pipeline

Both contributors participate in testing and the design of shared components.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
