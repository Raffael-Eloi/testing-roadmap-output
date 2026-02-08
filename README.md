# Users Management API — Confidence Roadmap (English-US)

This repository represents a focused, confidence-building journey to design and implement a small but solid Users Management API using a milestone-driven approach. The emphasis is on understanding why we make certain architectural choices, building practical, incremental systems, and documenting the decision process along the way. Notion is used as the learning journal, and every milestone grows the system and your engineering judgment.

---

## Core Concept

- Domain: CRUD operations for User entities
- Outcome: A well-structured, maintainable API with clear boundaries, testability, and real-world practices (validation, CI, Docker, migrations, etc.)
- Mindset: Start small, iterate, reflect, and document. Focus on understanding “why” before “how.”

---

## Notion Journal Guideline

- Main Notion page: a single evolving system for the Users Management API (e.g., “Users Management API”)
- Subpages per milestone documenting evolution:
  - What was built
  - How it was built
  - Questions and unknowns
  - Errors and how they were solved
  - Personal reflections
  - What was learned
  - What should not be repeated
- Table of Contents and diagrams are encouraged to convey mental models and trade-offs.

Note: This readme provides the structure and prompts for the Notion workflow; implement the actual Notion entries as you progress.

---

## API Domain Definition

- Domain: Users Management
- Core Entity: User
  - Id: string (GUID/UUID)
  - Name: string
  - Email: string
  - Role: string (e.g., “admin”, “user”, etc.)
  - IsActive: boolean
  - CreatedAt: timestamp
  - UpdatedAt: timestamp

- Public API surface (CRUD):
  - POST /api/users — Create a new user
  - GET /api/users — List users (with optional filters, pagination)
  - GET /api/users/{id} — Retrieve a single user
  - PUT /api/users/{id} — Replace/Full update of a user
  - PATCH /api/users/{id} — Partial update of a user
  - DELETE /api/users/{id} — Deactivate or delete a user (depending on policy)

- Validation rules (initial scope):
  - Name is required
  - Email is required and must be valid format
  - Email must be unique (within the store)
  - Role is optional or constrained to a set of values
  - CreatedAt/UpdatedAt are managed by the system

- Storage strategy (evolving):
  - Milestone 0/1: In-memory store
  - Milestone 5+: Local DB (e.g., SQLite, PostgreSQL)
  - Milestone 6: Migrations
  - Milestone 7+: Public URL, etc.

- Observations on “why”: Early in-memory stores emphasize fast feedback for API shape, validation, and error handling without worrying about persistence. Real persistence comes later to expose real-world trade-offs (migrations, data consistency, backups).

---

## Repository Structure (Recommended)

- /src
  - /api (the web API layer)
  - /domain (User domain model and business logic)
  - /infrastructure (in-memory repositories, DB adapters)
  - /tests (unit/integration tests)
  - /docs (API docs, design notes)
- /tests (alternative location for tests)
- /docker (Dockerfiles and compose files, if using containers)
- /NotionJournal (optional local export of Notion content or references)
- .gitignore
- README.md (this file)

Branch naming convention (per milestone):
- milestone-{milestone_number}-{short_description}-username-feature_short_description

Example:
- milestone-1-start-up-users-api-johndoe-add-swagger

---

## Milestones (Must Follow This Order)

Each milestone includes goals, tasks, learning objectives, and prompts for [ME] and [HO] activities. Use the Notion journal to document details as described above.

### Milestone 0 — Git and GitHub Fundamentals

Goal: Build collaboration hygiene, history tracking, and professional workflows.

- Tasks
  - Create a project on GitHub
  - Add the mentor as a collaborator
  - Commit and push code regularly
  - Block commits to main without PRs; PRs must be reviewed and approved before merging
  - Use branches for features and fixes

- Concepts to understand
  - What is Git? Why version control matters
  - Pre-Git collaboration models (FTP, shared folders)
  - Commit as documentation

- [ME] Issues (reflection prompts)
  - Why is version control non-negotiable for engineers?
  - How does commit history become documentation?

- [HO] Challenges
  - Draw a simple diagram of a Git workflow (branching, PRs, reviews)
  - Explain Git concepts to someone with no backend background

---

### Milestone 0.1 — Programming Languages & Execution Model Fundamentals

Goal: Understand how languages are executed and how code becomes runnable software.

- Topics
  - Interpreted vs compiled vs hybrid models
  - Runtime details (IL, CLR, JIT concepts for .NET) or equivalents in chosen stack
  - Compile-time vs runtime behavior

