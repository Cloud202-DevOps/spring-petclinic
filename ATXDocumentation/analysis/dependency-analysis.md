# Dependency Analysis

## Internal Dependencies

### Package Dependency Graph

```
owner ──→ model
vet ──→ model
system ──→ (Spring Framework only)
model ──→ (Jakarta Persistence only)
```

### Class-Level Dependencies

#### Owner Package → Model Package
- `Owner` extends `Person` (from model)
- `Pet` extends `NamedEntity` (from model)
- `Visit` extends `BaseEntity` (from model)
- `PetType` extends `NamedEntity` (from model)

#### Vet Package → Model Package
- `Vet` extends `Person` (from model)
- `Specialty` extends `NamedEntity` (from model)

#### Controller → Repository Dependencies
- `OwnerController` → `OwnerRepository`
- `PetController` → `OwnerRepository`, `PetTypeRepository`
- `VisitController` → `OwnerRepository`
- `VetController` → `VetRepository`
- `PetTypeFormatter` → `PetTypeRepository`

## External Dependency Analysis

### Spring Boot Starter Composition

```
spring-boot-starter-webmvc
  ├── spring-webmvc
  ├── spring-boot-starter (logging, yaml, etc.)
  └── embedded Tomcat

spring-boot-starter-data-jpa
  ├── spring-data-jpa
  ├── hibernate-core
  └── spring-boot-starter-jdbc (HikariCP)

spring-boot-starter-thymeleaf
  └── thymeleaf-spring6

spring-boot-starter-cache
  └── spring-context-support (cache abstraction)

spring-boot-starter-validation
  └── hibernate-validator

spring-boot-starter-actuator
  ├── micrometer-core
  └── actuator endpoints
```

### Direct External Dependencies (Non-Spring)

| Dependency | Used By | Replaceable |
|------------|---------|-------------|
| javax.cache:cache-api | CacheConfiguration | Yes (Spring Cache alone) |
| jakarta.xml.bind-api | Vets (XML serialization) | Yes (remove XML support) |
| Caffeine | Runtime cache provider | Yes (EhCache, Hazelcast, etc.) |
| H2 | Default database | Yes (any JDBC database) |
| Bootstrap 5.3.8 | Templates (CSS/JS) | Yes (any CSS framework) |
| Font Awesome 4.7.0 | Templates (icons) | Yes (any icon library) |
| webjars-locator-lite | WebJar resolution | Required if using WebJars |

### Transitive Dependency Highlights

| Root Dependency | Key Transitive | Version |
|----------------|---------------|---------|
| spring-boot-starter-data-jpa | Hibernate 7.x | Managed |
| spring-boot-starter-data-jpa | HikariCP | Managed |
| spring-boot-starter-webmvc | Tomcat (embedded) | Managed |
| spring-boot-starter-webmvc | Jackson (JSON) | Managed |
| spring-boot-starter-validation | Hibernate Validator | Managed |

## Dependency Health Assessment

| Category | Status | Notes |
|----------|--------|-------|
| Spring Boot ecosystem | Current (4.1.0) | Latest release |
| Database drivers | Managed versions | Up to date |
| Frontend assets | Mixed | Bootstrap current, Font Awesome outdated |
| Build plugins | Current | Checkstyle pinned to v12 (JDK constraint) |
| Test dependencies | Current | Testcontainers managed by Boot |

## Cross-References

- [Dependencies](../architecture/dependencies.md)
- [Outdated Components](../technical-debt/outdated-components.md)
- [Code Metrics](code-metrics.md)
