# Technical Debt Report - Spring PetClinic

## 🎯 AWS Transformation Recommendation

### **RECOMMENDED TRANSFORMATIONS: AWS/java-version-upgrade**

This Spring Boot 4.1.0 application targets Java 17, which while still under LTS support, would benefit from upgrading to Java 21 to leverage virtual threads, pattern matching, record patterns, and sequenced collections. The `AWS/java-version-upgrade` transformation can automate this upgrade, improving performance and code expressiveness while maintaining full compatibility with Spring Boot 4.1.

---

## Executive Summary

The Spring PetClinic application is a well-structured Spring Boot 4.1.0 web application using Java 17, JPA with Hibernate, Thymeleaf templating, and multi-database support (H2, MySQL, PostgreSQL). The codebase is relatively healthy with modern framework versions, but has several areas of technical debt that warrant attention.

**Overall Technical Debt Level: Low-Medium**

---

## Critical Findings (Prioritized)

### 1. Runtime and Framework Currency (Severity: Medium)

| Component | Current | Recommended | Risk |
|-----------|---------|-------------|------|
| Java | 17 | 21 (LTS) | Medium |
| Spring Boot | 4.1.0 | Current (latest) | Low |

- **Java 17**: While still under LTS support, Java 21 offers virtual threads (Project Loom), pattern matching enhancements, record patterns, and sequenced collections that would improve the application.
- **Spring Boot 4.1.0**: The project is on the latest major version, which is positive.

### 2. Outdated/Legacy Dependencies (Severity: Medium)

| Dependency | Issue | Risk |
|-----------|-------|------|
| `javax.cache:cache-api` | Uses `javax.cache` namespace (legacy) alongside Jakarta EE | Medium |
| `jakarta.xml.bind:jakarta.xml.bind-api` | JAXB used only for XML annotations in Vet/Vets classes | Low |
| `font-awesome 4.7.0` | Major version behind (current is 6.x) | Low |
| `webjars-locator-lite 1.1.3` | Minor consideration | Low |

### 3. Architectural and Code Quality Issues (Severity: Low)

| Issue | Location | Impact |
|-------|----------|--------|
| `spring.jpa.open-in-view=false` set but FetchType.EAGER used extensively | Owner.java, Pet.java, Vet.java | Performance concern with large datasets |
| No service layer separation | Controllers directly use repositories | Testability and separation of concerns |
| `management.endpoints.web.exposure.include=*` | application.properties | Security risk if deployed without profile separation |
| CrashController intentionally throws RuntimeException | system/CrashController.java | Should be behind a dev profile |
| Mixed use of `javax.cache` and `jakarta.*` namespaces | CacheConfiguration.java | Namespace inconsistency |

---

## Technical Debt Categories

### Performance Optimization Opportunities

1. **EAGER fetching strategy**: `Owner.pets` and `Pet.visits` use `FetchType.EAGER`, which loads all associated entities immediately. For owners with many pets and visits, this creates N+1 query patterns.
2. **VetRepository caching**: The `@Cacheable("vets")` annotation caches all vet queries, but there's no cache eviction strategy defined.
3. **No connection pooling configuration**: The application relies on default connection pool settings without explicit tuning.

### Security Considerations

1. **Actuator endpoints fully exposed**: `management.endpoints.web.exposure.include=*` exposes all actuator endpoints, including potentially sensitive ones like `/env`, `/configprops`, `/heapdump`.
2. **No authentication/authorization**: The application has no security layer configured.
3. **Input validation present but incomplete**: While `@Valid` annotations are used, the `WebDataBinder.setDisallowedFields` approach for ID protection is a workaround rather than proper security.

### Test Coverage Gaps

1. **No integration tests for PostgreSQL profile**: While MySQL integration tests exist, PostgreSQL integration testing relies only on Testcontainers setup without dedicated test cases.
2. **No performance/load testing integration**: JMeter test plan exists but isn't integrated into the build pipeline.
3. **Missing negative test cases**: Edge cases like concurrent modifications, large datasets, and boundary conditions are not covered.

---

## Navigation

- [Detailed Technical Debt Summary](technical-debt/summary.md)
- [Outdated Components Analysis](technical-debt/outdated-components.md)
- [Maintenance Burden Assessment](technical-debt/maintenance-burden.md)
- [Remediation Plan](technical-debt/remediation-plan.md)
- [Architecture Overview](architecture/system-overview.md)
- [Project Overview](project-overview.md)
