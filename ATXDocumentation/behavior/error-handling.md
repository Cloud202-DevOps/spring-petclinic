> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Error Handling

## Exception Handling Strategy

The application uses a combination of:
1. **Spring's default exception handling** via `@ControllerAdvice` (implicit through Boot)
2. **Thymeleaf error template** (`templates/error.html`) for unhandled exceptions
3. **Validation errors** returned to forms for user correction
4. **IllegalArgumentException** for invalid entity lookups

## Error Scenarios

### 1. Entity Not Found

| Context | Exception | Message |
|---------|-----------|---------|
| Owner lookup by ID | `IllegalArgumentException` | "Owner not found with id: {id}. Please ensure the ID is correct and the owner exists in the database." |
| Owner lookup (PetController) | `IllegalArgumentException` | "Owner not found with id: {id}. Please ensure the ID is correct" |
| Owner lookup (VisitController) | `IllegalArgumentException` | "Owner not found with id: {id}. Please ensure the ID is correct" |
| Pet lookup by ID for owner | `IllegalArgumentException` | "Pet with id {petId} not found for owner with id {ownerId}." |
| Pet ID null in update | `IllegalStateException` | "'pet.getId()' must not be null" (via Assert.state) |
| Owner.addVisit with null petId | `IllegalArgumentException` | "Pet identifier must not be null!" |
| Owner.addVisit with null visit | `IllegalArgumentException` | "Visit must not be null!" |
| Owner.addVisit with invalid petId | `IllegalArgumentException` | "Invalid Pet identifier!" |

### 2. Validation Errors

| Field | Error Code | Condition |
|-------|-----------|-----------|
| owner.lastName | "notFound" | No owners match search |
| owner.id | "mismatch" | Form ID doesn't match URL |
| pet.name | "duplicate" | Name already exists for owner |
| pet.name | "required" | Name is blank |
| pet.type | "required" | Type is null for new pet |
| pet.birthDate | "required" | Birth date is null |
| pet.birthDate | "typeMismatch.birthDate" | Birth date in future |
| visit.date | "typeMismatch.visitDate" | Visit date not in future |
| visit.description | (Bean Validation) | Description is blank |

### 3. Intentional Error (Demo)

**CrashController** (`/oups`):
- Throws `RuntimeException("Expected: controller used to showcase what happens when an exception is thrown")`
- Demonstrates Spring Boot's error handling to the `error.html` template

## Error Recovery Patterns

### Form Validation Recovery
All form controllers follow the same pattern:
```java
if (result.hasErrors()) {
    return VIEW_NAME; // re-render form with errors
}
```
The user sees inline validation messages and can correct their input.

### Flash Messages
Controllers use `RedirectAttributes.addFlashAttribute()` for both:
- Success: `"message"` attribute (e.g., "New Owner Created")
- Error: `"error"` attribute (e.g., "There was an error in creating the owner.")

### WebDataBinder Protection
`setDisallowedFields("id", "*.id")` prevents ID injection through form submissions. If a malicious user adds an `id` field to the form, it is silently ignored.

## Error Page

The application defines a custom error template at `templates/error.html` that is rendered for any unhandled exception. Spring Boot's `BasicErrorController` provides the error attributes (timestamp, status, error, message, path).

## Missing Error Handling

1. **No global `@ControllerAdvice`**: The application relies on Spring Boot's default error handling
2. **No custom exception types**: All errors use standard Java exceptions (`IllegalArgumentException`, `RuntimeException`)
3. **No error logging**: Controllers don't explicitly log errors before re-rendering forms
4. **No circuit breaker**: Database connection failures have no graceful degradation

## Related Documents

- [Business Logic](business-logic.md)
- [Workflows](workflows.md)
- [Decision Logic](decision-logic.md)
- [Security Patterns](../analysis/security-patterns.md)
