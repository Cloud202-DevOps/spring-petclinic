> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Workflows

## Owner Registration Workflow

```
User navigates to /owners/new
    │
    ▼
GET /owners/new → initCreationForm()
    │ Returns empty Owner form
    ▼
User fills form and submits
    │
    ▼
POST /owners/new → processCreationForm(@Valid Owner)
    │
    ├── Validation fails → Return form with errors
    │
    └── Validation passes
        │
        ▼
    OwnerRepository.save(owner)
        │
        ▼
    Redirect to /owners/{id} (owner detail page)
```

## Owner Search Workflow

```
User navigates to /owners/find
    │
    ▼
GET /owners/find → initFindForm()
    │ Returns search form
    ▼
User enters last name and submits
    │
    ▼
GET /owners?lastName={name}&page={n} → processFindForm()
    │
    ├── No results found → Return form with "not found" error
    │
    ├── Exactly 1 result → Redirect to /owners/{id}
    │
    └── Multiple results → Display paginated ownersList view (page size 5)
```

## Pet Registration Workflow

```
User clicks "Add Pet" on owner detail page
    │
    ▼
GET /owners/{ownerId}/pets/new → initCreationForm()
    │ Returns pet form with type dropdown
    ▼
User fills form and submits
    │
    ▼
POST /owners/{ownerId}/pets/new → processCreationForm()
    │
    ├── PetValidator fails → Return form with errors
    │
    ├── Duplicate name detected → Return form with "already exists" error
    │
    ├── Birth date in future → Return form with "must be past/present" error
    │
    └── All valid
        │
        ▼
    Owner.addPet(pet) → OwnerRepository.save(owner) [cascades]
        │
        ▼
    Redirect to /owners/{ownerId} (owner detail page)
```

## Visit Scheduling Workflow

```
User clicks "Add Visit" on owner detail page
    │
    ▼
GET /owners/{ownerId}/pets/{petId}/visits/new → initNewVisitForm()
    │ Creates Visit with default date = tomorrow
    │ Returns visit form showing pet info + previous visits
    ▼
User fills date and description, submits
    │
    ▼
POST /owners/{ownerId}/pets/{petId}/visits/new → processNewVisitForm()
    │
    ├── Description blank → Return form with validation error
    │
    ├── Visit date not in future → Return form with "must be future" error
    │
    └── All valid
        │
        ▼
    Owner.addVisit(petId, visit) → OwnerRepository.save(owner) [cascades]
        │
        ▼
    Redirect to /owners/{ownerId} (owner detail page)
```

## Vet Display Workflow

```
User navigates to /vets.html
    │
    ▼
GET /vets.html?page={n} → showVetList()
    │
    ▼
VetRepository.findAll(pageable) [checked in @Cacheable "vets"]
    │
    ├── Cache hit → Return cached page
    │
    └── Cache miss → Query database → Cache result
        │
        ▼
    Return paginated vetList view with specialties
```

## Error Handling Workflow

```
User navigates to /oups
    │
    ▼
GET /oups → CrashController.triggerException()
    │ Throws RuntimeException
    ▼
Spring Boot error handling
    │
    ▼
Renders error.html template with status code and message
```

## Cross-References

- [Business Logic](business-logic.md) - Validation rules
- [Decision Logic](decision-logic.md) - Branching conditions
- [Error Handling](error-handling.md) - Exception patterns
