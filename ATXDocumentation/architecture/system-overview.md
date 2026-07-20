# System Overview

## Application Identity

- **Name**: Spring PetClinic Sample Application
- **Group ID**: org.springframework.samples
- **Artifact ID**: spring-petclinic
- **Version**: 4.0.0-SNAPSHOT
- **License**: Apache License 2.0

## Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Language | Java | 17 |
| Framework | Spring Boot | 4.1.0 |
| Web | Spring MVC (WebMVC) | Managed |
| Template Engine | Thymeleaf | Managed |
| Persistence | Spring Data JPA + Hibernate | Managed |
| Caching | Spring Cache + JCache + Caffeine | Managed |
| Validation | Jakarta Bean Validation | Managed |
| Database (default) | H2 (in-memory) | Managed |
| Database (production) | MySQL 9.7 / PostgreSQL 18.4 | External |
| Build System | Maven + Gradle (dual) | Maven 3.x / Gradle 8.x |
| Native Image | GraalVM | Managed |
| Monitoring | Spring Boot Actuator | Managed |

## Deployment Model

### Local Development
- Embedded Tomcat via Spring Boot
- H2 in-memory database (default profile)
- Optional Docker Compose for MySQL/PostgreSQL

### Container Deployment
- Spring Boot OCI image build plugin (no Dockerfile)
- Docker Compose: MySQL 9.7 + PostgreSQL 18.4 services

### Kubernetes
- PetClinic Deployment with NodePort Service (port 80 → 8080)
- PostgreSQL Deployment with ClusterIP Service
- Service Binding for database credentials
- Health probes: `/livez` (liveness), `/readyz` (readiness)

## Key Architectural Decisions

1. **Server-side rendering** via Thymeleaf (no SPA/REST API for frontend)
2. **SQL-based schema init** instead of Hibernate DDL auto-generation or migration tools
3. **JPA eager fetching** on all relationships for simplicity
4. **No security layer** - sample application without authentication
5. **Dual build system** - both Maven and Gradle supported
6. **GraalVM native image** support via runtime hints
7. **Spring profiles** for database switching (h2/mysql/postgres)

## Cross-References

- [Components](components.md)
- [Dependencies](dependencies.md)
- [Patterns](patterns.md)
- [Project Overview](../project-overview.md)
