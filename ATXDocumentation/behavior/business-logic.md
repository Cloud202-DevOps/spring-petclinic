> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Business Logic

## Owner Management

### Owner Creation
- **Location**: `OwnerController.processCreationForm()` (line ~70)
- **Rules**:
  - First name is required, max 30 characters
  - Last name is required, max 30 characters
  - Address is required, non-blank
  - City is required, non-blank
  - Telephone must be exactly 10 digits (regex: `\d{10}`)
- **Flow**: Validate → Save → Redirect to owner detail page with success message

### Owner Update
- **Location**: `OwnerController.processUpdateOwnerForm()` (line ~100)
- **Rules**:
  - Same validation as creation
  - Owner ID in form must match URL path ID (prevents ID tampering)
  - If ID mismatch, rejects with error and redirects back to edit form
- **Flow**: Validate → Check ID match → Save → Redirect with success message

### Owner Search
- **Location**: `OwnerController.processFindForm()` (line ~80)
- **Rules**:
  - Search by last name prefix (starts-with matching)
  - Null/empty last name returns all owners
  - Results are paginated (5 per page)
  - Single result → redirect directly to owner detail
  - Multiple results → display paginated list
  - No results → show error on search form

### Owner Lookup
- **Location**: `OwnerController.findOwner()` (ModelAttribute)
- **Rules**:
  - If `ownerId` path variable is null → create new Owner instance
  - If `ownerId` provided → lookup from repository; throw `IllegalArgumentException` if not found

## Pet Management

### Pet Creation
- **Location**: `PetController.processCreationForm()` (line ~85)
- **Rules**:
  - Name is required (non-blank)
  - Type is required for new pets
  - Birth date is required
  - Birth date must not be in the future
  - Duplicate name check: if pet with same name already exists for this owner (ignoring unsaved pets), reject
  - New pet is added to owner's pet collection
- **Flow**: Validate name uniqueness → Validate birth date → Add to owner → Save owner → Redirect

### Pet Update
- **Location**: `PetController.processUpdateForm()` (line ~110)
- **Rules**:
  - Same validation as creation
  - Duplicate name check excludes the pet being edited (by ID comparison)
  - Updates existing pet's name, birthDate, and type
  - If pet ID not found on owner, adds as new pet
- **Flow**: Validate → Find existing pet → Update fields → Save → Redirect

### Pet Type Resolution
- **Location**: `PetTypeFormatter.parse()` 
- **Rules**:
  - Matches pet type by exact name comparison against all types in database
  - Throws `ParseException` if type name not found

## Visit Management

### Visit Creation
- **Location**: `VisitController.processNewVisitForm()` (line ~70)
- **Rules**:
  - Visit date must be in the future (after today)
  - Description is required (non-blank, via `@NotBlank` on entity)
  - Default date is set to tomorrow on new Visit instances
  - Visit is associated with specific pet via owner's `addVisit(petId, visit)` method
- **Flow**: Load owner+pet → Validate date is future → Validate description → Add visit to pet → Save owner → Redirect

### Visit Loading
- **Location**: `VisitController.loadPetWithVisit()` (ModelAttribute)
- **Rules**:
  - Owner must exist (throws `IllegalArgumentException` if not)
  - Pet must exist for given owner (throws `IllegalArgumentException` if not)
  - Creates new Visit and pre-adds to pet's visit collection

## Veterinarian Directory

### Vet Listing (HTML)
- **Location**: `VetController.showVetList()`
- **Rules**:
  - Paginated display (5 vets per page)
  - All vets cached under "vets" cache key
  - Read-only access (no CRUD for vets)

### Vet Listing (JSON)
- **Location**: `VetController.showResourcesVetList()`
- **Rules**:
  - Returns all vets as JSON/XML via `Vets` wrapper class
  - Specialties sorted alphabetically per vet
  - Uses same cache as HTML listing

## Caching Logic

### Vet Cache
- **Location**: `CacheConfiguration`, `VetRepository`
- **Rules**:
  - Cache name: "vets"
  - Both `findAll()` methods are cached
  - JCache statistics enabled
  - No explicit eviction policy (relies on Caffeine defaults)
  - Cache is populated on first access

## Internationalization

### Locale Management
- **Location**: `WebConfiguration`
- **Rules**:
  - Default locale: English
  - Locale stored in HTTP session
  - Locale changed via `?lang=<code>` URL parameter
  - Supported locales: en, de, es, fa, ko, pt, ru, tr

## Related Documents

- [Workflows](workflows.md)
- [Decision Logic](decision-logic.md)
- [Error Handling](error-handling.md)
