> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Error Handling

## Exception Patterns

### IllegalArgumentException (Entity Not Found)

Used across controllers when database lookups fail:

| Location | Trigger | Message |
|----------|---------|---------|
| `OwnerController.findOwner()` | Owner ID not in DB | "Owner not found with id: {id}. Please ensure the ID is correct..." |
| `OwnerController.showOwner()` | Owner ID not in DB | "Owner not found with id: {id}. Please ensure the ID is correct" |
| `PetController.findOwner()` | Owner ID not in DB | "Owner not found with id: {id}. Please ensure the ID is correct" |
| `PetController.findPet()` | Owner ID not in DB | "Owner not found with id: {id}. Please ensure the ID is correct" |
| `VisitController.loadPetWithVisit()` | Owner not found | "Owner not found with id: {id}. Please ensure the ID is correct" |
| `VisitController.loadPetWithVisit()` | Pet not found | "Pet with id {petId} not found for owner with id {ownerId}." |

### IllegalStateException

| Location | Trigger | Message |
|----------|---------|---------|
| `PetController.updatePetDetails()` | `pet.getId()` is null | "'pet.getId()' must not be null" |

### RuntimeException (Intentional)

| Location | Trigger | Message |
|----------|---------|---------|
| `CrashController.triggerException()` | GET /oups | "Expected: controller used to showcase what happens when an exception is thrown" |

### ParseException

| Location | Trigger | Message |
|----------|---------|---------|
| `PetTypeFormatter.parse()` | Unknown type name | "type not found: {text}" |

## Validation Error Handling

### BindingResult Errors
Controllers check `result.hasErrors()` after validation:
- **OwnerController**: Returns form view with error flash attribute
- **PetController**: Returns form view (no flash attribute)
- **VisitController**: Returns form view (no flash attribute)

### Custom Rejection Codes

| Code | Field | Controller | Meaning |
|------|-------|-----------|---------|
| `notFound` | lastName | OwnerController | No owners match search |
| `mismatch` | id | OwnerController | Form ID ≠ URL ID |
| `duplicate` | name | PetController | Pet name already exists for owner |
| `typeMismatch.birthDate` | birthDate | PetController | Birth date in future |
| `typeMismatch.visitDate` | date | VisitController | Visit date not in future |
| `required` | name, type, birthDate | PetValidator | Required field missing |

## Error Page (Thymeleaf)

**Template**: `templates/error.html`

Handles HTTP errors with status-specific messages:
- **404**: "Page not found" message
- **500**: "Internal server error" message
- **Other**: Generic error with status code display

## Assert Usage

`org.springframework.util.Assert` used for programming contract enforcement:
- `Assert.notNull(petId, "Pet identifier must not be null!")` in `Owner.addVisit()`
- `Assert.notNull(visit, "Visit must not be null!")` in `Owner.addVisit()`
- `Assert.notNull(pet, "Invalid Pet identifier!")` in `Owner.addVisit()`
- `Assert.state(id != null, "'pet.getId()' must not be null")` in `PetController.updatePetDetails()`

## Recovery Patterns

- **Form resubmission**: On validation errors, form is redisplayed with user input preserved
- **Flash attributes**: Success/error messages passed via redirect attributes
- **No global exception handler**: Application relies on Spring Boot's default `BasicErrorController`
- **No retry logic**: All operations are single-attempt
- **No circuit breaker**: Direct database access without resilience patterns

## Related Documentation

- [Business Logic](business-logic.md)
- [Workflows](workflows.md)
- [Decision Logic](decision-logic.md)
