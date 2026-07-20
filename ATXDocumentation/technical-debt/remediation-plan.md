# Remediation Plan

## Prioritized Action Items

### Priority 1: Java 21 Upgrade (Low Severity)

**Effort**: Low complexity
**Impact**: Access to virtual threads, latest language features, Checkstyle 13.x compatibility

**Steps**:
1. Update `java.version` property in `pom.xml` from 17 to 21
2. Update `JavaLanguageVersion.of(17)` in `build.gradle` to 21
3. Update Checkstyle from 12.3.1 to 13.x (removes JDK 21 comment)
4. Verify GraalVM native image compatibility
5. Run full test suite

**Risk**: Low — Spring Boot 4.1.0 fully supports Java 21

---

### Priority 2: Remove JAXB/XML Dependency (Low Severity)

**Effort**: Low complexity
**Impact**: Reduces dependency footprint, simplifies code

**Steps**:
1. Remove `jakarta.xml.bind-api` from `pom.xml` and `build.gradle`
2. Remove `@XmlElement` and `@XmlRootElement` annotations from `Vet.java` and `Vets.java`
3. Ensure `/vets` JSON endpoint still works (Jackson handles it without JAXB)
4. Remove `PetClinicRuntimeHints` JAXB-related hints if present

**Risk**: Low — JSON serialization via Jackson doesn't require JAXB

---

### Priority 3: Font Awesome Upgrade (Low Severity)

**Effort**: Medium complexity
**Impact**: Modern icons, continued maintenance support

**Steps**:
1. Update `webjars-font-awesome.version` from 4.7.0 to 6.x
2. Update icon class names in all HTML templates (`fa fa-*` → `fa-solid fa-*` / `fa-regular fa-*`)
3. Update CSS/SCSS imports if needed
4. Visual regression testing

**Risk**: Low — cosmetic changes only, may require icon name mapping

---

### Priority 4: Adopt Lazy Fetching (Low Severity)

**Effort**: Medium complexity
**Impact**: Better performance characteristics at scale

**Steps**:
1. Change `FetchType.EAGER` to `FetchType.LAZY` on `Owner.pets`, `Pet.visits`, `Vet.specialties`
2. Add `@EntityGraph` or JPQL join fetch queries where collections are needed
3. Update controller/repository methods to fetch associations explicitly
4. Run integration tests to verify no LazyInitializationException

**Risk**: Medium — requires careful testing of all data access paths

---

### Priority 5: Consolidate to Single Build System (Low Severity)

**Effort**: Low complexity
**Impact**: Reduced maintenance overhead

**Steps**:
1. Choose primary build system (Gradle recommended for Spring Boot ecosystem)
2. Remove the other build file (or mark as community-contributed)
3. Update CI/CD pipelines accordingly
4. Update documentation (README)

**Risk**: Low — community project may prefer keeping both

---

### Priority 6: Replace libsass with Dart Sass (Low Severity)

**Effort**: Low complexity
**Impact**: Maintained SCSS compiler

**Steps**:
1. Replace `libsass-maven-plugin` with a Dart Sass alternative (e.g., `sass-maven-plugin`)
2. Verify SCSS compilation produces identical CSS output
3. Only affects optional `css` Maven profile

**Risk**: Low — only affects CSS compilation workflow

---

## Summary Timeline

All items are **Low severity** with no urgent remediation required. Items can be addressed opportunistically during regular maintenance cycles.

## Cross-References

- [Summary](summary.md)
- [Outdated Components](outdated-components.md)
- [Maintenance Burden](maintenance-burden.md)
