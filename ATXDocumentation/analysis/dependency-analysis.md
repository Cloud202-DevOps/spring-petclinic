# Dependency Analysis

## Internal Dependencies

### Module Coupling Matrix

| Module | Model | Owner | Vet | System |
|--------|-------|-------|-----|--------|
| **Model** | — | — | — | — |
| **Owner** | depends | — | — | — |
| **Vet** | depends | — | — | — |
| **System** | — | — | — | — |

**Coupling Assessment**: Low coupling. Only vertical dependencies (domain → model base classes). No circular dependencies. Modules are independently testable.

### Class-Level Dependencies (Owner Module)

```
OwnerController
  └── OwnerRepository

PetController
  ├── OwnerRepository
  └── PetTypeRepository

VisitController
  └── OwnerRepository

PetTypeFormatter
  └── PetTypeRepository
```

## External Dependency Analysis

### Spring Boot Starter Dependencies

The application uses 6 Spring Boot starters, each pulling transitive dependencies:

| Starter | Key Transitive Dependencies |
|---------|---------------------------|
| spring-boot-starter-webmvc | Spring MVC, Embedded Tomcat, Jackson |
| spring-boot-starter-data-jpa | Hibernate ORM, HikariCP, Spring Data JPA |
| spring-boot-starter-thymeleaf | Thymeleaf Engine, Thymeleaf Spring integration |
| spring-boot-starter-validation | Hibernate Validator, Jakarta Validation API |
| spring-boot-starter-cache | Spring Cache abstraction |
| spring-boot-starter-actuator | Micrometer, Spring Boot Actuator |

### Direct Runtime Dependencies

| Dependency | Criticality | Replaceable | Notes |
|-----------|-------------|-------------|-------|
| Caffeine | Medium | Yes (any JCache provider) | Cache implementation |
| H2 | Low | Yes (any JDBC database) | Default dev database |
| MySQL Connector | Medium | N/A | Production database driver |
| PostgreSQL | Medium | N/A | Production database driver |
| WebJars (Bootstrap, FA) | Low | Yes (CDN/npm) | Frontend assets |
| javax.cache (JCache) | Low | Yes (Spring Cache) | Caching API |
| jakarta.xml.bind-api | Low | Removable | Only for XML vet endpoint |

### Build-Only Dependencies

| Dependency | Purpose | Required at Runtime |
|-----------|---------|-------------------|
| Checkstyle 12.3.1 | Code style checking | No |
| Spring Java Format 0.0.47 | Formatting validation | No |
| nohttp-checkstyle 0.0.11 | HTTP link checking | No |
| JaCoCo 0.8.15 | Code coverage | No |
| GraalVM native tools | Native image compilation | No |
| CycloneDX | SBOM generation | No |
| libsass 0.3.4 | SCSS compilation | No (optional CSS profile) |

### Test Dependencies

| Dependency | Purpose |
|-----------|---------|
| spring-boot-starter-*-test | Testing utilities per module |
| spring-boot-testcontainers | Container management |
| testcontainers-junit-jupiter | JUnit 5 integration |
| testcontainers-mysql | MySQL container |
| spring-boot-docker-compose | Docker Compose integration |

## Dependency Health

| Category | Status | Notes |
|----------|--------|-------|
| Framework (Spring Boot) | Current | 4.1.0 is latest |
| Database drivers | Current | Managed by Spring Boot BOM |
| Test libraries | Current | Managed by Spring Boot BOM |
| Build plugins | Current | Minor upgrades available |
| Frontend (Font Awesome) | Outdated | 4.7.0 vs 6.x |

## Supply Chain Risk

- All dependencies from Maven Central (standard public repository)
- No custom or third-party repository URLs
- CycloneDX SBOM generation for supply chain visibility
- Maven Enforcer plugin validates build environment

## Cross-References

- [Dependencies](../architecture/dependencies.md) - Full dependency list
- [Outdated Components](../technical-debt/outdated-components.md) - Version analysis
- [Security Patterns](security-patterns.md) - Security assessment