- Concepts to understand
  - Source code vs machine code
  - Intermediate representations
  - Runtime environments

- [ME] Issues
  - Why execution models matter for debugging and performance reasoning
  - Which parts still feel “magical” and why

- [HO] Challenges
  - Diagram the execution flow for your chosen stack
  - Explain a JIT-like concept to a non-engineer

---

### Milestone 1 — Start Up

Goal: Create a simple Users API with in-memory storage; focus on startup and configuration.

- What to deliver
  - A minimal API with single-layer structure
  - In-memory storage for users
  - Basic startup and configuration
  - Swagger (or equivalent API docs UI)

- Questions to answer in the Notion page
  - What is a Web API project?
  - What are the project types in the chosen framework and why
  - Why Swagger helps the project

- [HO] Challenges
  - Implement a minimal in-memory User store and endpoints
  - Add Swagger/OpenAPI to expose endpoints

- [ME] Issues
  - Why a simple, explainable startup matters for maintainability
  - How architecture decisions impact future growth

---

### Milestone 1.1 — REST API Best Practices

Goal: Align the API with RESTful principles and consistent responses.

- Tasks
  - Use correct HTTP verbs, status codes
  - Consistent API responses
  - Use appropriate return types (e.g., ActionResult/Response wrappers)
  - Swagger configuration

- [ME] Issues
  - Pros/cons of different response formats
  - How to design responses that scale with features

- [HO] Challenges
  - Create a small spec and implement corresponding endpoints to match
  - Validate status codes for common error cases (400, 404, 409, 500)

---

### Milestone 1.2 — Architecture of the API

Goal: Introduce clear architectural boundaries and dependency direction.

- Challenge
  - Refactor the API to introduce a Domain layer
  - Separate concerns: controllers, services/use-cases, domain models
  - Use dependency injection to wire services

- Concepts
  - Layered architecture basics
  - Dependency injection basics and trade-offs

- [ME] Issues
  - Why architecture matters when the system grows
  - When simplicity beats abstraction

- [HO] Challenges
  - Implement a simple Domain, Application (Use Case), and Infrastructure separation
  - Wire dependencies in a testable way

---

### Milestone 1.3 — Validation

Goal: Explore validation strategies and determine where validation lives.

- Tasks
  - Review FluentValidation vs alternatives
  - Decide where validation should occur (application layer vs domain vs database)

- [ME] Questions
  - Why is the application layer a good place for validation?
  - Pros/cons of different validation strategies

- Validation Strategies to Explore
  - Data annotations
  - Domain-level validation
  - Database constraints
  - Frontend validation
  - External validation services
  - Throwing exceptions

- Key Insight: There is no single correct validation strategy; trade-offs depend on context.

---

### Milestone 2 — Automated Tests

Goal: Introduce a testing culture; unit and integration tests for the User domain.

- Tasks
  - Testing lifecycle basics
  - Application-layer tests
  - NUnit/FluentAssertions equivalents (or chosen framework)
  - Arrange/Act/Assert
  - Tests describe business rules, not implementation

- [ME] Issues
  - Why unit tests matter
  - Test pyramids, TDD considerations, coverage myths

- [HO] Challenges
  - Write tests that express business rules for user creation, updates, and retrieval

---

### Milestone 2.1 — HTTP and DNS

Goal: Deep dive into HTTP, DNS, statelessness, and network considerations.

- [ME] Issues
  - HTTP status codes and best practices
  - DNS reliability and networking vs application bugs

---

### Milestone 3 — Continuous Integration

Goal: Automate building, testing, and feedback.

- Tasks
  - CI concepts and culture
  - GitHub Actions or equivalent
  - Build → Tests
  - Branch protection and PR gates

- [ME] Issues
  - CI as culture, not tooling
  - Responsibility when pipelines fail

---

### Milestone 4 — Docker

Goal: Containerize the API and prepare for local/dev parity.

- Topics
  - Containers vs VMs
  - Docker fundamentals and best practices
  - Dockerfiles and Compose basics

- [ME] Issues
  - Docker’s role and its limits
  - Alternatives to Docker

- [HO] Challenges
  - Create Dockerfiles for API and run with Docker Compose
  - Validate containers start and communicate

---

### Hands-On Challenge — Dockerized User Management

