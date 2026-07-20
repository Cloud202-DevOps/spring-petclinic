# ATX Documentation - Spring PetClinic

## Project Summary

**Spring PetClinic** is a Spring Boot 4.1.0 / Java 17 web application demonstrating a veterinary clinic management system with owner, pet, visit, and veterinarian management.

| Key Fact | Value |
|----------|-------|
| Framework | Spring Boot 4.1.0 |
| Language | Java 17 |
| Build | Maven + Gradle |
| Database | H2 (default), MySQL, PostgreSQL |
| Architecture | Layered MVC (Server-side rendered) |

---

## Quick Navigation

### Core Documentation

| Document | Description |
|----------|-------------|
| [Project Overview](project-overview.md) | Technology stack, structure, key facts |
| [Technical Debt Report](technical-debt-report.md) | **Priority reading** — debt summary + AWS recommendation |

### Architecture

| Document | Description |
|----------|-------------|
| [System Overview](architecture/system-overview.md) | High-level architecture and deployment model |
| [Components](architecture/components.md) | All system components with responsibilities |
| [Dependencies](architecture/dependencies.md) | External/internal dependencies with versions |
| [Patterns](architecture/patterns.md) | Design patterns and anti-patterns identified |

### Behavior (Early Access)

| Document | Description |
|----------|-------------|
| [Business Logic](behavior/business-logic.md) | Business rules for all operations |
| [Workflows](behavior/workflows.md) | End-to-end process flows |
| [Decision Logic](behavior/decision-logic.md) | Decision trees and branching logic |
| [Error Handling](behavior/error-handling.md) | Exception patterns and recovery |

### Reference

| Document | Description |
|----------|-------------|
| [Program Structure](reference/program-structure.md) | Package hierarchy and class inventory |
| [Interfaces](reference/interfaces.md) | Repository, Formatter, Validator contracts |
| [Data Models](reference/data-models.md) | Entity definitions and relationships |
| [API Reference](reference/api-reference.md) | All HTTP endpoints and model attributes |
| [Modules](reference/modules.md) | Module organization and resources |

### Analysis

| Document | Description |
|----------|-------------|
| [Code Metrics](analysis/code-metrics.md) | Source statistics and coverage indicators |
| [Complexity Analysis](analysis/complexity-analysis.md) | Cyclomatic complexity hotspots |
| [Dependency Analysis](analysis/dependency-analysis.md) | Dependency tree and criticality |
| [Security Patterns](analysis/security-patterns.md) | Security posture assessment |
| [Tech Debt](analysis/tech-debt.md) | Comprehensive debt assessment |

### Technical Debt

| Document | Description |
|----------|-------------|
| [Summary](technical-debt/summary.md) | All debt items categorized |
| [Outdated Components](technical-debt/outdated-components.md) | Version analysis with upgrade paths |
| [Maintenance Burden](technical-debt/maintenance-burden.md) | High-maintenance areas |
| [Remediation Plan](technical-debt/remediation-plan.md) | Prioritized action items |

### Diagrams

| Document | Description |
|----------|-------------|
| [Structural Diagrams](diagrams/structural/component-diagrams.md) | Component, class, and deployment diagrams |
| [Behavioral Diagrams](diagrams/behavioral/sequence-diagrams.md) | Sequence, activity, and state diagrams |
| [Architecture Diagrams](diagrams/architecture/system-context.md) | Context, integration, and security diagrams |

### Migration

| Document | Description |
|----------|-------------|
| [Component Order](migration/component-order.md) | Dependency-based migration sequence |
| [Test Specifications](migration/test-specifications.md) | Required test coverage for migration |
| [Validation Criteria](migration/validation-criteria.md) | Success criteria checklist |

### Specialized

| Document | Description |
|----------|-------------|
| [Database Patterns](specialized/database-patterns.md) | Schema, queries, dialect differences |
| [Infrastructure & Deployment](specialized/infrastructure-deployment.md) | Docker, K8s, native image, CI/CD |

---

## AWS Transformation Recommendation

See [Technical Debt Report](technical-debt-report.md) for the recommended AWS transformation: **AWS/java-version-upgrade** (Java 17 → 21).
