# Project Overview

## Application Identity

| Property | Value |
|----------|-------|
| **Name** | Spring PetClinic |
| **Type** | Web Application (Server-Side Rendered) |
| **Domain** | Veterinary Clinic Management |
| **Version** | 4.0.0-SNAPSHOT |
| **License** | Apache License 2.0 |

## Purpose

Spring PetClinic is a sample application demonstrating Spring Boot best practices. It provides a web interface for managing a veterinary clinic including:
- Pet owner registration and search
- Pet registration with type classification
- Veterinary visit scheduling
- Veterinarian directory with specialties

## Technology Summary

| Category | Technology |
|----------|-----------|
| Language | Java 17 |
| Framework | Spring Boot 4.1.0 |
| Web Layer | Spring MVC + Thymeleaf |
| Persistence | Spring Data JPA + Hibernate |
| Database | H2 (dev), MySQL 9.7, PostgreSQL 18.4 |
| Caching | JCache + Caffeine |
| Build | Maven + Gradle (dual) |
| Testing | JUnit 5, MockMvc, Testcontainers |
| Deployment | Docker Compose, Kubernetes |
| Native | GraalVM Native Image support |

## Codebase Statistics

| Metric | Value |
|--------|-------|
| Total source LOC | ~15,282 |
| Main Java classes | 30 |
| Test Java classes | 18 |
| HTML templates | 11 |
| Database schemas | 3 (H2, MySQL, PostgreSQL) |
| Supported languages (i18n) | 9 |

## Key Features

1. **Owner Management** — CRUD with last-name search and pagination
2. **Pet Management** — Registration with duplicate name detection and type validation
3. **Visit Scheduling** — Future-date enforcement, cascaded persistence
4. **Vet Directory** — Cached paginated listing with specialty display
5. **Internationalization** — 9 languages with session-based locale switching
6. **Multi-Database** — Profile-based database selection
7. **Kubernetes-Ready** — Service binding, health probes, projected secrets
8. **Native Image** — GraalVM support via RuntimeHintsRegistrar

## Modernization Assessment

| Aspect | Status |
|--------|--------|
| Framework currency | Current (Spring Boot 4.1.0) |
| Java version | Supported LTS (17), upgradeable to 21 |
| Cloud readiness | High (K8s, health probes, external config) |
| Technical debt | Low |
| Security posture | Basic (no auth — sample app) |

## Cross-References

- [README](README.md) — Full documentation navigation
- [Technical Debt Report](technical-debt-report.md) — Debt findings
- [System Overview](architecture/system-overview.md) — Architecture details
