# Test Specifications

## Existing Test Coverage

### Unit Tests

| Test Class | Target | Key Validations |
|-----------|--------|-----------------|
| OwnerControllerTests | OwnerController | Form display, creation, search routing, update |
| PetControllerTests | PetController | Pet creation, validation, duplicate detection |
| PetValidatorTests | PetValidator | Required field validation rules |
| PetTypeFormatterTests | PetTypeFormatter | Print/parse conversion |
| VisitControllerTests | VisitController | Visit form, date validation |
| VetControllerTests | VetController | HTML pagination, JSON/XML response |
| VetTests | Vet entity | Specialty management |
| ValidatorTests | Bean Validation | Entity constraint validation |
| WelcomeControllerTests | WelcomeController | Home page rendering |
| CrashControllerTests | CrashController | Exception throwing behavior |
| CrashControllerIntegrationTests | CrashController | Error page integration |
| I18nPropertiesSyncTest | messages/*.properties | All locale files have same keys |

### Integration Tests

| Test Class | Target | Database |
|-----------|--------|----------|
| PetClinicIntegrationTests | Full application | H2 (default) |
| MySqlIntegrationTests | Full application | MySQL (Testcontainers) |
| PostgresIntegrationTests | Full application | PostgreSQL (Docker Compose) |
| ClinicServiceTests | Repository layer | H2 |

## Migration Validation Test Cases

### TC-001: Application Startup
- **Precondition**: Updated Java version and dependencies
- **Action**: Start application with default profile
- **Expected**: Application starts without errors, H2 database initialized

### TC-002: Owner CRUD Operations
- **Action**: Create, read, update owner via web forms
- **Expected**: All operations succeed, data persisted correctly

### TC-003: Pet Management
- **Action**: Add pet to owner, edit pet details
- **Expected**: Pet created with type and birth date, duplicate name rejected

### TC-004: Visit Booking
- **Action**: Create visit for pet with future date
- **Expected**: Visit saved, past dates rejected

### TC-005: Vet Listing with Cache
- **Action**: Load vet list, verify caching behavior
- **Expected**: Second request served from cache

### TC-006: Internationalization
- **Action**: Switch language via `?lang=de`
- **Expected**: Page labels change to German

### TC-007: Actuator Endpoints
- **Action**: Access `/actuator/health`, `/actuator/info`
- **Expected**: Health UP, build info present

### TC-008: MySQL Integration
- **Action**: Run with mysql profile and MySQL container
- **Expected**: All operations work with MySQL database

### TC-009: PostgreSQL Integration
- **Action**: Run with postgres profile and PostgreSQL container
- **Expected**: All operations work with PostgreSQL database

### TC-010: Native Image (if applicable)
- **Action**: Build native image, run application
- **Expected**: Application starts and functions correctly as native binary

## Cross-References

- [Component Order](component-order.md)
- [Validation Criteria](validation-criteria.md)
- [Code Metrics](../analysis/code-metrics.md)
