> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Decision Logic

## Owner Search Decision Tree

```
Input: lastName parameter, page number

IF lastName is null → set to ""
Query owners by lastName prefix (paginated, size 5)
  ├── IF results empty → reject "lastName" with "not found", return findOwners form
  ├── IF results count == 1 → redirect to /owners/{id} (single owner detail)
  └── IF results count > 1 → display paginated owners list
```

## Owner Update ID Validation

```
Input: form-submitted owner, URL ownerId

IF owner.id != ownerId
  → reject "id" field with "mismatch"
  → flash "Owner ID mismatch" error
  → redirect back to edit form
ELSE
  → set owner.id = ownerId
  → save owner
```

## Pet Name Duplicate Check (Creation)

```
Input: pet with name, owner

IF pet.name has text AND pet.isNew() AND owner.getPet(name, ignoreNew=true) != null
  → reject "name" with "duplicate: already exists"
```

## Pet Name Duplicate Check (Update)

```
Input: pet with name, owner

IF pet.name has text
  existing = owner.getPet(name, ignoreNew=false)
  IF existing != null AND existing.id != pet.id
    → reject "name" with "duplicate: already exists"
```

## Pet Birth Date Validation

```
Input: pet.birthDate

IF birthDate != null AND birthDate.isAfter(LocalDate.now())
  → reject "birthDate" with "typeMismatch.birthDate"
```

## Visit Date Validation

```
Input: visit.date

IF date != null AND !date.isAfter(LocalDate.now())
  → reject "date" with "typeMismatch.visitDate"

Note: Visit dates must be in the future (after today)
```

## PetValidator Decision Logic

```
Input: Pet object

IF name is blank → reject "name" with "required"
IF pet.isNew() AND type is null → reject "type" with "required"
IF birthDate is null → reject "birthDate" with "required"
```

## Pet Lookup by Name (Owner.getPet)

```
Input: name, ignoreNew flag

FOR each pet in owner.pets:
  IF pet.name equalsIgnoreCase(name)
    IF !ignoreNew OR !pet.isNew()
      → return pet
RETURN null
```

## PetType Parsing (PetTypeFormatter.parse)

```
Input: text (type name)

Load all pet types from repository
FOR each type:
  IF type.name equals text → return type
THROW ParseException("type not found: " + text)
```

## Related Documentation

- [Business Logic](business-logic.md)
- [Workflows](workflows.md)
- [Error Handling](error-handling.md)
