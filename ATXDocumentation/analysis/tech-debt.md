# Analysis - Tech Debt

## Comprehensive Technical Debt Assessment

### Category 1: Runtime and Language Version (High)

| Item | Current | Target | Severity | Notes |
|------|---------|--------|----------|-------|
| Java Version | 17 | 21 (LTS) | High | Missing virtual threads, pattern matching, record patterns |

Java 17 Premier Support ends September 2026. While still actively supported, Java 21 provides substantial productivity and performance benefits.

### Category 2: Outdated Dependencies (Medium)

| Item | Current | Latest | Severity | Impact |
|------|---------|--------|----------|--------|
| javax.cache:cache-api | javax namespace | jakarta namespace | Medium | Namespace inconsistency |
| Font Awesome | 4.7.0 | 6.x | Medium | Missing modern icons, no SVG support |
| WebJars Locator Lite | 1.1.3 | needs verification | Low | May have newer versions |

### Category 3: Build Tooling (Low)

| Item | Current | Issue | Severity |
|------|---------|-------|----------|
| Checkstyle | 12.3.1 | Cannot upgrade to 13 without JDK 21 | Low |
| LibSass Maven Plugin | 0.3.4 | LibSass deprecated since 2020 | Low |
| Dual build systems | Maven + Gradle | Maintenance overhead | Low |

### Category 4: Architectural Debt (Medium)

| Item | Description | Severity | Impact |
|------|-------------|----------|--------|
| Eager fetching | All collections EAGER | Medium | Performance at scale |
| No DTOs | Entities exposed to views | Medium | Coupling |
| No service layer | Controllers → Repositories | Medium | Business logic in controllers |
| JAXB for JSON | XML annotations for JSON serialization | Low | Unnecessary dependency |

### Category 5: Security Debt (High)

| Item | Description | Severity |
|------|-------------|----------|
| No authentication | All endpoints public | High |
| Actuator exposed | All endpoints without auth | High |
| No CSRF | No Spring Security = no CSRF | High |
| Default credentials | petclinic/petclinic in config | Medium |

## Debt Accumulation Risk

The current debt level is manageable for a demo/sample application. However, if this were to be used as a foundation for a production application, the security and architectural debts would need immediate attention.

## Recommended Priority Order

1. Security: Add Spring Security + restrict actuator
2. Runtime: Upgrade Java 17 → 21
3. Dependencies: Migrate javax.cache, update Font Awesome
4. Architecture: Add DTOs, fix eager fetch
5. Build: Consolidate to single build system

## Related Documentation

- [Technical Debt Report](../technical-debt-report.md)
- [Technical Debt Summary](../technical-debt/summary.md)
- [Remediation Plan](../technical-debt/remediation-plan.md)
- [Security Patterns](security-patterns.md)
