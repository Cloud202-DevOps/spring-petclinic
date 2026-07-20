> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Workflows

## Owner Management Workflow

### Find and View Owner
```
User navigates to /owners/find
  → GET /owners/find → displays search form
  → GET /owners?lastName=X&page=1
    → Query: findByLastNameStartingWith(X, page)
    → IF empty → show "not found" error on form
    → IF single result → redirect to /owners/{id}
    → IF multiple → show paginated list
  → GET /owners/{id} → show owner details with pets/visits
```

### Create Owner
```
GET /owners/new → display empty form
POST /owners/new
  → Validate (firstName, lastName, address, city, telephone)
  → IF errors → re-display form with error flash
  → Save owner → redirect /owners/{id} with success flash
```

### Update Owner
```
GET /owners/{ownerId}/edit → display pre-filled form
POST /owners/{ownerId}/edit
  → Validate fields
  → Check owner.id == ownerId (path)
  → IF mismatch → reject and redirect back
  → Save → redirect /owners/{ownerId} with success flash
```

## Pet Management Workflow

### Add Pet to Owner
```
GET /owners/{ownerId}/pets/new → display pet form (types loaded)
POST /owners/{ownerId}/pets/new
  → Check duplicate name (case-insensitive within owner)
  → Check birthDate not in future
  → Validate (name, type, birthDate via PetValidator)
  → IF errors → re-display form
  → Add pet to owner → save owner (cascade) → redirect /owners/{ownerId}
```

### Edit Pet
```
GET /owners/{ownerId}/pets/{petId}/edit → display pre-filled pet form
POST /owners/{ownerId}/pets/{petId}/edit
  → Check duplicate name (different pet ID)
  → Check birthDate not in future
  → Validate via PetValidator
  → IF errors → re-display form
  → Update existing pet fields → save owner (cascade)
```

## Visit Management Workflow

### Schedule Visit
```
GET /owners/{ownerId}/pets/{petId}/visits/new
  → Load owner (throw if not found)
  → Load pet from owner (throw if not found)
  → Create Visit with default date (tomorrow)
  → Display visit form with previous visits

POST /owners/{ownerId}/pets/{petId}/visits/new
  → Validate date is in future
  → Validate description is not blank
  → IF errors → re-display form
  → Add visit to pet via owner → save → redirect /owners/{ownerId}
```

## Veterinarian Viewing Workflow

### View Vets (HTML)
```
GET /vets.html?page=1
  → VetRepository.findAll(pageable) (cached)
  → Display paginated table with specialties
```

### View Vets (JSON)
```
GET /vets
  → VetRepository.findAll() (cached)
  → Return Vets wrapper as JSON/XML
```

## Related Documentation

- [Business Logic](business-logic.md)
- [Decision Logic](decision-logic.md)
- [Error Handling](error-handling.md)
