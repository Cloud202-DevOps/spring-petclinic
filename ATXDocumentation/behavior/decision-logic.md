> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Decision Logic

## OwnerController Decisions

### Owner Lookup (findOwner @ModelAttribute)
```
IF ownerId is null:
  → Return new empty Owner
ELSE:
  → Query database by ID
  → IF not found: throw IllegalArgumentException
  → ELSE: return Owner
```

### Owner Search Result Routing (processFindForm)
```
IF lastName is null:
  → Set to empty string (broadest search)

Query owners by lastName prefix (paginated)

IF results.isEmpty():
  → Reject "lastName" with "notFound"
  → Return to findOwners form
ELSE IF results.totalElements == 1:
  → Redirect to single owner detail page
ELSE:
  → Display paginated results list
```

### Owner Update ID Verification (processUpdateOwnerForm)
```
IF owner.getId() != ownerId (path variable):
  → Reject "id" with "mismatch"
  → Flash error "Owner ID mismatch"
  → Redirect back to edit form
```

## PetController Decisions

### Pet Lookup (findPet @ModelAttribute)
```
IF petId is null:
  → Return new empty Pet
ELSE:
  → Load owner by ownerId (throw if not found)
  → Return owner.getPet(petId)
```

### Pet Name Duplicate Check (processCreationForm)
```
IF pet.name has text AND pet is new AND owner already has pet with same name (ignoring new):
  → Reject "name" with "duplicate"
```

### Pet Birth Date Validation
```
IF pet.birthDate is after today:
  → Reject "birthDate" with "typeMismatch.birthDate"
```

### Pet Update Logic (updatePetDetails)
```
Get existing pet by ID from owner
IF existing pet found:
  → Update name, birthDate, type in-place
ELSE:
  → Add pet to owner (handles edge case)
Save owner (cascades)
```

## VisitController Decisions

### Visit Date Validation (processNewVisitForm)
```
IF visit.date is NOT after today:
  → Reject "date" with "typeMismatch.visitDate"
```

### Pet Existence Check (loadPetWithVisit)
```
Load owner by ownerId (throw if not found)
Get pet from owner by petId
IF pet is null:
  → Throw IllegalArgumentException
```

## PetValidator Decisions

```
IF name is blank:
  → Reject "name" as "required"
IF pet is new AND type is null:
  → Reject "type" as "required"
IF birthDate is null:
  → Reject "birthDate" as "required"
```

## Owner Entity Decisions

### addPet(pet)
```
IF pet.isNew() (id is null):
  → Add to pets list
ELSE:
  → Do nothing (pet already persisted)
```

### getPet(name, ignoreNew)
```
FOR each pet in owner's pets:
  IF pet.name matches (case-insensitive):
    IF ignoreNew is false OR pet is not new:
      → Return pet
Return null
```

## Cross-References

- [Business Logic](business-logic.md)
- [Workflows](workflows.md)
- [Error Handling](error-handling.md)
