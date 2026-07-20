# Outdated Components Analysis

## Runtime and Language

| Component | Current Version | Latest Stable | Status | Severity |
|-----------|----------------|---------------|--------|----------|
| Java (JDK) | 17 | 21 (LTS) | Supported but not latest LTS | Medium |
| Spring Boot | 4.1.0 | 4.1.x | Current | Low |
| Gradle | Uses wrapper | N/A | Current | Low |
| Maven | Uses wrapper | N/A | Current | Low |

### Java 17 Assessment

Java 17 remains under LTS support but Java 21 (released Sep 2023) is the newer LTS with significant features:
- **Virtual Threads (JEP 444)**: Critical for improving throughput in I/O-bound applications like this web app
- **Pattern Matching for switch (JEP 441)**: Cleaner conditional logic
- **Record Patterns (JEP 440)**: Enhanced data extraction
- **Sequenced Collections (JEP 431)**: Better collection APIs
- **String Templates (Preview)**: Improved string handling

## Dependencies Analysis

### Production Dependencies

| Dependency | Current | Latest | Severity | Notes |
|-----------|---------|--------|----------|-------|
| `javax.cache:cache-api` | Managed by BOM | N/A | Medium | Uses `javax.*` namespace; should use Jakarta-compatible caching |
| `jakarta.xml.bind:jakarta.xml.bind-api` | Managed by BOM | N/A | Low | Only used for `@XmlElement`/`@XmlRootElement` on Vet/Vets classes |
| `webjars-locator-lite` | 1.1.3 | Check latest | Low | WebJars locator utility |
| `bootstrap` (webjars) | 5.3.8 | 5.3.x | Low | Current within major |
| `font-awesome` (webjars) | 4.7.0 | 6.x | Low | Major version behind; 4.x is legacy |

### Build/Dev Dependencies

| Dependency | Current | Latest | Severity | Notes |
|-----------|---------|--------|----------|-------|
| `checkstyle` | 12.3.1 | 13.x (requires JDK 21) | Low | Pinned to 12.x due to JDK 17 requirement |
| `spring-javaformat` | 0.0.47 | Check latest | Low | Code formatting plugin |
| `nohttp-checkstyle` | 0.0.11 | Check latest | Low | HTTP usage checker |
| `jacoco` | 0.8.15 | Current | Low | Code coverage |
| `GraalVM native-maven-plugin` | N/A | Current | Low | Native image support |

### Container Images (docker-compose.yml)

| Image | Current | Notes | Severity |
|-------|---------|-------|----------|
| `mysql` | 9.7 | Recent version | Low |
| `postgres` | 18.4 | Recent version | Low |

## Legacy API Usage

### javax.cache (JCache API)

**Location**: `src/main/java/.../system/CacheConfiguration.java`

The application imports from `javax.cache.configuration.MutableConfiguration` — this is the JCache 1.1 API which uses the legacy `javax` namespace. While it still works at runtime (Spring Boot manages this), it represents a namespace inconsistency in a project that otherwise uses `jakarta.*` throughout.

### JAXB Annotations

**Locations**: `Vet.java`, `Vets.java`

Uses `jakarta.xml.bind.annotation.XmlElement` and `@XmlRootElement` for XML serialization of the vet list endpoint (`/vets`). This is a lightweight usage but adds a dependency on JAXB runtime for a single endpoint.

## Recommendations

1. **Java 21 Upgrade** (Medium Priority): Use `AWS/java-version-upgrade` transformation to automate
2. **Font Awesome 6.x** (Low Priority): Upgrade from 4.7.0 to 6.x for newer icons and better accessibility
3. **Remove JAXB dependency** (Low Priority): Replace XML serialization with JSON-only for the `/vets` endpoint, or keep if XML output is required
4. **Checkstyle 13.x** (Low Priority): Blocked until Java 21 upgrade is completed

## Related Documents

- [Summary](summary.md)
- [Remediation Plan](remediation-plan.md)
- [Root Technical Debt Report](../technical-debt-report.md)
