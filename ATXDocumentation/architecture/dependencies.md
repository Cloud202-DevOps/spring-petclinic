# Dependencies

## Internal Component Dependencies

```
OwnerController → OwnerRepository
PetController → OwnerRepository, PetTypeRepository
VisitController → OwnerRepository
VetController → VetRepository

Owner → Person → BaseEntity
Pet → NamedEntity → BaseEntity
Visit → BaseEntity
Vet → Person → BaseEntity
PetType → NamedEntity → BaseEntity
Specialty → NamedEntity → BaseEntity

PetTypeFormatter → PetTypeRepository
CacheConfiguration → (javax.cache API)
WebConfiguration → (Spring MVC i18n)
PetClinicRuntimeHints → BaseEntity, Person, Vet
```

## Module Dependency Graph

```
[system] ──── standalone (CacheConfiguration, WebConfiguration, WelcomeController, CrashController)
[model]  ──── standalone base classes (no external module deps)
[owner]  ──── depends on [model] (Person, NamedEntity, BaseEntity)
[vet]    ──── depends on [model] (Person, NamedEntity)
```

## External Dependencies

### Runtime Dependencies

| GroupId | ArtifactId | Version | Purpose |
|---------|-----------|---------|---------|
| org.springframework.boot | spring-boot-starter-actuator | Managed | Production monitoring endpoints |
| org.springframework.boot | spring-boot-starter-cache | Managed | Caching abstraction |
| org.springframework.boot | spring-boot-starter-data-jpa | Managed | JPA + Hibernate + Spring Data |
| org.springframework.boot | spring-boot-starter-thymeleaf | Managed | Server-side HTML templates |
| org.springframework.boot | spring-boot-starter-validation | Managed | Bean Validation (Hibernate Validator) |
| org.springframework.boot | spring-boot-starter-webmvc | Managed | Spring MVC web framework |
| javax.cache | cache-api | Managed | JCache standard API |
| jakarta.xml.bind | jakarta.xml.bind-api | Managed | JAXB XML binding annotations |
| com.h2database | h2 | Managed | In-memory database (default) |
| com.github.ben-manes.caffeine | caffeine | Managed | High-performance cache implementation |
| com.mysql | mysql-connector-j | Managed | MySQL JDBC driver |
| org.postgresql | postgresql | Managed | PostgreSQL JDBC driver |
| org.webjars | webjars-locator-lite | 1.1.3 | WebJars resource resolution |
| org.webjars.npm | bootstrap | 5.3.8 | CSS framework |
| org.webjars.npm | font-awesome | 4.7.0 | Icon library |

### Development Dependencies

| GroupId | ArtifactId | Version | Purpose |
|---------|-----------|---------|---------|
| org.springframework.boot | spring-boot-devtools | Managed | Hot reload, dev utilities |

### Test Dependencies

| GroupId | ArtifactId | Version | Purpose |
|---------|-----------|---------|---------|
| org.springframework.boot | spring-boot-starter-*-test | Managed | Various test starters |
| org.springframework.boot | spring-boot-testcontainers | Managed | Testcontainers integration |
| org.springframework.boot | spring-boot-docker-compose | Managed | Docker Compose test support |
| org.testcontainers | testcontainers-junit-jupiter | Managed | JUnit 5 Testcontainers |
| org.testcontainers | testcontainers-mysql | Managed | MySQL container support |

### Build Plugins

| Plugin | Version | Purpose |
|--------|---------|---------|
| spring-boot-maven-plugin | Managed | Build info, fat JAR packaging |
| maven-enforcer-plugin | Managed | Java version enforcement |
| spring-javaformat-maven-plugin | 0.0.47 | Code formatting |
| maven-checkstyle-plugin | 3.6.0 | Code style checking |
| jacoco-maven-plugin | 0.8.15 | Code coverage |
| git-commit-id-maven-plugin | Managed | Git info for actuator |
| cyclonedx-maven-plugin | Managed | SBOM generation |
| native-maven-plugin (GraalVM) | Managed | Native image |

## Dependency Criticality

| Dependency | Criticality | Replacement Difficulty |
|-----------|-------------|----------------------|
| Spring Boot | Critical | Very High (framework) |
| Spring Data JPA | Critical | High (data layer) |
| Thymeleaf | High | Medium (view layer) |
| H2 Database | Medium | Low (dev only) |
| Caffeine Cache | Medium | Low (swap JCache impl) |
| Bootstrap/Font Awesome | Low | Low (UI assets) |

## Related Documents

- [System Overview](system-overview.md)
- [Components](components.md)
- [Dependency Analysis](../analysis/dependency-analysis.md)
