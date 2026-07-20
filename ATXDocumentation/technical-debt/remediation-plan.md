# Technical Debt - Remediation Plan

## Priority 1: High Severity (Immediate Attention)

### 1.1 Upgrade Java 17 to Java 21

**Severity**: High  
**Effort**: Medium  
**Approach**: Use `AWS/java-version-upgrade` transformation

**Steps**:
1. Update `java.version` property in `pom.xml` from 17 to 21
2. Update `JavaLanguageVersion.of(17)` in `build.gradle` to 21
3. Update Checkstyle to v13 (which requires JDK 21)
4. Leverage new language features (virtual threads, record patterns) where beneficial
5. Run full test suite to verify compatibility

**Benefits**: Virtual threads for improved concurrency, pattern matching, record patterns, sequenced collections, better performance.

### 1.2 Add Security Layer

**Severity**: High  
**Effort**: High  
**Approach**: Add Spring Security with form-based authentication

**Steps**:
1. Add `spring-boot-starter-security` dependency
2. Configure basic authentication for actuator endpoints
3. Add CSRF protection (enabled by default with Spring Security)
4. Secure sensitive actuator endpoints (env, heapdump, configprops)
5. Consider role-based access for owner/vet management

### 1.3 Restrict Actuator Exposure

**Severity**: High  
**Effort**: Low  
**Approach**: Limit exposed endpoints

**Steps**:
1. Change `management.endpoints.web.exposure.include=*` to specific endpoints: `health,info,metrics`
2. Add authentication requirement for remaining endpoints
3. Consider separate management port

## Priority 2: Medium Severity

### 2.1 Migrate javax.cache to Jakarta/Direct Caffeine API

**Severity**: Medium  
**Effort**: Low  

**Steps**:
1. Replace `javax.cache:cache-api` with direct Spring Cache + Caffeine configuration
2. Remove JCache `MutableConfiguration` in favor of Spring `@Cacheable` with Caffeine properties
3. Update `CacheConfiguration.java`

### 2.2 Upgrade Font Awesome to 6.x

**Severity**: Medium  
**Effort**: Medium  

**Steps**:
1. Update WebJars dependency from `font-awesome:4.7.0` to `font-awesome:6.x`
2. Update icon class names in templates (v4 `fa fa-*` → v6 `fa-solid fa-*`)
3. Test all pages for icon rendering

### 2.3 Replace Eager Fetch with Lazy + Entity Graphs

**Severity**: Medium  
**Effort**: Medium  

**Steps**:
1. Change `FetchType.EAGER` to `FetchType.LAZY` on all collections
2. Add `@EntityGraph` annotations on repository methods where full loading is needed
3. Add DTO projections for list views
4. Verify all views still load correctly

## Priority 3: Low Severity

### 3.1 Consolidate to Single Build System

**Effort**: Low  
**Recommendation**: Choose one (Gradle is more modern, Maven is more widely supported). Remove the other.

### 3.2 Replace LibSass with Dart Sass

**Effort**: Low  
**Recommendation**: Replace `libsass-maven-plugin` with a Dart Sass-based alternative in the CSS profile.

### 3.3 Unify Validation Approach

**Effort**: Low  
**Recommendation**: Migrate `PetValidator` to use Jakarta Bean Validation annotations on the `Pet` entity.

### 3.4 Replace JAXB with Jackson for JSON

**Effort**: Low  
**Recommendation**: Replace `@XmlElement`/`@XmlRootElement` on `Vet`/`Vets` with `@JsonProperty` annotations. Remove `jakarta.xml.bind-api` dependency.

## Implementation Order

```
Phase 1 (High Priority):
  1.3 Restrict Actuator → 1.2 Add Security → 1.1 Upgrade Java 21

Phase 2 (Medium Priority):
  2.1 javax.cache migration → 2.2 Font Awesome upgrade → 2.3 Fetch strategy

Phase 3 (Low Priority):
  3.1 Single build system → 3.2 Dart Sass → 3.3 Validation → 3.4 JAXB removal
```

## Related Documentation

- [Summary](summary.md)
- [Outdated Components](outdated-components.md)
- [Maintenance Burden](maintenance-burden.md)
- [Technical Debt Report](../technical-debt-report.md)
