# Technical Debt - Summary

## Overview

This document provides a comprehensive summary of all technical debt identified in the Spring PetClinic application through static code analysis.

## Debt Categories

### 1. Runtime and Language (High)
- **Java 17**: While currently in LTS support, Java 21 offers significant improvements (virtual threads, pattern matching, record patterns, sequenced collections). Premier Support ends September 2026.
- **No migration blockers**: The codebase uses no Java 17-deprecated APIs that would prevent upgrading.

### 2. Dependency Debt (Medium)
- **`javax.cache:cache-api`**: Uses pre-Jakarta namespace (`javax.cache`) alongside Jakarta APIs (`jakarta.persistence`, `jakarta.validation`). Mixed namespace creates confusion.
- **Font Awesome 4.7.0**: Major version behind current (6.x). Missing modern icons and accessibility improvements.
- **WebJars Locator Lite 1.1.3**: Explicit version pin; should verify compatibility with newer releases.

### 3. Security Debt (High)
- **No authentication**: Zero access control on any endpoint
- **No authorization**: No role-based access
- **Actuator exposed**: All actuator endpoints (including env, configprops, heapdump) accessible without authentication
- **No CSRF protection evident**: While Spring Security provides this by default, no Security is configured

### 4. Architectural Debt (Medium)
- **Eager fetching**: All entity relationships use `FetchType.EAGER`, causing unnecessary data loading
- **No DTO layer**: JPA entities directly exposed to view layer
- **No service layer**: Controllers directly call repositories (appropriate for demo, problematic if complexity grows)
- **Entity ID management**: Mix of `setId()` calls and JPA generation

### 5. Build Tooling Debt (Low)
- **Dual build systems**: Both Maven (`pom.xml`) and Gradle (`build.gradle`) maintained — maintenance overhead
- **LibSass deprecated**: CSS profile uses `libsass-maven-plugin` (LibSass has been deprecated since 2020)
- **Checkstyle pinned**: Version 12.3.1 pinned due to JDK 21 requirement for v13

## Total Debt Items: 14

| Severity | Count |
|----------|-------|
| High | 4 |
| Medium | 5 |
| Low | 5 |

## Related Documentation

- [Technical Debt Report](../technical-debt-report.md)
- [Outdated Components](outdated-components.md)
- [Remediation Plan](remediation-plan.md)
