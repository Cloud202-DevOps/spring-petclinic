# Dependencies

## External Library Dependencies

### Compile Scope

| Group ID | Artifact ID | Version | Purpose |
|----------|------------|---------|---------|
| org.springframework.boot | spring-boot-starter-actuator | Managed (4.1.0) | Production monitoring endpoints |
| org.springframework.boot | spring-boot-starter-cache | Managed | Spring Cache abstraction |
| org.springframework.boot | spring-boot-starter-data-jpa | Managed | JPA + Hibernate + Spring Data |
| org.springframework.boot | spring-boot-starter-thymeleaf | Managed | Server-side HTML templates |
| org.springframework.boot | spring-boot-starter-validation | Managed | Jakarta Bean Validation |
| org.springframework.boot | spring-boot-starter-webmvc | Managed | Spring MVC web framework |
| javax.cache | cache-api | Managed | JSR-107 JCache API |
| jakarta.xml.bind | jakarta.xml.bind-api | Managed | JAXB for XML serialization |

### Runtime Scope

| Group ID | Artifact ID | Version | Purpose |
|----------|------------|---------|---------|
| com.h2database | h2 | Managed | Default in-memory database |
| com.github.ben-manes.caffeine | caffeine | Managed | JCache provider implementation |
| com.mysql | mysql-connector-j | Managed | MySQL JDBC driver |
| org.postgresql | postgresql | Managed | PostgreSQL JDBC driver |
| org.webjars | webjars-locator-lite | 1.1.3 | WebJar resource resolution |
| org.webjars.npm | bootstrap | 5.3.8 | CSS framework |
| org.webjars.npm | font-awesome | 4.7.0 | Icon library |

### Test Scope

| Group ID | Artifact ID | Version | Purpose |
|----------|------------|---------|---------|
| org.springframework.boot | spring-boot-starter-data-jpa-test | Managed | JPA test support |
| org.springframework.boot | spring-boot-starter-restclient | Managed | REST client for integration tests |
| org.springframework.boot | spring-boot-starter-restclient-test | Managed | REST client test utilities |
| org.springframework.boot | spring-boot-starter-thymeleaf-test | Managed | Thymeleaf view testing |
| org.springframework.boot | spring-boot-starter-validation-test | Managed | Validation test support |
| org.springframework.boot | spring-boot-starter-webmvc-test | Managed | MockMvc testing |
| org.springframework.boot | spring-boot-starter-actuator-test | Managed | Actuator endpoint testing |
| org.springframework.boot | spring-boot-testcontainers | Managed | Testcontainers integration |
| org.springframework.boot | spring-boot-docker-compose | Managed | Docker Compose test support |
| org.springframework.boot | spring-boot-starter-cache-test | Managed | Cache testing |
| org.testcontainers | testcontainers-junit-jupiter | Managed | JUnit 5 Testcontainers |
| org.testcontainers | testcontainers-mysql | Managed | MySQL Testcontainer |

### Build Plugin Dependencies

| Plugin | Version | Purpose |
|--------|---------|---------|
| spring-boot-maven-plugin | 4.1.0 | Boot packaging, build-info |
| native-maven-plugin (GraalVM) | Managed | Native image compilation |
| maven-enforcer-plugin | Managed | Java version enforcement |
| spring-javaformat-maven-plugin | 0.0.47 | Code formatting validation |
| maven-checkstyle-plugin | 3.6.0 | Code style checks |
| checkstyle | 12.3.1 | Checkstyle engine |
| jacoco-maven-plugin | 0.8.15 | Code coverage |
| git-commit-id-maven-plugin | Managed | Git info for Actuator |
| cyclonedx-maven-plugin | Managed | SBOM generation |

## Internal Component Dependencies

```
OwnerController ──→ OwnerRepository
PetController ──→ OwnerRepository, PetTypeRepository
VisitController ──→ OwnerRepository
VetController ──→ VetRepository
PetTypeFormatter ──→ PetTypeRepository
CacheConfiguration ──→ JCache API + Caffeine
WebConfiguration ──→ Spring MVC i18n
```

## Dependency Criticality

| Dependency | Criticality | Reason |
|------------|-------------|--------|
| Spring Boot Starter Web | Critical | Core web framework |
| Spring Data JPA | Critical | All data access |
| Thymeleaf | Critical | All UI rendering |
| H2 | High | Default development database |
| Caffeine | Medium | Cache provider (fallback: no caching) |
| Bootstrap/Font Awesome | Medium | UI styling (frontend only) |
| Actuator | Low | Monitoring (optional) |

## Cross-References

- [System Overview](system-overview.md)
- [Components](components.md)
- [Dependency Analysis](../analysis/dependency-analysis.md)
- [Outdated Components](../technical-debt/outdated-components.md)
