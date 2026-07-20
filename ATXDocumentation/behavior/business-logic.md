> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Business Logic

## Owner Management

### Owner Creation (`OwnerController.processCreationForm`)
- **Location**: `owner/OwnerController.java:47`
- Validates owner fields: firstName, lastName (max 30 chars, not blank), address (not blank), city (not blank), telephone (10-digit pattern)
- On validation failure: returns form with error flash attribute
- On success: persists owner, redirects to owner detail page with success message

### Owner Search (`OwnerController.processFindForm`)
- **Location**: `owner/OwnerController.java:58`
- Accepts `lastName` parameter (defaults to empty string for all owners)
- Pagination: page size 5, 1-indexed pages
- If no results: rejects "lastName" field with "not found" error
- If exactly one result: redirects directly to that owner's detail page
- If multiple results: displays paginated list

### Owner Update (`OwnerController.processUpdateOwnerForm`)
- **Location**: `owner/OwnerController.java:85`
- Validates owner fields (same as creation)
- **ID mismatch check**: Rejects if form-submitted owner ID doesn't match URL path `ownerId`
- On success: saves updated owner, redirects with "Owner Values Updated" message

## Pet Management

### Pet Creation (`PetController.processCreationForm`)
- **Location**: `owner/PetController.java:69`
- **Duplicate name check**: If pet name is non-empty AND pet is new AND owner already has a pet with same name (case-insensitive), rejects with "already exists"
- **Future birth date check**: If birthDate is after today, rejects with type mismatch error
- Validates: name (required), type (required for new pets), birthDate (required)
- On success: adds pet to owner, saves owner (cascades to pet)

### Pet Update (`PetController.processUpdateForm`)
- **Location**: `owner/PetController.java:84`
- **Duplicate name check**: If another pet (different ID) has the same name, rejects
- **Future birth date check**: Same as creation
- Updates existing pet's name, birthDate, and type via `updatePetDetails()`

### Pet Validator (`PetValidator.validate`)
- **Location**: `owner/PetValidator.java:13`
- Name: required (non-blank)
- Type: required only for new pets (`pet.isNew()`)
- BirthDate: always required

## Visit Management

### Visit Creation (`VisitController.processNewVisitForm`)
- **Location**: `owner/VisitController.java:55`
- **Date validation**: Visit date must be in the future (after today)
- Default visit date: tomorrow (`LocalDate.now().plusDays(1)`)
- Description: required (not blank, Jakarta validation)
- On success: adds visit to pet via owner, saves owner (cascades)

### Visit Loading (`VisitController.loadPetWithVisit`)
- **Location**: `owner/VisitController.java:33`
- Loads owner by ID (throws IllegalArgumentException if not found)
- Loads pet from owner (throws IllegalArgumentException if not found)
- Creates new Visit and adds to pet's visit collection

## Veterinarian Display

### Vet List (`VetController.showVetList`)
- **Location**: `vet/VetController.java:21`
- Paginated display: page size 5, 1-indexed
- Data cached via `@Cacheable("vets")` on repository

### Vet JSON (`VetController.showResourcesVetList`)
- **Location**: `vet/VetController.java:33`
- Returns all vets as JSON/XML (no pagination)
- Uses `Vets` wrapper class with JAXB annotations

## Data Binder Security

All controllers configure `WebDataBinder.setDisallowedFields("id", "*.id")` to prevent mass-assignment of entity IDs through form submissions.

## Related Documentation

- [Workflows](workflows.md)
- [Decision Logic](decision-logic.md)
- [Error Handling](error-handling.md)
