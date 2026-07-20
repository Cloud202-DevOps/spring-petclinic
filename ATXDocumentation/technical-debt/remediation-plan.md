# Remediation Plan

## Priority 1: High - Java Runtime Upgrade

### Upgrade Java 17 → Java 21

**Effort**: Moderate complexity  
**Risk**: Low (backwards-compatible LTS upgrade)

**Steps**:
1. Update `<java.version>17</java.version>` to `21` in `pom.xml`
2. Update `languageVersion = JavaLanguageVersion.of(17)` to `21` in `build.gradle`
3. Update Checkstyle to v13.x (removes JDK 21 minimum blocker)
4. Verify all dependencies are compatible with Java 21
5. Optionally adopt virtual threads for web server thread pool
6. Run full test suite to validate

**Benefits**:
- Access to virtual threads for better concurrency
- Pattern matching, record patterns, sequenced collections
- Unblock Checkstyle v13 upgrade
- Longer support runway (Java 21 LTS until Sep 2031)

## Priority 2: Medium - Outdated Dependencies

### Upgrade Font Awesome 4.7.0 → 6.x

**Effort**: Moderate complexity  
**Risk**: Medium (icon name changes required in templates)

**Steps**:
1. Update `webjars-font-awesome.version` property in `pom.xml`
2. Audit all Thymeleaf templates for `fa-*` icon class usage
3. Map old icon names to new Font Awesome 6 equivalents
4. Update CSS references if any custom icon styles exist
5. Visual regression test all pages

### Remove or Replace javax.cache:cache-api

**Effort**: Low complexity  
**Risk**: Low

**Steps**:
1. Evaluate if JSR-107 annotations are used (currently only Spring `@Cacheable` is used)
2. If only Spring Cache abstraction is needed, remove `javax.cache:cache-api` dependency
3. Update `CacheConfiguration.java` to use Spring Boot's native cache customizer
4. Verify caching still functions correctly

## Priority 3: Low - Architecture Improvements

### Add Spring Security

**Effort**: Significant complexity  
**Risk**: Low for basic setup

**Steps**:
1. Add `spring-boot-starter-security` dependency
2. Configure basic HTTP security with form login
3. Restrict Actuator endpoints to authenticated users
4. Add user/role management for owner operations

### Replace EAGER Fetching with LAZY + Entity Graphs

**Effort**: Moderate complexity  
**Risk**: Medium (may introduce LazyInitializationException if not careful)

**Steps**:
1. Change all `FetchType.EAGER` to `FetchType.LAZY`
2. Define `@EntityGraph` annotations on repository methods that need associations
3. Update controller/service code to ensure associations are fetched within transaction
4. Verify `spring.jpa.open-in-view=false` doesn't cause issues (already set correctly)

### Add Database Migration Tool (Flyway/Liquibase)

**Effort**: Moderate complexity  
**Risk**: Low

**Steps**:
1. Add `spring-boot-starter-data-flyway` or Liquibase dependency
2. Convert existing `schema.sql` to versioned migrations
3. Remove `spring.sql.init.*` properties
4. Maintain single migration set with database-specific syntax via Flyway's vendor suffix

### Replace LibSass with Dart Sass

**Effort**: Low complexity  
**Risk**: Low

**Steps**:
1. Replace `libsass-maven-plugin` with a Dart Sass build plugin
2. Verify SCSS compilation produces identical CSS output
3. Update CI/CD if SCSS compilation is part of the build

## Cross-References

- [Summary](summary.md)
- [Outdated Components](outdated-components.md)
- [Maintenance Burden](maintenance-burden.md)
- [Root Technical Debt Report](../technical-debt-report.md)
