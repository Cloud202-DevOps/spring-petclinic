# Component Migration Order

## Overview

This document defines the order in which components should be migrated if the application is being rewritten, refactored, or ported to a new technology stack.

## Migration Order (Dependency-Based)

### Phase 1: Foundation (No Dependencies)

| Order | Component | Rationale |
|-------|-----------|-----------|
| 1.1 | `BaseEntity` | Root of all entity hierarchy, no dependencies |
| 1.2 | `NamedEntity` | Depends only on BaseEntity |
| 1.3 | `Person` | Depends only on BaseEntity |

### Phase 2: Reference Data Entities

| Order | Component | Rationale |
|-------|-----------|-----------|
| 2.1 | `PetType` | Simple entity, extends NamedEntity |
| 2.2 | `Specialty` | Simple entity, extends NamedEntity |

### Phase 3: Core Domain Entities

| Order | Component | Rationale |
|-------|-----------|-----------|
| 3.1 | `Visit` | Extends BaseEntity, no entity references |
| 3.2 | `Pet` | References PetType, contains Visits |
| 3.3 | `Owner` | References Pet (most complex entity) |
| 3.4 | `Vet` | References Specialty via join table |
| 3.5 | `Vets` | Wrapper around Vet collection |

### Phase 4: Data Access Layer

| Order | Component | Rationale |
|-------|-----------|-----------|
| 4.1 | `PetTypeRepository` | Simple CRUD + custom query |
| 4.2 | `OwnerRepository` | CRUD + search query |
| 4.3 | `VetRepository` | Read-only with caching |

### Phase 5: Infrastructure

| Order | Component | Rationale |
|-------|-----------|-----------|
| 5.1 | `CacheConfiguration` | Required before VetController |
| 5.2 | `WebConfiguration` | i18n support |
| 5.3 | `PetTypeFormatter` | Required before PetController |
| 5.4 | `PetValidator` | Required before PetController |

### Phase 6: Controllers (UI Layer)

| Order | Component | Rationale |
|-------|-----------|-----------|
| 6.1 | `WelcomeController` | Simplest controller, no dependencies |
| 6.2 | `CrashController` | Simple error demonstration |
| 6.3 | `VetController` | Read-only, cached data |
| 6.4 | `OwnerController` | CRUD with search |
| 6.5 | `PetController` | Complex validation, depends on Owner |
| 6.6 | `VisitController` | Depends on Owner/Pet relationship |

### Phase 7: Views and Resources

| Order | Component | Rationale |
|-------|-----------|-----------|
| 7.1 | Layout fragments | Base templates |
| 7.2 | Welcome/Error pages | Simple static views |
| 7.3 | Vet views | Read-only display |
| 7.4 | Owner views (CRUD) | Forms + list |
| 7.5 | Pet/Visit views | Nested forms |
| 7.6 | Static resources (CSS) | Styling |
| 7.7 | i18n message files | Localization |

### Phase 8: Database and Deployment

| Order | Component | Rationale |
|-------|-----------|-----------|
| 8.1 | Database schemas | Data structure |
| 8.2 | Sample data scripts | Test data |
| 8.3 | Docker Compose | Local dev environment |
| 8.4 | Kubernetes manifests | Production deployment |
| 8.5 | GraalVM hints | Native image support |

## Cross-References

- [Test Specifications](test-specifications.md) - Validation tests per phase
- [Validation Criteria](validation-criteria.md) - Success criteria
- [Components](../architecture/components.md) - Component details
