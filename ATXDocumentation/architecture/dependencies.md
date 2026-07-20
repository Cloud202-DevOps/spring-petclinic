# Dependencies

## Internal Module Dependencies

```
owner module ──depends on──→ model module (BaseEntity, NamedEntity, Person)
vet module   ──depends on──→ model module (NamedEntity, Person)
system module ──standalone── (no domain dependencies)
```

### Detailed Internal Dependency Map

| Source | Depends On | Relationship |
|--------|-----------|--------------|
| `Owner` | `Person` | Inheritance |
| `Pet` | `NamedEntity` | Inheritance |
| `PetType` | `NamedEntity` | Inheritance |
| `Visit` | `BaseEntity` | Inheritance |
| `Vet` | `Person` | Inheritance |
| `Specialty` | `NamedEntity` | Inheritance |
| `Owner` | `Pet`, `Visit` | Composition (OneToMany) |
| `Pet` | `PetType`, `Visit` | Association (ManyToOne, OneToMany) |
| `Vet` | `Specialty` | Association (ManyToMany) |
| `OwnerController` | `OwnerRepository` | Dependency injection |
| `PetController` | `OwnerRepository`, `PetTypeRepository` | Dependency injection |
| `VisitController` | `OwnerRepository` | Dependency injection |
| `VetController` | `VetRepository` | Dependency injection |
| `PetTypeFormatter` | `PetTypeRepository` | Dependency injection |
| `PetClinicRuntimeHints` | `BaseEntity`, `Person`, `Vet` | Reflection registration |

## External Dependencies

### Runtime Dependencies (Production)

| Dependency | Group ID | Purpose |
|-----------|----------|---------|
| spring-boot-starter-actuator | org.springframework.boot | Health, metrics, info endpoints |
| spring-boot-starter-cache | org.springframework.boot | Caching abstraction |
| spring-boot-starter-data-jpa | org.springframework.boot | JPA with Hibernate |
| spring-boot-starter-thymeleaf | org.springframework.boot | Template rendering |
| spring-boot-starter-validation | org.springframework.boot | Bean validation |
| spring-boot-starter-webmvc | org.springframework.boot | Spring MVC web framework |
| cache-api | javax.cache | JCache JSR-107 API |
| jakarta.xml.bind-api | jakarta.xml.bind | JAXB XML binding API |
| h2 | com.h2database | Embedded database (default) |
| caffeine | com.github.ben-manes.caffeine | High-performance cache |
| mysql-connector-j | com.mysql | MySQL JDBC driver |
| postgresql | org.postgresql | PostgreSQL JDBC driver |
| webjars-locator-lite | org.webjars | Version 1.1.3, WebJars resolution |
| bootstrap | org.webjars.npm | Version 5.3.8, CSS framework |
| font-awesome | org.webjars.npm | Version 4.7.0, Icon library |

### Development Dependencies

| Dependency | Group ID | Purpose |
|-----------|----------|---------|
| spring-boot-devtools | org.springframework.boot | Hot-reload, live restart |

### Test Dependencies

| Dependency | Group ID | Purpose |
|-----------|----------|---------|
| spring-boot-starter-data-jpa-test | org.springframework.boot | JPA test utilities |
| spring-boot-starter-restclient-test | org.springframework.boot | REST client testing |
| spring-boot-starter-webmvc-test | org.springframework.boot | MockMvc testing |
| spring-boot-testcontainers | org.springframework.boot | Testcontainers integration |
| spring-boot-docker-compose | org.springframework.boot | Docker Compose for tests |
| testcontainers-junit-jupiter | org.testcontainers | JUnit 5 Testcontainers |
| testcontainers-mysql | org.testcontainers | MySQL container |

### Build Plugins

| Plugin | Version | Purpose |
|--------|---------|---------|
| maven-enforcer-plugin | (managed) | Enforces Java version |
| spring-javaformat-maven-plugin | 0.0.47 | Code format validation |
| maven-checkstyle-plugin | 3.6.0 | Code style checking |
| checkstyle | 12.3.1 | Style rules engine |
| nohttp-checkstyle | 0.0.11 | HTTP link validation |
| native-maven-plugin | (GraalVM) | Native image compilation |
| spring-boot-maven-plugin | (managed) | Build info, packaging |
| jacoco-maven-plugin | 0.8.15 | Code coverage |
| git-commit-id-maven-plugin | (managed) | Git info for actuator |
| cyclonedx-maven-plugin | (managed) | SBOM generation |
| libsass-maven-plugin | 0.3.4 | SCSS compilation (CSS profile) |

## Dependency Graph

```
┌──────────────────────────────┐
│        Spring Boot 4.1.0     │
│  ┌─────┐ ┌────┐ ┌────────┐  │
│  │ MVC │ │JPA │ │Thymeleaf│  │
│  └──┬──┘ └─┬──┘ └───┬────┘  │
└─────┼───────┼────────┼───────┘
      │       │        │
      ▼       ▼        ▼
┌──────────────────────────────┐
│      Application Layer       │
│  Controllers → Repositories  │
│       ↕            ↕         │
│  Formatters    Entity Model  │
│  Validators                  │
└──────────────────────────────┘
      │       │        │
      ▼       ▼        ▼
┌──────────┐ ┌────────────────┐
│ Caffeine │ │  Database      │
│  Cache   │ │ H2/MySQL/PG   │
└──────────┘ └────────────────┘
```

## Cross-References

- [System Overview](system-overview.md) - Technology stack
- [Components](components.md) - Component breakdown
- [Dependency Analysis](../analysis/dependency-analysis.md) - Detailed analysis
