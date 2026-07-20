# Dependency Analysis

## Internal Dependencies

### Module-Level Dependencies

```
owner ──→ model (BaseEntity, Person, NamedEntity)
vet   ──→ model (Person, NamedEntity)
system ──→ (Spring Framework only, no app modules)
model  ──→ (Jakarta APIs only, no app modules)
```

### Class-Level Critical Paths

```
OwnerController → OwnerRepository → Owner → Pet → Visit
                                           → PetType
PetController → OwnerRepository → Owner → Pet
             → PetTypeRepository → PetType
VisitController → OwnerRepository → Owner → Pet → Visit
VetController → VetRepository → Vet → Specialty
```

### Shared Dependencies (Internal)

| Dependency | Consumers | Risk Level |
|-----------|-----------|------------|
| OwnerRepository | OwnerController, PetController, VisitController | High (single point) |
| Owner (entity) | OwnerController, PetController, VisitController | High (aggregate root) |
| BaseEntity | All entities (6 classes) | Low (stable) |
| Person | Owner, Vet | Low (stable) |
| NamedEntity | PetType, Specialty, Pet | Low (stable) |

## External Dependencies

### Dependency Tree (Simplified)

```
spring-boot-starter-webmvc
├── spring-boot-starter (logging, auto-config)
├── spring-webmvc
├── spring-web
└── embedded Tomcat

spring-boot-starter-data-jpa
├── spring-data-jpa
├── hibernate-core
├── jakarta.persistence-api
└── HikariCP (connection pool)

spring-boot-starter-thymeleaf
├── thymeleaf
└── thymeleaf-spring6

spring-boot-starter-validation
├── hibernate-validator
└── jakarta.validation-api

spring-boot-starter-cache
└── spring-context (cache abstraction)

javax.cache:cache-api (JCache standard)
jakarta.xml.bind:jakarta.xml.bind-api (JAXB)
caffeine (JCache provider)
h2 / mysql-connector-j / postgresql (JDBC)
```

### Version Management

All Spring-managed dependencies use the Spring Boot 4.1.0 BOM for version resolution. Only these versions are explicitly specified:

| Property | Value | Reason |
|----------|-------|--------|
| webjars-locator.version | 1.1.3 | Not in BOM |
| webjars-bootstrap.version | 5.3.8 | Not in BOM |
| webjars-font-awesome.version | 4.7.0 | Not in BOM |
| checkstyle.version | 12.3.1 | Pinned for JDK 17 compatibility |
| spring-format.version | 0.0.47 | Not in BOM |

### Dependency Risk Matrix

| Dependency | Criticality | Alternatives | Update Frequency |
|-----------|-------------|-------------|-----------------|
| Spring Boot | Critical | None (framework) | Quarterly |
| Hibernate/JPA | Critical | EclipseLink | Quarterly |
| Thymeleaf | High | FreeMarker, JSP | Semi-annual |
| H2 | Low | SQLite, Derby | Frequent |
| Caffeine | Medium | Ehcache, Redis | Frequent |
| Bootstrap | Low | Tailwind, Foundation | Frequent |

## Transitive Dependency Concerns

1. **Hibernate** brings significant transitive tree (bytecode enhancement, ANTLR, etc.)
2. **Tomcat** (embedded) provides servlet API — locked to Spring Boot version
3. **Jackson** (via spring-webmvc) handles JSON serialization for `/vets` endpoint
4. **HikariCP** (via spring-data-jpa) manages database connection pooling

## Upgrade Path Analysis

| Upgrade | Blockers | Effort |
|---------|----------|--------|
| Java 17 → 21 | Checkstyle 12.x requires JDK 17 minimum | Low |
| Font Awesome 4 → 6 | Icon class name changes in templates | Low |
| Remove JAXB | Need alternative for XML `/vets` endpoint (or drop XML) | Low |
| javax.cache → Spring Cache only | CacheConfiguration refactor | Low |

## Related Documents

- [Code Metrics](code-metrics.md)
- [Dependencies (Architecture)](../architecture/dependencies.md)
- [Outdated Components](../technical-debt/outdated-components.md)
