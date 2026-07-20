# Maintenance Burden

## Areas Requiring Attention

### 1. Multi-Database Schema Maintenance (Low Burden)

**Issue**: Three separate SQL schema definitions (H2, MySQL, PostgreSQL) must be kept in sync manually.

- **Files**: `db/h2/schema.sql`, `db/mysql/schema.sql`, `db/postgres/schema.sql`
- **Risk**: Schema drift between database variants
- **Current mitigation**: Same logical structure, different SQL dialects
- **Suggested improvement**: Consider Flyway/Liquibase for unified schema management

### 2. Internationalization Sync (Low Burden)

**Issue**: 9 message property files must stay synchronized when adding new messages.

- **Files**: `messages/messages.properties` + 8 locale variants
- **Risk**: Missing translations in some locales
- **Current mitigation**: `I18nPropertiesSyncTest` enforces sync in test suite
- **Assessment**: Well-managed with automated test enforcement

### 3. Dual Build System (Low Burden)

**Issue**: Both Maven (`pom.xml`) and Gradle (`build.gradle`) configurations maintained.

- **Risk**: Dependency version drift between the two build files
- **Current state**: Both specify same versions; no automated sync check
- **Suggested improvement**: Choose one build system or add CI check for consistency

### 4. Eager Fetching Strategy (Low Burden)

**Issue**: All `@OneToMany` and `@ManyToMany` relationships use `FetchType.EAGER`.

- **Affected entities**: `Owner.pets`, `Pet.visits`, `Vet.specialties`
- **Risk**: Performance degradation with large datasets
- **Current mitigation**: Small dataset (sample data), `spring.jpa.open-in-view=false`
- **Suggested improvement**: Switch to lazy fetching with explicit join fetches where needed

### 5. Mixed Validation Logic (Low Burden)

**Issue**: Validation logic spread across three mechanisms.

- Bean Validation annotations on entities (`@NotBlank`, `@Pattern`, `@Size`)
- Custom `PetValidator` class implementing `Validator`
- Manual validation in controller methods (duplicate name, future date checks)

- **Risk**: Inconsistent validation behavior, harder to understand all rules
- **Suggested improvement**: Consolidate into Bean Validation custom constraints

### 6. Template Maintenance (Low Burden)

**Issue**: Thymeleaf templates use hardcoded navigation structure.

- **File**: `fragments/layout.html`
- **Risk**: Adding new pages requires manual navigation updates
- **Assessment**: Acceptable for current application size

## Maintenance Hotspot Analysis

| Component | Change Frequency Risk | Complexity | Maintenance Level |
|-----------|----------------------|------------|-------------------|
| SQL Schemas (3 variants) | Low | Low | Low |
| i18n Properties (9 files) | Low | Low | Low (test-enforced) |
| Dual Build Files | Low | Medium | Low |
| Entity Relationships | Low | Low | Low |
| Controller Validation | Low | Medium | Low |

## Cross-References

- [Summary](summary.md)
- [Outdated Components](outdated-components.md)
- [Remediation Plan](remediation-plan.md)
- [Complexity Analysis](../analysis/complexity-analysis.md)
