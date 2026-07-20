# Test Specifications

## Existing Test Coverage

### Unit Tests

| Test Class | Target | Test Cases |
|-----------|--------|------------|
| OwnerControllerTests | OwnerController | CRUD operations, search, pagination, validation |
| PetControllerTests | PetController | Pet creation, update, validation, duplicate check |
| PetTypeFormatterTests | PetTypeFormatter | Print and parse operations |
| PetValidatorTests | PetValidator | Name, type, birthDate validation |
| VisitControllerTests | VisitController | Visit creation, date validation |
| VetControllerTests | VetController | Vet list HTML, vet list JSON |
| VetTests | Vet | Specialty management |
| WelcomeControllerTests | WelcomeController | Home page rendering |
| CrashControllerTests | CrashController | Exception throwing behavior |
| ValidatorTests | Bean Validation | Entity constraint validation |

### Integration Tests

| Test Class | Scope | Database |
|-----------|-------|----------|
| PetClinicIntegrationTests | Full application context | H2 (default) |
| ClinicServiceTests | Repository layer | H2 |
| CrashControllerIntegrationTests | Error handling | H2 |
| MySqlIntegrationTests | MySQL-specific | MySQL (Testcontainers) |
| PostgresIntegrationTests | PostgreSQL-specific | PostgreSQL (Testcontainers) |
| I18nPropertiesSyncTest | i18n property synchronization | None |

### Load Tests

| File | Tool | Purpose |
|------|------|---------|
| `src/test/jmeter/petclinic_test_plan.jmx` | JMeter | Performance/load testing (not automated) |

## Test Specifications for Migration Validation

### Critical Path Tests (Must Pass After Any Migration)

1. **Application Startup**
   - Application context loads without errors
   - All beans are created successfully
   - Database schema is initialized
   - Seed data is loaded

2. **Owner CRUD**
   - Create owner with valid data → persisted
   - Create owner with invalid data → validation errors shown
   - Search by last name → correct results
   - Update owner → changes persisted
   - View owner details → pets and visits shown

3. **Pet CRUD**
   - Create pet with valid data → persisted under owner
   - Duplicate pet name → rejected
   - Future birth date → rejected
   - Update pet → changes persisted

4. **Visit Booking**
   - Create visit with future date → persisted
   - Create visit with past date → rejected
   - Visit appears on owner detail page

5. **Vet Directory**
   - HTML listing paginated correctly
   - JSON endpoint returns all vets
   - Specialties displayed correctly
   - Caching works (second request from cache)

6. **i18n**
   - Default locale is English
   - `?lang=de` switches to German
   - All locale files load without errors

### Database Profile Tests

| Profile | Validation |
|---------|-----------|
| Default (H2) | All tests pass, schema auto-created |
| mysql | Schema created, data loaded, queries work |
| postgres | Schema created, data loaded, queries work |

### Performance Baselines

| Metric | Threshold |
|--------|-----------|
| Application startup | Reasonable (profile-dependent) |
| Owner search (5 results) | Reasonable response time |
| Vet list (first load) | Reasonable (DB query) |
| Vet list (cached) | Faster than first load |

## Related Documents

- [Component Order](component-order.md)
- [Validation Criteria](validation-criteria.md)
