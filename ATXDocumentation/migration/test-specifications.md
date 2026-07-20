# Test Specifications

## Existing Test Coverage

The application includes comprehensive tests that serve as specifications for expected behavior.

### Unit Tests (Controller Layer)

| Test Class | Tests | Coverage |
|-----------|-------|----------|
| `OwnerControllerTests` | ~12 tests | Owner CRUD, search, pagination, ID mismatch |
| `PetControllerTests` | ~8 tests | Pet creation/update, validation, duplicates |
| `VisitControllerTests` | ~4 tests | Visit creation, date/description validation |
| `VetControllerTests` | ~4 tests | HTML list, JSON endpoint, pagination |
| `WelcomeControllerTests` | ~1 test | Home page rendering |
| `CrashControllerTests` | ~1 test | Exception throwing |

### Integration Tests (Data Layer)

| Test Class | Tests | Coverage |
|-----------|-------|----------|
| `ClinicServiceTests` | ~10 tests | Owner/Pet/Vet CRUD via JPA |
| `PetClinicIntegrationTests` | ~3 tests | Full app with H2, cache, endpoints |
| `MySqlIntegrationTests` | (extends above) | MySQL via Testcontainers |
| `PostgresIntegrationTests` | (extends above) | PostgreSQL via Docker Compose |

### Validation Tests

| Test Class | Tests | Coverage |
|-----------|-------|----------|
| `ValidatorTests` | ~2 tests | Bean Validation on Person fields |
| `PetValidatorTests` | ~4 tests | Name, type, birthDate validation |
| `PetTypeFormatterTests` | ~3 tests | Print/parse PetType |
| `I18nPropertiesSyncTest` | ~2 tests | i18n consistency |

### System Tests

| Test Class | Tests | Coverage |
|-----------|-------|----------|
| `CrashControllerIntegrationTests` | ~2 tests | JSON + HTML error responses |

## Test Specifications for Migration Validation

### Specification 1: Owner Operations

```
GIVEN the application is running
WHEN a POST request is made to /owners/new with valid data
  (firstName, lastName, address, city, telephone=10 digits)
THEN a new owner is created and user is redirected to /owners/{id}

GIVEN an existing owner
WHEN a GET request is made to /owners?lastName={prefix}
THEN owners matching the prefix are returned in a paginated list (size 5)

GIVEN one matching owner exists
WHEN searching by their last name
THEN the user is redirected directly to that owner's detail page
```

### Specification 2: Pet Operations

```
GIVEN an existing owner
WHEN a POST request is made to /owners/{id}/pets/new with valid data
  (name, birthDate in past, type selected)
THEN a new pet is added to the owner

GIVEN an owner with a pet named "Leo"
WHEN creating another pet named "Leo" (case-insensitive)
THEN a validation error "duplicate" is returned

GIVEN a pet creation form
WHEN birthDate is in the future
THEN a validation error is returned
```

### Specification 3: Visit Operations

```
GIVEN an existing owner with a pet
WHEN a POST request is made to create a visit with future date and description
THEN the visit is added to the pet

GIVEN a visit creation form
WHEN the date is today or in the past
THEN a validation error "must be future" is returned

GIVEN a visit creation form
WHEN description is blank
THEN a validation error "required" is returned
```

### Specification 4: Vet Display

```
GIVEN veterinarians exist in the database
WHEN GET /vets.html is requested
THEN a paginated HTML list of vets with specialties is returned

GIVEN veterinarians exist in the database
WHEN GET /vets is requested
THEN a JSON response with vet data including specialties is returned

GIVEN the vets have been loaded once
WHEN GET /vets is requested again
THEN the data is served from cache (no database query)
```

### Specification 5: Internationalization

```
GIVEN the application is running with English default
WHEN ?lang=de is added to any request
THEN the page is rendered in German

GIVEN all message property files
WHEN checking for completeness
THEN all keys present in messages.properties exist in all locale variants
```

## Cross-References

- [Component Order](component-order.md) - Migration phases
- [Validation Criteria](validation-criteria.md) - Success criteria
- [Business Logic](../behavior/business-logic.md) - Business rules
