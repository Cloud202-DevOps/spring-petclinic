# System Overview

## Application Identity

- **Name**: Spring PetClinic
- **Group**: org.springframework.samples
- **Artifact**: spring-petclinic
- **Version**: 4.0.0-SNAPSHOT
- **License**: Apache License, Version 2.0

## Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Language | Java | 17 |
| Framework | Spring Boot | 4.1.0 |
| Web | Spring MVC (WebMVC) | via Spring Boot 4.1.0 |
| Template Engine | Thymeleaf | via Spring Boot 4.1.0 |
| ORM | Spring Data JPA / Hibernate | via Spring Boot 4.1.0 |
| Caching | JCache (JSR-107) + Caffeine | via Spring Boot 4.1.0 |
| Validation | Jakarta Bean Validation | via Spring Boot 4.1.0 |
| Database (default) | H2 (in-memory) | via Spring Boot 4.1.0 |
| Database (prod) | MySQL 9.7 / PostgreSQL 18.4 | runtime |
| Build Tools | Maven / Gradle | Maven Wrapper / Gradle 8.x |
| CSS Framework | Bootstrap 5.3.8 | WebJars |
| Icons | Font Awesome 4.7.0 | WebJars |
| Native Image | GraalVM | native-maven-plugin / buildtools 1.1.2 |
| Testing | JUnit 5, MockMvc, Testcontainers | via Spring Boot 4.1.0 |
| Code Quality | Checkstyle 12.3.1, Spring Java Format 0.0.47 | build plugins |
| SBOM | CycloneDX | build plugin |

## Deployment Model

The application supports three deployment modes:

1. **Local Development**: Embedded H2 in-memory database, Spring Boot DevTools hot-reload
2. **Docker Compose**: MySQL 9.7 and PostgreSQL 18.4 containers defined in `docker-compose.yml`
3. **Kubernetes**: Service binding pattern with projected secrets for PostgreSQL (manifests in `k8s/`)

## Architecture Style

**Server-side rendered MVC monolith** following the classic Spring MVC pattern:

- Controllers handle HTTP requests and return Thymeleaf view names
- Repository interfaces provide data access via Spring Data JPA
- Domain entities use JPA annotations for persistence mapping
- No REST API layer for the UI (except `/vets` JSON endpoint)
- Multi-database support via Spring Profiles (`mysql`, `postgres`)

## Key Architectural Decisions

1. **No service layer** - Controllers interact directly with repositories (simple CRUD app)
2. **Open Session in View disabled** (`spring.jpa.open-in-view=false`) - eager fetching used instead
3. **Eager fetch strategy** for Owner→Pets and Pet→Visits relationships
4. **GraalVM Native Image support** via RuntimeHintsRegistrar
5. **Internationalization** with session-based locale resolution (9 languages)
6. **Dual build system** - both Maven (pom.xml) and Gradle (build.gradle) supported
7. **SQL-based initialization** - schema and data loaded from classpath per database profile

## Cross-References

- [Components](components.md) - Detailed component breakdown
- [Dependencies](dependencies.md) - Library and module dependencies
- [Patterns](patterns.md) - Design patterns used
- [Data Models](../reference/data-models.md) - Entity relationships
