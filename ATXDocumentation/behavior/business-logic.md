> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Business Logic

## Owner Management

### Owner Creation
- **Location**: `OwnerController.processCreationForm()` (line ~70)
- **Rules**:
  - First name: required, max 30 characters
  - Last name: required, max 30 characters
  - Address: required
  - City: required
  - Telephone: required, must be exactly 10 digits (`\d{10}` pattern)
- **Process**: Validates form input → persists via `OwnerRepository.save()` → redirects to owner detail page

### Owner Search
- **Location**: `OwnerController.processFindForm()` (line ~90)
- **Rules**:
  - Search by last name prefix (case-sensitive starts-with)
  - Empty search returns all owners
  - Single result → redirect to owner detail
  - Multiple results → paginated list (page size 5)
  - No results → validation error on `lastName` field

### Owner Update
- **Location**: `OwnerController.processUpdateOwnerForm()` (line ~120)
- **Rules**:
  - Same validation as creation
  - Owner ID in path must match the owner being edited (mismatch → redirect with error)
  - Preserves existing pets and visits

## Pet Management

### Pet Creation
- **Location**: `PetController.processCreationForm()` (line ~70)
- **Rules**:
  - Name: required (PetValidator)
  - Type: required for new pets (PetValidator)
  - Birth date: required (PetValidator)
  - Duplicate name check: cannot have two pets with the same name under one owner (case-insensitive, ignores new/unsaved pets)
  - Birth date must not be in the future
- **Process**: Validates → checks duplicates → sets owner → persists via `OwnerRepository.save()`

### Pet Update
- **Location**: `PetController.processUpdateForm()` (line ~95)
- **Rules**:
  - Same validation as creation
  - Duplicate name check excludes the pet being edited
  - Updates name, birth date, and type on existing pet entity

### Pet Validator (Custom)
- **Location**: `PetValidator.validate()`
- **Fields validated**:
  - `name`: must not be empty (trimmed)
  - `type`: must not be null for new pets (skipped for existing pets)
  - `birthDate`: must not be null

## Visit Management

### Visit Creation
- **Location**: `VisitController.processNewVisitForm()` (line ~55)
- **Rules**:
  - Description: required (`@NotBlank` on entity)
  - Visit date: must be in the future (after today), validated in controller
  - Default date: tomorrow (`LocalDate.now().plusDays(1)`)
- **Process**: Validates → adds visit to pet → persists owner (cascade)

## Veterinarian Display

### Vet Listing
- **Location**: `VetController.showVetList()` (line ~30)
- **Rules**:
  - Paginated display (page size 5)
  - Specialties shown sorted alphabetically per vet
  - Results cached in "vets" cache (`@Cacheable`)
  - JSON endpoint available at `/vets` for programmatic access

## Caching Logic

### Vet Cache
- **Location**: `VetRepository`, `CacheConfiguration`
- **Rules**:
  - All `findAll()` calls are cached under key "vets"
  - No explicit eviction policy (cache populated indefinitely until restart)
  - Statistics enabled for monitoring

## Internationalization

### Locale Management
- **Location**: `WebConfiguration`
- **Rules**:
  - Default locale: English
  - Language switching via `?lang=` query parameter
  - Locale stored in HTTP session
  - 9 supported languages: en, de, es, fa, ko, pt, ru, tr (+ default)
  - All user-visible strings externalized to `messages/messages*.properties`

## Cross-References

- [Workflows](workflows.md) - Process flows
- [Decision Logic](decision-logic.md) - Decision trees
- [Error Handling](error-handling.md) - Exception patterns
