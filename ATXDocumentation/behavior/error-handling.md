> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Error Handling

## Exception Handling Strategy

The application relies on Spring Boot's default error handling mechanism with a custom error template.

### Global Error Handling
- **Mechanism**: Spring Boot `BasicErrorController` (auto-configured)
- **Template**: `src/main/resources/templates/error.html`
- **Behavior**: Catches all unhandled exceptions and renders error page with status code

### Error Page Content Logic
```
status == 404 → "Page not found. Please check the URL."
status == 500 → "Internal server error. Please try again later."
other         → "An unexpected error occurred (status code: {status})."
```

## Controller-Level Error Handling

### Validation Errors (Form Binding)
- **Pattern**: `BindingResult` checked after `@Valid` annotation processing
- **Behavior**: If `result.hasErrors()` → return form view (re-renders with error messages)
- **Used in**: All form submission endpoints (OwnerController, PetController, VisitController)

### Business Logic Errors
| Error Condition | Location | Response |
|----------------|----------|----------|
| Owner not found by ID | `OwnerController.findOwner()` | `IllegalArgumentException` → 500 error page |
| Owner search no results | `OwnerController.processFindForm()` | Field error "not found" → re-render search form |
| Owner ID mismatch on update | `OwnerController.processUpdateOwnerForm()` | Redirect with flash error message |
| Duplicate pet name | `PetController.processCreationForm/processUpdateForm()` | Field error "duplicate" → re-render pet form |
| Pet birth date in future | `PetController` | Field error "typeMismatch.birthDate" → re-render form |
| Visit date not in future | `VisitController.processNewVisitForm()` | Field error "typeMismatch.date" → re-render form |

### Intentional Error Demonstration
- **Endpoint**: `GET /oups` (`CrashController`)
- **Behavior**: Throws `RuntimeException("Expected: controller used to showcase what happens when an exception is thrown")`
- **Purpose**: Demonstrates Spring Boot error handling to developers

## Data Access Error Handling

### Repository Layer
- `VetRepository` declares `throws DataAccessException` on methods
- Spring Data JPA translates SQL/JPA exceptions to Spring's `DataAccessException` hierarchy
- No explicit catch blocks in controller code — exceptions propagate to error handler

### Database Initialization
- H2: `DROP TABLE IF EXISTS` before `CREATE TABLE` — idempotent via destructive recreation
- MySQL: `CREATE TABLE IF NOT EXISTS` + `INSERT IGNORE` — idempotent via conditional creation
- PostgreSQL: `CREATE TABLE IF NOT EXISTS` + `WHERE NOT EXISTS` subqueries — idempotent via existence checks

## Bean Validation Error Messages

| Constraint | Field | Message Key |
|-----------|-------|-------------|
| `@NotBlank` | firstName, lastName | Default message |
| `@Size(max=30)` | firstName, lastName | Default message |
| `@NotBlank` | address, city | Default message |
| `@Pattern(regexp="\\d{10}")` | telephone | `{telephone.invalid}` (i18n) |
| `@NotBlank` | visit.description | Default message |

## Cross-References

- [Business Logic](business-logic.md) - Validation rules
- [Decision Logic](decision-logic.md) - Branching logic
- [Security Patterns](../analysis/security-patterns.md) - Security considerations
