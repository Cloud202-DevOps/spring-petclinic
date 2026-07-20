# Remediation Plan

## Priority 1: High Impact (Severity: Medium)

### 1.1 Upgrade Java 17 to Java 21

**Rationale**: Java 21 is the current LTS with virtual threads, which significantly improves web application throughput without code changes when using Spring Boot 4.x.

**Steps**:
1. Run `AWS/java-version-upgrade` transformation targeting Java 21
2. Update `java.version` property in `pom.xml` from `17` to `21`
3. Update `JavaLanguageVersion.of(17)` in `build.gradle` to `21`
4. Upgrade Checkstyle to 13.x (now compatible with JDK 21)
5. Enable virtual threads: `spring.threads.virtual.enabled=true`
6. Verify all tests pass
7. Update GraalVM native image configuration if needed

**Blocked By**: Nothing
**Enables**: Checkstyle 13.x upgrade, virtual threads, pattern matching adoption

### 1.2 Secure Actuator Endpoints

**Rationale**: Exposing all actuator endpoints without authentication is a security vulnerability.

**Steps**:
1. Add `spring-boot-starter-security` dependency
2. Configure actuator endpoint exposure to minimum required set
3. Add authentication for sensitive endpoints
4. Create separate application profiles for dev vs production

**Files to modify**: `pom.xml`, `build.gradle`, `application.properties`, new `application-prod.properties`

## Priority 2: Medium Impact (Severity: Medium)

### 2.1 Resolve javax.cache Namespace

**Rationale**: Namespace inconsistency between `javax.cache` and `jakarta.*` in a Spring Boot 4.x project.

**Steps**:
1. Review if `javax.cache:cache-api` can be replaced with Spring Cache abstraction alone
2. If JCache API is still needed, ensure the implementation (Caffeine via JCache) handles the namespace correctly
3. Consider switching to direct Caffeine cache configuration without JCache layer

**Files to modify**: `CacheConfiguration.java`, `pom.xml`, `build.gradle`

### 2.2 Add Service Layer

**Rationale**: Controllers directly accessing repositories violates separation of concerns and makes testing more complex.

**Steps**:
1. Create `OwnerService`, `PetService`, `VetService` classes
2. Move business logic from controllers and entities into service classes
3. Update controllers to delegate to services
4. Update tests to mock service layer

**New files**: `OwnerService.java`, `VetService.java`

## Priority 3: Low Impact (Severity: Low)

### 3.1 Upgrade Font Awesome to 6.x

**Steps**:
1. Update `webjars-font-awesome.version` from `4.7.0` to latest 6.x
2. Update icon class references in templates (FA 6 uses different prefix classes)
3. Verify all icons render correctly

### 3.2 Remove JAXB Dependency (Optional)

**Steps**:
1. Remove `@XmlElement` and `@XmlRootElement` annotations from `Vet.java` and `Vets.java`
2. Remove `jakarta.xml.bind:jakarta.xml.bind-api` dependency
3. Ensure `/vets` endpoint returns JSON only (or add explicit JSON serialization)

### 3.3 Consolidate Build System

**Steps**:
1. Choose either Maven or Gradle as the primary build system
2. Remove the other build configuration
3. Update CI/CD pipelines and documentation accordingly

### 3.4 Optimize Fetch Strategies

**Steps**:
1. Change `Owner.pets` to `FetchType.LAZY` with `@EntityGraph` for specific queries
2. Change `Pet.visits` to `FetchType.LAZY`
3. Add `JOIN FETCH` queries in repositories where eager loading is needed
4. Test pagination performance with large datasets

## Implementation Order

```
Phase 1: Java 21 Upgrade → Checkstyle 13.x
Phase 2: Security (Actuator + Auth)
Phase 3: Cache namespace + Service layer
Phase 4: UI dependencies + Fetch optimization
```

## Related Documents

- [Summary](summary.md)
- [Outdated Components](outdated-components.md)
- [Maintenance Burden](maintenance-burden.md)
- [Root Technical Debt Report](../technical-debt-report.md)
