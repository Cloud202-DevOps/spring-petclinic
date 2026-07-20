# Technical Debt Report

## 🎯 AWS Transformation Recommendation

### **RECOMMENDED TRANSFORMATIONS: AWS/java-version-upgrade**

This Spring Boot 4.1.0 application runs on Java 17, which while still supported, is not the latest LTS. Upgrading to Java 21 (the current LTS) would provide access to virtual threads, pattern matching, record patterns, and other modern language features that improve performance and developer productivity. The `AWS/java-version-upgrade` transformation can handle the JDK version bump along with comprehensive dependency modernization.

---

## Executive Summary

The Spring PetClinic application is a well-structured Spring Boot 4.1.0 demo application running on Java 17. While the core framework is current, there are several areas of technical debt primarily related to:

1. **Java runtime version** — Java 17 is supported but not the latest LTS (Java 21)
2. **Legacy API usage** — `javax.cache` (pre-Jakarta namespace) still in use alongside Jakarta APIs
3. **Security gaps** — No authentication/authorization; actuator endpoints fully exposed
4. **Architectural simplicity** — Eager fetch strategies and entity-as-DTO pattern create scaling limitations

## Technical Debt Summary by Severity

### High Severity
| Issue | Category | Details |
|-------|----------|---------|
| Java 17 approaching end of active development | Runtime | Java 21 is the current LTS; Java 17 loses Premier Support in Sep 2026 |
| No security layer | Architecture | All endpoints publicly accessible |
| Actuator fully exposed | Security | `management.endpoints.web.exposure.include=*` without authentication |

### Medium Severity
| Issue | Category | Details |
|-------|----------|---------|
| `javax.cache:cache-api` (JSR-107) | Dependency | Pre-Jakarta namespace; should migrate to `jakarta.cache` |
| Font Awesome 4.7.0 | Dependency | Significantly outdated (current: 6.x) |
| Eager fetch on all collections | Architecture | `FetchType.EAGER` on Owner→Pets, Pet→Visits, Vet→Specialties |
| `spring.jpa.open-in-view=false` without DTOs | Architecture | Requires careful data loading without DTO projection |

### Low Severity
| Issue | Category | Details |
|-------|----------|---------|
| Checkstyle 12.3.1 | Build tooling | Pinned to v12 due to JDK 21 requirement for v13 |
| libsass 0.3.4 (CSS profile) | Build tooling | LibSass is deprecated; Dart Sass is recommended |
| No separate service layer | Architecture | Controllers directly access repositories |

## Navigation

- [Detailed Technical Debt Summary](technical-debt/summary.md)
- [Outdated Components](technical-debt/outdated-components.md)
- [Maintenance Burden](technical-debt/maintenance-burden.md)
- [Remediation Plan](technical-debt/remediation-plan.md)
- [Architecture Analysis](architecture/system-overview.md)
- [Dependency Analysis](analysis/dependency-analysis.md)
