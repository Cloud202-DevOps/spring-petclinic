> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Decision Logic

## OwnerController Decision Points

### Owner Search Result Routing (`processFindForm`)
```
Input: lastName (from form), page number
    │
    ▼
results = ownerRepository.findByLastNameStartingWith(lastName, pageable)
    │
    ├── results.isEmpty() == true
    │   └── Add field error "not found" → return findOwners view
    │
    ├── results.getTotalElements() == 1
    │   └── Redirect to /owners/{singleOwner.id}
    │
    └── results.getTotalElements() > 1
        └── Add results to model → return ownersList view
```

### Owner Update ID Validation (`processUpdateOwnerForm`)
```
Input: ownerId (from path), owner.id (from form)
    │
    ├── owner.id != ownerId
    │   └── Add redirect flash error "mismatch" → redirect to /owners/{ownerId}/edit
    │
    └── owner.id == ownerId (or null → set to ownerId)
        │
        ├── Binding errors exist → return form view
        │
        └── No errors → save owner → redirect to /owners/{ownerId}
```

### FindOwner by ID (`@ModelAttribute("owner")`)
```
Input: ownerId path variable (nullable)
    │
    ├── ownerId == null
    │   └── Return new Owner() (for create forms)
    │
    └── ownerId != null
        │
        ├── Found in repository → return owner
        │
        └── Not found → throw IllegalArgumentException
```

## PetController Decision Points

### Pet Name Duplicate Check (`processCreationForm` / `processUpdateForm`)
```
Input: pet.name, owner.pets collection, current pet (for update)
    │
    ▼
Existing pet with same name (case-insensitive)?
    │
    ├── For creation: check if any existing pet has same name AND is not new
    │   └── Yes → reject "duplicate" error on name field
    │
    └── For update: check if any OTHER pet has same name AND is not new
        └── Yes → reject "duplicate" error on name field
```

### Pet Birth Date Validation
```
Input: pet.birthDate
    │
    ├── birthDate is after today
    │   └── Reject "typeMismatch.birthDate" error
    │
    └── birthDate is today or past → valid
```

### PetValidator Decision Tree
```
Input: Pet object
    │
    ├── name is empty/blank?
    │   └── Yes → reject "required" error on name
    │
    ├── pet.isNew() AND type is null?
    │   └── Yes → reject "required" error on type
    │
    └── birthDate is null?
        └── Yes → reject "required" error on birthDate
```

## VisitController Decision Points

### Visit Date Validation (`processNewVisitForm`)
```
Input: visit.date
    │
    ├── visit.date is before minDate (tomorrow)
    │   └── Reject "typeMismatch.date" error
    │
    └── visit.date is tomorrow or later → valid
```

## VetController Decision Points

### Vet Display Format
```
Input: request path
    │
    ├── GET /vets.html → return "vets/vetList" Thymeleaf view (HTML)
    │
    └── GET /vets → return Vets object as @ResponseBody (JSON/XML)
```

## WebConfiguration Decision Points

### Locale Resolution
```
Input: HTTP request
    │
    ├── Request has "lang" parameter?
    │   └── Yes → update session locale to parameter value
    │
    └── No "lang" parameter
        │
        ├── Session has locale set?
        │   └── Yes → use session locale
        │
        └── No session locale → use default (English)
```

## Cross-References

- [Business Logic](business-logic.md) - Validation rules
- [Workflows](workflows.md) - Process flows
- [Error Handling](error-handling.md) - Exception patterns
