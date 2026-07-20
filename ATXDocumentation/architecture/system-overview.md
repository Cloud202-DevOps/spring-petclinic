# System Overview

## Application Identity

- **Name**: Spring PetClinic
- **Group**: `org.springframework.samples`
- **Artifact**: `spring-petclinic`
- **Version**: 4.0.0-SNAPSHOT
- **License**: Apache License, Version 2.0

## Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Language | Java | 17 |
| Framework | Spring Boot | 4.1.0 |
| Web | Spring MVC (WebMVC) | 7.x (managed) |
| Template Engine | Thymeleaf | Managed by BOM |
| Persistence | Spring Data JPA + Hibernate | Managed by BOM |
| Caching | JCache API + Caffeine | Managed by BOM |
| Validation | Jakarta Bean Validation (Hibernate Validator) | Managed by BOM |
| Database (dev) | H2 (in-memory) | Managed by BOM |
| Database (prod) | MySQL 9.7 / PostgreSQL 18.4 | Via Docker |
| CSS Framework | Bootstrap | 5.3.8 |
| Icons | Font Awesome | 4.7.0 |
| Build Tools | Maven + Gradle | Wrapper-managed |
| Testing | JUnit 5 + Testcontainers | Managed by BOM |
| Native Image | GraalVM Native Build Tools | 1.1.2 |
| Monitoring | Spring Boot Actuator | Managed by BOM |

## Deployment Model

The application supports multiple deployment configurations:

1. **Local Development**: H2 in-memory database, Spring Boot DevTools
2. **Docker Compose**: MySQL 9.7 or PostgreSQL 18.4 containers
3. **Kubernetes**: K8s manifests available in `k8s/` directory
4. **GraalVM Native**: Native image compilation support via `native-maven-plugin`
5. **Gitpod**: Cloud IDE support via `.gitpod.yml`

## Architecture Style

**Monolithic MVC Web Application** with:
- Server-side rendered HTML (Thymeleaf)
- RESTful JSON endpoint for vets (`/vets`)
- Spring Data JPA repositories for data access
- JCache/Caffeine caching for frequently accessed data
- Multi-database support via Spring profiles

## Key Architectural Decisions

1. **No Service Layer**: Controllers directly access repositories, keeping the architecture simple for a sample application
2. **EAGER Fetching**: All JPA relationships use eager loading for simplicity
3. **Dual Build System**: Both Maven and Gradle are supported for flexibility
4. **Profile-based Database Selection**: Database choice is controlled by Spring profiles (`mysql`, `postgres`, or default H2)
5. **GraalVM Native Support**: `PetClinicRuntimeHints` provides reflection hints for ahead-of-time compilation
6. **Internationalization**: 9 locale files with session-based locale resolution

## Related Documents

- [Components](components.md)
- [Dependencies](dependencies.md)
- [Patterns](patterns.md)
- [Project Overview](../project-overview.md)
