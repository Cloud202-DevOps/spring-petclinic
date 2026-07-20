# Architecture - Dependencies

## External Dependencies

### Spring Boot Starters (managed by Spring Boot 4.1.0 BOM)

| Dependency | Scope | Purpose |
|-----------|-------|---------|
| `spring-boot-starter-actuator` | runtime | Production monitoring endpoints |
| `spring-boot-starter-cache` | compile | Cache abstraction |
| `spring-boot-starter-data-jpa` | compile | JPA + Hibernate data access |
| `spring-boot-starter-thymeleaf` | compile | Server-side template rendering |
| `spring-boot-starter-validation` | compile | Jakarta Bean Validation |
| `spring-boot-starter-webmvc` | compile | Spring MVC web framework |
| `spring-boot-devtools` | developmentOnly | Hot reload during development |

### Database Drivers

| Dependency | Version | Scope | Purpose |
|-----------|---------|-------|---------|
| `com.h2database:h2` | (managed) | runtime | Embedded development database |
| `com.mysql:mysql-connector-j` | (managed) | runtime | MySQL production database |
| `org.postgresql:postgresql` | (managed) | runtime | PostgreSQL production database |

### Caching

| Dependency | Version | Scope | Purpose |
|-----------|---------|-------|---------|
| `javax.cache:cache-api` | (managed) | compile | JCache API (JSR-107) |
| `com.github.ben-manes.caffeine:caffeine` | (managed) | runtime | Cache implementation |

### Frontend (WebJars)

| Dependency | Version | Scope | Purpose |
|-----------|---------|-------|---------|
| `org.webjars:webjars-locator-lite` | 1.1.3 | runtime | WebJar URL resolution |
| `org.webjars.npm:bootstrap` | 5.3.8 | runtime | CSS framework |
| `org.webjars.npm:font-awesome` | 4.7.0 | runtime | Icon library |

### XML Binding

| Dependency | Version | Scope | Purpose |
|-----------|---------|-------|---------|
| `jakarta.xml.bind:jakarta.xml.bind-api` | (managed) | compile | JAXB annotations for Vets XML |

### Test Dependencies

| Dependency | Scope | Purpose |
|-----------|-------|---------|
| `spring-boot-starter-data-jpa-test` | test | JPA slice testing |
| `spring-boot-starter-restclient-test` | test | REST client testing |
| `spring-boot-starter-webmvc-test` | test | MVC slice testing |
| `spring-boot-testcontainers` | test | Testcontainers Spring integration |
| `spring-boot-docker-compose` | test | Docker Compose lifecycle |
| `org.testcontainers:testcontainers-junit-jupiter` | test | JUnit 5 container lifecycle |
| `org.testcontainers:testcontainers-mysql` | test | MySQL container |

### Build Plugins

| Plugin | Version | Purpose |
|--------|---------|---------|
| `spring-boot-maven-plugin` | 4.1.0 | Fat JAR packaging, build-info |
| `maven-enforcer-plugin` | (managed) | Enforce Java version |
| `spring-javaformat-maven-plugin` | 0.0.47 | Code formatting validation |
| `maven-checkstyle-plugin` | 3.6.0 | Code style checks |
| `checkstyle` | 12.3.1 | Checkstyle engine |
| `nohttp-checkstyle` | 0.0.11 | HTTP usage validation |
| `jacoco-maven-plugin` | 0.8.15 | Code coverage |
| `native-maven-plugin` | (managed) | GraalVM native compilation |
| `git-commit-id-maven-plugin` | (managed) | Git info in actuator |
| `cyclonedx-maven-plugin` | (managed) | SBOM generation |
| `io.spring.dependency-management` (Gradle) | 1.1.7 | BOM dependency management |
| `org.graalvm.buildtools.native` (Gradle) | 1.1.2 | Native image |

## Internal Component Dependencies

```
owner package:
  OwnerController → OwnerRepository
  PetController → OwnerRepository, PetTypeRepository
  VisitController → OwnerRepository
  PetTypeFormatter → PetTypeRepository
  Owner → Pet (OneToMany, CascadeType.ALL)
  Pet → Visit (OneToMany, CascadeType.ALL)
  Pet → PetType (ManyToOne)

vet package:
  VetController → VetRepository
  Vet → Specialty (ManyToMany)

system package:
  CacheConfiguration → JCache API
  WebConfiguration → Spring MVC i18n

model package (shared):
  BaseEntity ← NamedEntity, Person
  NamedEntity ← PetType, Specialty
  Person ← Owner, Vet
```

## Infrastructure Dependencies

| Component | Version | Purpose |
|-----------|---------|---------|
| MySQL (Docker) | 9.7 | Development/test database |
| PostgreSQL (Docker) | 18.4 | Development/test database |

## Related Documentation

- [System Overview](system-overview.md)
- [Components](components.md)
- [Dependency Analysis](../analysis/dependency-analysis.md)
