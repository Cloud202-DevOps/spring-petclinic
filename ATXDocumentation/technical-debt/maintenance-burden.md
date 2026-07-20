# Technical Debt - Maintenance Burden

## Areas Requiring Significant Maintenance Attention

### 1. Dual Build System Maintenance (Medium)

**Affected Files**: `pom.xml`, `build.gradle`, `settings.gradle`

Both Maven and Gradle build configurations must be kept in sync. Every dependency addition, version bump, or plugin change must be applied to both files. This doubles the maintenance effort for build changes.

**Current Impact**:
- Dependency versions specified in both files
- Plugin configurations duplicated
- Profile/task configurations differ slightly between the two

### 2. Database Schema Maintenance (Medium)

**Affected Files**: `db/h2/schema.sql`, `db/h2/data.sql`, `db/mysql/schema.sql`, `db/mysql/data.sql`, `db/postgres/schema.sql`, `db/postgres/data.sql`

Three separate SQL dialect-specific schema and data files must be kept in sync. Any entity model change requires updating 6 files.

**Current Tables**: vets, specialties, vet_specialties, types, owners, pets, visits

### 3. Eager Fetch Strategy (Medium)

**Affected Classes**: `Owner.java`, `Pet.java`, `Vet.java`

All entity relationships use `FetchType.EAGER`:
- `Owner.pets` — loads all pets whenever an owner is loaded
- `Pet.visits` — loads all visits whenever a pet is loaded
- `Vet.specialties` — loads all specialties whenever a vet is loaded

With `spring.jpa.open-in-view=false`, this requires loading complete object graphs upfront. As data grows, query performance degrades.

### 4. Custom Validator vs Bean Validation (Low)

**Affected Classes**: `PetValidator.java`, `PetController.java`

`PetValidator` implements `org.springframework.validation.Validator` rather than using Jakarta Bean Validation annotations on the `Pet` entity. This requires:
- Manual `WebDataBinder` configuration in `PetController`
- Separate validation logic outside the entity
- Two validation mechanisms in the same project (Bean Validation for Owner, custom for Pet)

### 5. XML Binding for JSON (Low)

**Affected Classes**: `Vet.java`, `Vets.java`

JAXB annotations (`@XmlElement`, `@XmlRootElement`) are used on `Vet` and `Vets` for JSON serialization. This adds the `jakarta.xml.bind-api` dependency for what could be achieved with Jackson annotations alone.

### 6. Template Fragment Management (Low)

**Affected Files**: `templates/fragments/layout.html`, `inputField.html`, `selectField.html`

Thymeleaf fragments provide reusable UI components but require manual maintenance when changing the Bootstrap version or layout structure.

## Maintenance Effort by Area

| Area | Frequency of Change | Effort per Change | Risk |
|------|---------------------|-------------------|------|
| Dual build system | Every dependency update | Medium | Medium - version drift |
| Database schemas | Every entity change | High | High - data integrity |
| Eager fetch tuning | Growth/performance issues | Medium | Medium - runtime impact |
| Custom validator | Pet model changes | Low | Low - well-isolated |
| XML binding | Rarely | Low | Low - stable |

## Related Documentation

- [Summary](summary.md)
- [Outdated Components](outdated-components.md)
- [Remediation Plan](remediation-plan.md)
