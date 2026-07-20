> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Business Logic

## Owner Management

### Owner Entity (Owner.java)
- **Fields**: address (required), city (required), telephone (required, 10-digit pattern `\d{10}`)
- **Inherited**: firstName (required, max 30 chars), lastName (required, max 30 chars), id (auto-generated)
- **Relationships**: Owns a list of Pets (cascade ALL, eager fetch, ordered by name)

**Business Rules**:
- Owner telephone must be exactly 10 digits
- Owner manages pets as aggregate root - all pet operations go through Owner
- `addPet(pet)`: Only adds pet if it is new (id == null)
- `getPet(name)`: Case-insensitive name lookup among owner's pets
- `getPet(name, ignoreNew)`: Optionally ignores unsaved pets in lookup
- `getPet(id)`: Finds pet by ID, skips new (unsaved) pets
- `addVisit(petId, visit)`: Validates petId and visit are not null, delegates to pet

### OwnerController Business Rules
- **ID protection**: `id` and `*.id` fields are disallowed in data binding (prevents ID manipulation)
- **Create**: Validates owner fields, saves, redirects to owner detail with success message
- **Find**: Searches by last name prefix; empty string returns all owners
  - No results: rejects "lastName" value with "notFound"
  - Single result: redirects directly to that owner's detail page
  - Multiple results: shows paginated list (page size: 5)
- **Update**: Validates ID match between path variable and form object; rejects mismatches
- **Show**: Loads owner by ID or throws IllegalArgumentException

## Pet Management

### Pet Entity (Pet.java)
- **Fields**: name (inherited, required), birthDate (LocalDate, format yyyy-MM-dd), type (ManyToOne to PetType)
- **Relationships**: Has visits (cascade ALL, eager fetch, ordered by date ASC)

### PetController Business Rules
- **Context**: All operations scoped under `/owners/{ownerId}`
- **Type population**: All pet types loaded for form dropdowns
- **Create**:
  - Duplicate name check: rejects if owner already has a pet with same name (case-insensitive, ignoring new)
  - Future birth date check: rejects dates after today
  - On success: adds pet to owner, saves owner (cascade saves pet)
- **Update**:
  - Duplicate name check: rejects if another pet (different ID) has same name
  - Future birth date check: same as create
  - Updates existing pet's name, birthDate, type in-place

### PetValidator Rules
- Name: required (non-blank)
- Type: required for new pets only
- BirthDate: required

## Visit Management

### Visit Entity (Visit.java)
- **Fields**: date (LocalDate, default: tomorrow), description (required, non-blank)

### VisitController Business Rules
- **Pre-loading**: Loads owner and pet from path variables, creates new Visit, adds to pet
- **Minimum date**: Visit date must be in the future (after today)
- **Create**: Validates date is future; on success adds visit to owner's pet and saves owner
- **ID protection**: `id` and `*.id` disallowed in data binding

## Veterinarian Management

### Vet Entity (Vet.java)
- **Fields**: firstName, lastName (inherited), specialties (many-to-many with Specialty)
- **Business method**: `getSpecialties()` returns sorted list by name
- **Business method**: `getNrOfSpecialties()` returns count

### VetController Business Rules
- **HTML view**: Paginated list (page size: 5) of all vets
- **REST endpoint** (`/vets`): Returns all vets as JSON/XML (via `Vets` wrapper)
- **Caching**: Both `findAll()` methods are `@Cacheable("vets")` with read-only transactions

## Cross-References

- [Workflows](workflows.md)
- [Decision Logic](decision-logic.md)
- [Data Models](../reference/data-models.md)
- [Components](../architecture/components.md)
