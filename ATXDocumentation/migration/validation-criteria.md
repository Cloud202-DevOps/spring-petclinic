# Validation Criteria

## Migration Success Criteria

### Functional Criteria

| ID | Criterion | Validation Method |
|----|-----------|-------------------|
| F1 | All existing unit tests pass | Run `./mvnw test` or `./gradlew test` |
| F2 | All existing integration tests pass | Run full test suite with profiles |
| F3 | Owner CRUD operations work end-to-end | Manual or automated E2E test |
| F4 | Pet CRUD with validation (duplicates, future date) | Controller tests |
| F5 | Visit creation with future-date enforcement | Controller tests |
| F6 | Vet listing with caching | Integration test + cache hit verification |
| F7 | Pagination works (page size 5) for owners and vets | UI/API verification |
| F8 | i18n works for all 9 supported locales | I18nPropertiesSyncTest + manual |
| F9 | Error page renders correctly for 404/500 | CrashControllerIntegrationTests |
| F10 | Actuator endpoints respond | GET /actuator/health returns 200 |

### Non-Functional Criteria

| ID | Criterion | Validation Method |
|----|-----------|-------------------|
| NF1 | Application starts in H2 mode (default) | Start app, verify welcome page |
| NF2 | Application starts with MySQL profile | Testcontainers integration test |
| NF3 | Application starts with PostgreSQL profile | Docker Compose integration test |
| NF4 | GraalVM native image compiles (if applicable) | `./mvnw -Pnative native:compile` |
| NF5 | Kubernetes deployment works | Apply k8s/ manifests, verify health probes |
| NF6 | Static resources load (CSS, icons) | Visual inspection of rendered pages |

### Data Integrity Criteria

| ID | Criterion | Validation Method |
|----|-----------|-------------------|
| D1 | Database schema creates all 7 tables | Schema validation per DB type |
| D2 | Sample data loads correctly | ClinicServiceTests verify data counts |
| D3 | Foreign key constraints enforced | Attempt orphan insert, verify rejection |
| D4 | Cascade operations work (Owner→Pet→Visit) | Save owner with pets, verify persistence |

### Security Criteria

| ID | Criterion | Validation Method |
|----|-----------|-------------------|
| S1 | ID field binding is disallowed | Attempt to set ID via form submission |
| S2 | Input validation prevents invalid data | Bean validation + custom validator tests |
| S3 | XSS protection via template escaping | Verify no `th:utext` with user data |

## Acceptance Checklist

- [ ] All 48 Java files compile without errors
- [ ] All existing tests pass (18 test classes)
- [ ] Application starts successfully with default profile
- [ ] Owner search returns paginated results
- [ ] Pet creation validates name, type, and birthDate
- [ ] Visit creation enforces future date
- [ ] Vet list displays with specialties
- [ ] Cache statistics available via actuator
- [ ] i18n message files complete and in sync
- [ ] Error page renders for unhandled exceptions

## Cross-References

- [Component Order](component-order.md) - Migration phases
- [Test Specifications](test-specifications.md) - Detailed test specs
- [Business Logic](../behavior/business-logic.md) - Business rules
