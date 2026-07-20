# Spring PetClinic - Comprehensive Documentation

## Quick Navigation

| Section | Description |
|---------|-------------|
| [Technical Debt Report](technical-debt-report.md) | **START HERE** — Executive summary, AWS recommendations, prioritized issues |
| [Project Overview](project-overview.md) | High-level project description and technology stack |

## Documentation Sections

### [Architecture](architecture/)
System design, components, dependencies, and architectural patterns.
- [System Overview](architecture/system-overview.md) — Technology stack, deployment models, key decisions
- [Components](architecture/components.md) — Package structure, class responsibilities
- [Dependencies](architecture/dependencies.md) — Internal/external dependency mapping
- [Patterns](architecture/patterns.md) — Design patterns and anti-patterns identified

### [Behavior](behavior/)
Business logic, workflows, decision trees, and error handling.
- [Business Logic](behavior/business-logic.md) — All business rules by domain
- [Workflows](behavior/workflows.md) — End-to-end process flows
- [Decision Logic](behavior/decision-logic.md) — Conditional logic and decision trees
- [Error Handling](behavior/error-handling.md) — Exception patterns and recovery

### [Technical Debt](technical-debt/)
Detailed technical debt analysis with remediation planning.
- [Summary](technical-debt/summary.md) — Overview and prioritized items
- [Outdated Components](technical-debt/outdated-components.md) — Version analysis and EOL assessment
- [Maintenance Burden](technical-debt/maintenance-burden.md) — Ongoing maintenance concerns
- [Remediation Plan](technical-debt/remediation-plan.md) — Phased upgrade plan

### [Reference](reference/)
Complete structural reference for the codebase.
- [Program Structure](reference/program-structure.md) — File tree and organization
- [Interfaces](reference/interfaces.md) — All interfaces, contracts, and HTTP endpoints
- [Data Models](reference/data-models.md) — Entity definitions and relationships
- [API Reference](reference/api-reference.md) — Complete endpoint catalog
- [Modules](reference/modules.md) — Module organization and dependencies

### [Analysis](analysis/)
Code quality metrics and detailed assessments.
- [Code Metrics](analysis/code-metrics.md) — Lines of code, file counts, quality indicators
- [Complexity Analysis](analysis/complexity-analysis.md) — Cyclomatic complexity and coupling
- [Dependency Analysis](analysis/dependency-analysis.md) — Dependency trees and risk matrix
- [Security Patterns](analysis/security-patterns.md) — Security implementations and gaps
- [Tech Debt](analysis/tech-debt.md) — Quantified debt assessment

### [Diagrams](diagrams/)
Text-based architectural and behavioral diagrams.
- [Structural Diagrams](diagrams/structural/component-diagrams.md) — Component, class, package diagrams
- [Behavioral Diagrams](diagrams/behavioral/sequence-diagrams.md) — Sequence, activity, state diagrams
- [Architecture Diagrams](diagrams/architecture/system-context.md) — Context, integration, security boundaries

### [Migration](migration/)
Migration planning and validation.
- [Component Order](migration/component-order.md) — Dependency-based migration sequence
- [Test Specifications](migration/test-specifications.md) — Test coverage and validation tests
- [Validation Criteria](migration/validation-criteria.md) — Success criteria and quality gates

### [Specialized](specialized/)
Domain-specific technical documentation.
- [Database Schemas](specialized/database-schemas.md) — DDL, queries, and seed data
- [Infrastructure & Deployment](specialized/infrastructure-deployment.md) — Docker, K8s, profiles, CI/CD

---

## Project Summary

| Property | Value |
|----------|-------|
| **Application** | Spring PetClinic |
| **Framework** | Spring Boot 4.1.0 |
| **Language** | Java 17 |
| **Architecture** | Monolithic MVC |
| **Database** | H2 (dev) / MySQL 9.7 / PostgreSQL 18.4 |
| **Build** | Maven + Gradle (dual) |
| **Lines of Code** | ~5,585 (total source) |
| **Technical Debt Level** | Low-Medium (2.45/5) |
| **Recommended Transformation** | `AWS/java-version-upgrade` (Java 17 → 21) |
