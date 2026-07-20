# Analysis - Dependency Analysis

## Internal Dependencies Graph

```
                    ┌──────────────────────┐
                    │   model (base layer)  │
                    │ BaseEntity, Person,   │
                    │ NamedEntity           │
                    └──────────┬───────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
    ┌─────────────────┐ ┌───────────┐ ┌────────────────┐
    │  owner package  │ │vet package│ │ system package │
    │                 │ │           │ │                │
    │ Owner→Person    │ │ Vet→Person│ │ (no model dep) │
    │ Pet→NamedEntity │ │ Specialty │ │                │
    │ PetType→Named   │ │ →Named    │ │                │
    │ Visit→BaseEntity│ │           │ │                │
    └─────────────────┘ └───────────┘ └────────────────┘
```

## External Dependency Tree (Runtime)

```
spring-boot-starter-webmvc
├── spring-boot-starter (auto-configuration, logging)
├── spring-webmvc
├── spring-web
├── embedded-tomcat
└── jackson-databind (JSON serialization)

spring-boot-starter-data-jpa
├── spring-data-jpa
├── hibernate-core (ORM)
├── jakarta.persistence-api
└── HikariCP (connection pool)

spring-boot-starter-thymeleaf
├── thymeleaf
└── thymeleaf-spring6

spring-boot-starter-validation
└── hibernate-validator

spring-boot-starter-cache
└── spring-context-support (cache abstraction)

javax.cache:cache-api (JCache JSR-107)
com.github.ben-manes.caffeine:caffeine (cache provider)

com.h2database:h2 (default database)
com.mysql:mysql-connector-j (MySQL driver)
org.postgresql:postgresql (PostgreSQL driver)

jakarta.xml.bind:jakarta.xml.bind-api (JAXB for XML)

org.webjars:webjars-locator-lite:1.1.3
org.webjars.npm:bootstrap:5.3.8
org.webjars.npm:font-awesome:4.7.0
```

## Dependency Criticality

| Dependency | Criticality | Reason |
|-----------|------------|--------|
| Spring Boot 4.1.0 | Critical | Core framework, everything depends on it |
| Hibernate/JPA | Critical | All data access |
| Thymeleaf | High | All view rendering |
| H2 Database | Medium | Default/development database |
| Caffeine | Low | Performance optimization (cache) |
| WebJars (Bootstrap, FA) | Low | UI styling only |
| JAXB API | Low | Only used for Vets XML endpoint |

## Transitive Dependency Concerns

| Transitive Dep | Brought By | Notes |
|---------------|-----------|-------|
| Tomcat | spring-boot-starter-webmvc | Embedded servlet container |
| HikariCP | spring-boot-starter-data-jpa | Connection pooling |
| Jackson | spring-boot-starter-webmvc | JSON serialization |
| Logback | spring-boot-starter | Logging framework |
| SLF4J | spring-boot-starter | Logging abstraction |

## Build Tool Dependencies

### Maven Plugins
| Plugin | Version | Criticality |
|--------|---------|-------------|
| maven-enforcer-plugin | managed | Build - Java version check |
| spring-javaformat-maven-plugin | 0.0.47 | Build - code formatting |
| maven-checkstyle-plugin | 3.6.0 | Build - style checking |
| jacoco-maven-plugin | 0.8.15 | Build - coverage |
| native-maven-plugin | managed | Build - GraalVM |
| spring-boot-maven-plugin | 4.1.0 | Build - packaging |

### Gradle Plugins
| Plugin | Version | Criticality |
|--------|---------|-------------|
| org.springframework.boot | 4.1.0 | Build - Boot support |
| io.spring.dependency-management | 1.1.7 | Build - BOM management |
| org.graalvm.buildtools.native | 1.1.2 | Build - native image |
| org.cyclonedx.bom | 3.2.4 | Build - SBOM |
| io.spring.javaformat | 0.0.47 | Build - formatting |
| io.spring.nohttp | 0.0.11 | Build - HTTP checking |

## Related Documentation

- [Code Metrics](code-metrics.md)
- [Architecture Dependencies](../architecture/dependencies.md)
- [Tech Debt](tech-debt.md)
