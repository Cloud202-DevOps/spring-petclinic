> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Workflows

## Workflow 1: Owner Registration

**Entry Point**: `GET /owners/new` → `POST /owners/new`

```
User navigates to /owners/new
  → Display empty owner form
  → User fills: firstName, lastName, address, city, telephone
  → POST /owners/new
    → Validate owner fields (Bean Validation)
    → IF validation errors:
        → Flash error message
        → Redisplay form with errors
    → ELSE:
        → Save owner to database
        → Flash "New Owner Created" message
        → Redirect to /owners/{id}
```

## Workflow 2: Owner Search and Listing

**Entry Point**: `GET /owners/find` → `GET /owners?lastName=X&page=N`

```
User navigates to /owners/find
  → Display search form
  → User enters last name (or leaves blank)
  → GET /owners?lastName=X&page=1
    → Search owners by last name prefix (or all if blank)
    → IF no results:
        → Show "not found" error on search form
    → IF exactly 1 result:
        → Redirect to /owners/{id} (owner detail)
    → IF multiple results:
        → Display paginated owner list (5 per page)
```

## Workflow 3: Owner Update

**Entry Point**: `GET /owners/{ownerId}/edit` → `POST /owners/{ownerId}/edit`

```
User navigates to /owners/{ownerId}/edit
  → Load owner from database (via @ModelAttribute)
  → Display pre-filled owner form
  → User modifies fields
  → POST /owners/{ownerId}/edit
    → Validate owner fields
    → Verify owner ID matches path variable
    → IF validation errors OR ID mismatch:
        → Flash error message
        → Redisplay form
    → ELSE:
        → Save updated owner
        → Flash "Owner Values Updated"
        → Redirect to /owners/{ownerId}
```

## Workflow 4: Pet Registration

**Entry Point**: `GET /owners/{ownerId}/pets/new` → `POST /owners/{ownerId}/pets/new`

```
User navigates to pet creation form
  → Load owner from database
  → Create empty Pet, add to owner
  → Display pet form with type dropdown
  → User fills: name, birthDate, type
  → POST /owners/{ownerId}/pets/new
    → Check duplicate name (case-insensitive among owner's pets)
    → Check birthDate not in future
    → IF errors:
        → Redisplay form
    → ELSE:
        → Add pet to owner
        → Save owner (cascade saves pet)
        → Flash "New Pet has been Added"
        → Redirect to /owners/{ownerId}
```

## Workflow 5: Pet Update

**Entry Point**: `GET /owners/{ownerId}/pets/{petId}/edit` → `POST /owners/{ownerId}/pets/{petId}/edit`

```
User navigates to pet edit form
  → Load owner and pet from database
  → Display pre-filled pet form
  → User modifies: name, birthDate, type
  → POST /owners/{ownerId}/pets/{petId}/edit
    → Check duplicate name (different pet ID)
    → Check birthDate not in future
    → IF errors:
        → Redisplay form
    → ELSE:
        → Update existing pet properties in-place
        → Save owner
        → Flash "Pet details has been edited"
        → Redirect to /owners/{ownerId}
```

## Workflow 6: Visit Creation

**Entry Point**: `GET /owners/{ownerId}/pets/{petId}/visits/new` → `POST /owners/{ownerId}/pets/{petId}/visits/new`

```
User navigates to visit form
  → Load owner and pet from database
  → Create new Visit (default date: tomorrow)
  → Add visit to pet
  → Display visit form (date, description)
  → User fills: date, description
  → POST /owners/{ownerId}/pets/{petId}/visits/new
    → Validate date is in future (after today)
    → Validate description not blank
    → IF errors:
        → Redisplay form
    → ELSE:
        → Add visit to owner's pet
        → Save owner (cascade saves visit)
        → Flash "Your visit has been booked"
        → Redirect to /owners/{ownerId}
```

## Workflow 7: Vet Listing

**Entry Point**: `GET /vets.html` (HTML) or `GET /vets` (JSON/XML)

```
HTML View:
  → GET /vets.html?page=N
  → Query all vets paginated (5 per page, cached)
  → Display vet list with specialties

REST Endpoint:
  → GET /vets
  → Query all vets (cached)
  → Return Vets XML/JSON wrapper
```

## Cross-References

- [Business Logic](business-logic.md)
- [Decision Logic](decision-logic.md)
- [Error Handling](error-handling.md)
- [Components](../architecture/components.md)
