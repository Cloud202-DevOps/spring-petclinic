# Outdated Components

## Runtime and Language

| Component | Current Version | Latest Available | Status | Severity |
|-----------|----------------|-----------------|--------|----------|
| Java | 17 | 21 (LTS) | Supported | Low |
| Spring Boot | 4.1.0 | 4.1.0 | Current | None |
| Gradle plugin (dependency-management) | 1.1.7 | 1.1.7 | Current | None |
| GraalVM buildtools | 1.1.2 | 1.1.2 | Current | None |

## Production Dependencies

| Dependency | Current Version | Latest Available | Severity |
|-----------|----------------|-----------------|----------|
| spring-boot-starter-* | 4.1.0 (managed) | 4.1.0 | None |
| javax.cache:cache-api | managed | Current | None |
| jakarta.xml.bind-api | managed | Current | None |
| caffeine | managed | Current | None |
| h2 | managed | Current | None |
| mysql-connector-j | managed | Current | None |
| postgresql | managed | Current | None |
| webjars-locator-lite | 1.1.3 | Current | None |
| bootstrap | 5.3.8 | Current | None |
| **font-awesome** | **4.7.0** | **6.x** | **Low** |

## Build/Dev Dependencies

| Dependency | Current Version | Latest Available | Severity |
|-----------|----------------|-----------------|----------|
| checkstyle | 12.3.1 | 13.x (requires JDK 21) | Low |
| spring-javaformat | 0.0.47 | Current | None |
| nohttp-checkstyle | 0.0.11 | Current | None |
| jacoco | 0.8.15 | Current | None |
| libsass-maven-plugin | 0.3.4 | Unmaintained | Low |
| cyclonedx-maven-plugin | managed | Current | None |

## Deprecated APIs and Patterns

| Pattern | Location | Issue | Severity |
|---------|----------|-------|----------|
| JAXB annotations | `Vet.java`, `Vets.java` | `@XmlElement`, `@XmlRootElement` heavyweight for simple JSON | Low |
| `javax.cache` API | `CacheConfiguration.java` | Legacy JSR-107; Spring Cache abstraction preferred | Low |

## Analysis Details

### Java 17 vs 21
- Java 17 reaches end of Premier Support in September 2026
- Java 21 offers: virtual threads, record patterns, sequenced collections, pattern matching in switch
- Spring Boot 4.x fully supports Java 21
- **Note**: Checkstyle 13.x requires JDK 21, so upgrading Java would unlock the latest Checkstyle

### Font Awesome 4.7.0
- Font Awesome 4.x reached end-of-life; version 5/6 introduced different icon naming conventions
- Migration requires updating icon class names in templates (e.g., `fa fa-*` → `fa-solid fa-*`)
- No security impact; purely cosmetic/maintenance concern

### libsass-maven-plugin 0.3.4
- LibSass itself is deprecated in favor of Dart Sass
- Only used in the optional `css` Maven profile for SCSS compilation
- Not used during normal builds

## Cross-References

- [Summary](summary.md)
- [Remediation Plan](remediation-plan.md)
- [Dependency Analysis](../analysis/dependency-analysis.md)
