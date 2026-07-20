# Technical Debt - Outdated Components

## Runtime and Frameworks

### Java 17 (High)

| Attribute | Value |
|-----------|-------|
| Current Version | Java 17 |
| Recommended Version | Java 21 (LTS) |
| Severity | High |
| EOL Status | Premier Support until Sep 2026; Extended Support until Sep 2029 |

**Impact**: Missing virtual threads (Project Loom), pattern matching for switch, record patterns, sequenced collections, and other productivity/performance improvements.

**Upgrade Path**: Use `AWS/java-version-upgrade` transformation to upgrade from Java 17 to Java 21.

### Spring Boot 4.1.0 (Current - No Action)

Spring Boot 4.1.0 is the latest version. No upgrade needed.

## Dependencies

### javax.cache:cache-api (Medium)

| Attribute | Value |
|-----------|-------|
| Current | javax.cache:cache-api (JSR-107, javax namespace) |
| Recommended | jakarta.cache equivalent or direct Caffeine API |
| Severity | Medium |

**Impact**: Mixed javax/jakarta namespaces. The `javax.cache` package predates the Jakarta EE namespace migration. While still functional, it creates namespace inconsistency alongside `jakarta.persistence` and `jakarta.validation`.

### Font Awesome 4.7.0 (Medium)

| Attribute | Value |
|-----------|-------|
| Current Version | 4.7.0 |
| Latest Version | 6.x |
| Severity | Medium |

**Impact**: Missing modern icons, no SVG icons support, reduced accessibility features. Version 4.x uses font-based icons which have performance and accessibility limitations compared to SVG-based v6.

### WebJars Locator Lite 1.1.3 (Low)

| Attribute | Value |
|-----------|-------|
| Current Version | 1.1.3 |
| Severity | Low |

**Impact**: Functional, but should be periodically checked for updates.

## Build Tools

### Checkstyle 12.3.1 (Low)

| Attribute | Value |
|-----------|-------|
| Current Version | 12.3.1 |
| Latest Version | 13.x |
| Severity | Low |
| Blocker | Requires JDK 21+ (project uses JDK 17) |

**Impact**: Cannot upgrade without first upgrading to Java 21.

### LibSass Maven Plugin 0.3.4 (Low)

| Attribute | Value |
|-----------|-------|
| Current Version | 0.3.4 |
| Status | Deprecated |
| Severity | Low |

**Impact**: LibSass was deprecated in 2020. Dart Sass is the recommended replacement. However, this is only used in the optional `css` Maven profile.

### JaCoCo 0.8.15 (Current - No Action)

JaCoCo 0.8.15 is current. No upgrade needed.

## Docker Images

### MySQL 9.7 (Current - No Action)

MySQL 9.7 in docker-compose.yml is current.

### PostgreSQL 18.4 (Current - No Action)

PostgreSQL 18.4 in docker-compose.yml is current.

## Related Documentation

- [Summary](summary.md)
- [Remediation Plan](remediation-plan.md)
- [Technical Debt Report](../technical-debt-report.md)
