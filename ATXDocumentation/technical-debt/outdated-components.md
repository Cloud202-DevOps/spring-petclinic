# Outdated Components Analysis

## Runtime and Language

| Component | Current Version | Latest Stable | EOL Status | Severity |
|-----------|----------------|---------------|------------|----------|
| Java (JDK) | 17 | 21 (LTS) | Supported until Sep 2029 | High |
| Spring Boot | 4.1.0 | 4.1.0 | Current | N/A |
| Spring Framework | 7.x (managed by Boot 4.1) | Current | Current | N/A |

### Java 17 Analysis
- Java 17 remains under LTS support but Java 21 offers:
  - Virtual threads (Project Loom) for improved concurrency
  - Pattern matching for switch expressions
  - Record patterns
  - Sequenced collections
  - String templates (preview)
- The project's `checkstyle.version=12.3.1` is pinned because v13 requires JDK 21

## Framework Dependencies

| Dependency | Current | Latest | Severity |
|------------|---------|--------|----------|
| Spring Boot | 4.1.0 | 4.1.0 (latest) | N/A |
| Hibernate (via Spring Data JPA) | Managed | Current | N/A |
| Thymeleaf | Managed | Current | N/A |

## Runtime Dependencies

| Dependency | Current | Latest | Severity |
|------------|---------|--------|----------|
| Bootstrap (WebJar) | 5.3.8 | 5.3.8 | N/A |
| Font Awesome (WebJar) | 4.7.0 | 6.7.x | Medium |
| webjars-locator-lite | 1.1.3 | Current | N/A |
| H2 Database | Managed | Current | N/A |
| MySQL Connector/J | Managed | Current | N/A |
| PostgreSQL Driver | Managed | Current | N/A |
| Caffeine | Managed | Current | N/A |

### Font Awesome 4.7.0 Analysis
- Font Awesome 4.x is a legacy version (last updated 2016)
- Version 5.x introduced SVG icons and new naming conventions
- Version 6.x is the current major version with redesigned icons
- Migration from 4.x to 6.x requires icon name changes (e.g., `fa-` prefix changes)

## Build/Development Dependencies

| Dependency | Current | Latest | Severity |
|------------|---------|--------|----------|
| Checkstyle | 12.3.1 | 13.x | Low (blocked by JDK 17) |
| JaCoCo | 0.8.15 | 0.8.15 | N/A |
| Spring Java Format | 0.0.47 | Current | N/A |
| maven-checkstyle-plugin | 3.6.0 | Current | N/A |

## API Namespace Concerns

| API | Status | Recommendation |
|-----|--------|----------------|
| javax.cache:cache-api (JSR-107) | Functional but legacy namespace | Consider relying solely on Spring Cache abstraction |
| jakarta.xml.bind-api | Current Jakarta namespace | N/A |
| jakarta.persistence | Current Jakarta namespace | N/A |
| jakarta.validation | Current Jakarta namespace | N/A |

## Cross-References

- [Summary](summary.md)
- [Remediation Plan](remediation-plan.md)
- [Root Technical Debt Report](../technical-debt-report.md)
