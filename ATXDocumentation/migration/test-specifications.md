# Migration - Test Specifications

## Existing Test Coverage

The project has comprehensive test coverage. Any migration must ensure these tests continue to pass.

### Unit Tests (Web Slice)

| Test Class | Target | Type | Key Validations |
|-----------|--------|------|-----------------|
| `OwnerControllerTests` | OwnerController | MockMvc | CRUD operations, search, pagination |
| `PetControllerTests` | PetController | MockMvc | Pet creation/update, validation |
| `VisitControllerTests` | VisitController | MockMvc | Visit creation, date validation |
| `VetControllerTests` | VetController | MockMvc | Vet listing, JSON response |
| `WelcomeControllerTests` | WelcomeController | MockMvc | Root path mapping |
| `CrashControllerTests` | CrashController | MockMvc | Exception throwing |

### Unit Tests (Component)

| Test Class | Target | Key Validations |
|-----------|--------|-----------------|
| `PetTypeFormatterTests` | PetTypeFormatter | Parse/print with valid/invalid types |
| `PetValidatorTests` | PetValidator | Name, type, birthDate required checks |
| `ValidatorTests` | Model validation | Bean validation on model entities |
| `VetTests` | Vet entity | Specialty management |

### Integration Tests

| Test Class | Target | Key Validations |
|-----------|--------|-----------------|
| `PetClinicIntegrationTests` | Full app (H2) | Application context loads |
| `ClinicServiceTests` | Repository layer | CRUD operations against database |
| `CrashControllerIntegrationTests` | Error handling | Error page rendering |
| `MySqlIntegrationTests` | MySQL (Testcontainers) | Full app with MySQL |
| `PostgresIntegrationTests` | PostgreSQL (Testcontainers) | Full app with PostgreSQL |
| `I18nPropertiesSyncTest` | Messages | Property files synchronized |

## Required Test Scenarios for Migration

### Functional Tests

1. **Owner CRUD**: Create, read, update owners with valid/invalid data
2. **Owner Search**: Search by last name prefix with pagination
3. **Pet CRUD**: Create, update pets with duplicate name detection
4. **Visit Creation**: Schedule visits with future date validation
5. **Vet Listing**: Paginated HTML and JSON endpoints
6. **Caching**: Vet data cached on first access, served from cache on subsequent calls

### Validation Tests

1. Owner: firstName/lastName not blank, max 30 chars
2. Owner: telephone must be 10 digits
3. Owner: address, city not blank
4. Pet: name required, type required (new), birthDate required
5. Pet: birthDate not in future
6. Visit: date must be in future, description not blank

### Data Integrity Tests

1. Owner→Pet cascade (save owner saves pets)
2. Pet→Visit cascade (save pet's owner saves visits)
3. Unique constraint: vet_specialties (vet_id, specialty_id)
4. Foreign key: pets.owner_id → owners.id
5. Foreign key: pets.type_id → types.id
6. Foreign key: visits.pet_id → pets.id

### Security Tests (if adding security layer)

1. Unauthenticated access denied (except /actuator/health)
2. CSRF token required on POST requests
3. ID field not bindable from form input

## Related Documentation

- [Component Order](component-order.md)
- [Validation Criteria](validation-criteria.md)
