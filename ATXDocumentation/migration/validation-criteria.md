# Migration - Validation Criteria

## Success Criteria for Migration

### Build Validation

- [ ] Application compiles without errors (Maven or Gradle)
- [ ] All existing unit tests pass
- [ ] All integration tests pass (H2, MySQL via Testcontainers)
- [ ] No new compiler warnings introduced
- [ ] Checkstyle/formatting checks pass

### Runtime Validation

- [ ] Application starts successfully with default (H2) profile
- [ ] Application starts with MySQL profile (docker-compose)
- [ ] Application starts with PostgreSQL profile (docker-compose)
- [ ] Actuator health endpoint returns UP status

### Functional Validation

- [ ] GET `/` returns welcome page (HTTP 200)
- [ ] GET `/owners/find` displays search form
- [ ] GET `/owners?lastName=` returns paginated owner list
- [ ] POST `/owners/new` creates owner and redirects
- [ ] GET `/owners/{id}` displays owner with pets and visits
- [ ] POST `/owners/{id}/edit` updates owner
- [ ] GET `/owners/{id}/pets/new` displays pet form
- [ ] POST `/owners/{id}/pets/new` creates pet
- [ ] GET `/owners/{id}/pets/{petId}/edit` displays pet edit form
- [ ] POST `/owners/{id}/pets/{petId}/edit` updates pet
- [ ] GET `/owners/{id}/pets/{petId}/visits/new` displays visit form
- [ ] POST `/owners/{id}/pets/{petId}/visits/new` creates visit
- [ ] GET `/vets.html` displays paginated vet list
- [ ] GET `/vets` returns JSON response with all vets
- [ ] GET `/oups` triggers error page

### Data Validation

- [ ] Database schema initializes correctly (DDL scripts run)
- [ ] Seed data loads correctly (DML scripts run)
- [ ] All 7 tables created: vets, specialties, vet_specialties, types, owners, pets, visits
- [ ] Foreign key relationships enforced
- [ ] Indexes created on search columns

### Performance Validation

- [ ] Vet data is cached after first request (verify via actuator/metrics)
- [ ] Page load times comparable to pre-migration baseline
- [ ] No N+1 query regressions (monitor Hibernate query count)

### Native Image Validation (if applicable)

- [ ] GraalVM native compilation succeeds
- [ ] Native image starts and serves requests
- [ ] Runtime hints properly registered for all reflection usage

## Migration Completeness Checklist

| Area | Criterion |
|------|-----------|
| Source code | All Java files compile |
| Templates | All Thymeleaf templates render correctly |
| SQL scripts | All database scripts execute without errors |
| Configuration | All properties files valid |
| Tests | All existing tests pass without modification (or with justified changes) |
| Dependencies | All dependencies resolve from Maven Central |
| Docker | docker-compose.yml services start correctly |

## Related Documentation

- [Component Order](component-order.md)
- [Test Specifications](test-specifications.md)
- [Technical Debt Report](../technical-debt-report.md)