- Build a full-stack-local containerized scenario (in a separate micro-POC or as an extension)
- Use Docker Compose to run services and ensure the API and any frontend (if applicable) communicate correctly
- Push images to a registry (e.g., Docker Hub)

---

### Milestone 5 — Local Database

Goal: Add persistence for Users.

- Tasks
  - Introduce a real database (local, in-container)
  - Configure application connection
  - Persist and retrieve users
  - Reproduce system with a single command

- [HO] Challenges
  - Replace in-memory store with a DB adapter
  - Ensure migrations and seed data support early tests

- [ME] Issues
  - Trade-offs between in-memory and persistent storage
  - Data modeling considerations for Users

---

### Milestone 6 — Migrations

Goal: Manage schema evolution safely.

- Tasks
  - Introduce migrations
  - Apply migrations locally
  - Version database changes
  - Understand rollback strategies

- [ME] Issues
  - Migration challenges and rollback risks
  - Schema design decisions for Users

---

### Milestone 7 — Publishing the API to a Public URL

Goal: Expose the API publicly with secure handling of settings.

- Tasks
  - Deploy publicly
  - Environment-specific configuration
  - Secrets management
  - Validate external access

---

### Milestone 8 — Continuous Delivery (CD)

Goal: Extend CI into CD for automated deployments.

- Tasks
  - Automate deployments
  - Release strategies and risk management
  - Keep system deployable and observable

---

### Milestone 9 — Infrastructure as Code (IaC)

Goal: Manage infrastructure with code.

- Tasks
  - Use Terraform or equivalent
  - Drift detection
  - Integrate IaC with CI/CD
  - Version and review infrastructure changes

---

## Issue Templates (To Use in Each Milestone)

Below are representative templates you can adapt per milestone. They follow the same structure as in the prompts and examples you provided.

- Example: TECH Issue
  - Details: A structured challenge about a technical implementation (e.g., adding a new endpoint, refactoring for architecture, etc.)
  - Goal, Challenge, Expected Behavior, Key Principles

- Example: ME Issue
  - Details: Reflection prompts about why we do things (tests, architecture, trade-offs, etc.)

- Example: HO Hands-On Issue
  - Details: Concrete, runnable challenges (e.g., dockerizing a component, wiring DB, etc.)

Tips:
- Start with a clearly stated Goal for each issue
- Include concrete Requirements and Expected Behavior
- Add a short “Key Principles” section to anchor learning
- Encourage personal reflections and trade-off discussions

---

## Learning Goals by Step

- Understand the “why” behind every choice (architecture, validation, testing, deployment)
- Build confidence through repeated, incremental practice
- Learn to trade off simplicity, maintainability, and future growth
- Document decisions, failures, and insights for a living portfolio
- Grow mindset: embracing unknowns, asking good questions, and iterating

---

## Validation Steps (Hands-On Example)

- After implementing a milestone, verify:
  - All endpoints respond with expected status codes
  - In-memory store behaves correctly
  - Validation errors are meaningful and actionable
  - If using Docker: containers start, services communicate, and endpoints work from inside/outside the container
  - If using a DB: migrations apply, data persists, and seeds are present

---

## Final Notes

- This roadmap is a guided journey, not a checklist. The aim is confidence, clarity, and engineering judgment—not speed.
- The Notion journal structure is essential for turning work into a living portfolio of decisions and learnings.
- There is no single “right” way to implement the API. Explore trade-offs, keep it practical, and iterate.

---

## Quick Start (Optional)

If you want a quick path to start a minimal Users API in a common stack, consider this simple blueprint:

- Language/Framework: Node.js + Express (quick to bootstrap)
- Data model: User { id, name, email, role, isActive, createdAt, updatedAt }
- Endpoints:
  - POST /api/users
  - GET /api/users
  - GET /api/users/:id
  - PUT /api/users/:id
  - PATCH /api/users/:id
  - DELETE /api/users/:id
- Storage: In-memory array for Milestone 0 → switch to a DB in Milestone 5
- Tests: Jest + SuperTest or equivalent
- Documentation: OpenAPI/Swagger for API surface

If you prefer .NET, you can map the same domain and endpoints to a Web API project with similar layering (Controllers → Services → Domain; EF Core for persistence later).

---

If you’d like, I can tailor this README to a specific tech stack (e.g., .NET 8 Web API, Node.js/Express, or Python FastAPI) and provide starter code snippets, a minimal OpenAPI spec, and a sample Notion structure you can copy into your workspace.