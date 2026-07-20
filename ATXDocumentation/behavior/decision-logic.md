> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Decision Logic

## Owner Search Decision Tree

```
INPUT: lastName (from form), page (default 1)

IF lastName is null → set to "" (match all)

results = findByLastNameStartingWith(lastName, page)

IF results.isEmpty() → REJECT "notFound" on lastName field → show search form
IF results.totalElements == 1 → REDIRECT to /owners/{single_result_id}
IF results.totalElements > 1 → SHOW paginated list
```

**Location**: `OwnerController.processFindForm()` lines 80-100

## Owner ID Validation Decision Tree

```
INPUT: owner (from form), ownerId (from URL path)

IF owner.getId() != ownerId:
  → REJECT "mismatch" on id field
  → FLASH error "Owner ID mismatch. Please try again."
  → REDIRECT to edit form
ELSE:
  → SET owner.id = ownerId
  → SAVE owner
  → REDIRECT to detail page
```

**Location**: `OwnerController.processUpdateOwnerForm()` lines 105-115

## Pet Name Duplicate Detection

### On Creation:
```
INPUT: pet (from form), owner (from DB)

IF pet.name has text AND pet.isNew() AND owner.getPet(pet.name, ignoreNew=true) != null:
  → REJECT "duplicate" on name field ("already exists")
```

### On Update:
```
INPUT: pet (from form), owner (from DB)

IF pet.name has text:
  existingPet = owner.getPet(pet.name, ignoreNew=false)
  IF existingPet != null AND existingPet.id != pet.id:
    → REJECT "duplicate" on name field ("already exists")
```

**Location**: `PetController.processCreationForm()`, `PetController.processUpdateForm()`

## Pet Validation Decision Tree (PetValidator)

```
INPUT: Pet object

IF name is blank → REJECT "required" on name
IF pet.isNew() AND type is null → REJECT "required" on type
IF birthDate is null → REJECT "required" on birthDate
```

**Location**: `PetValidator.validate()`

## Birth Date Validation

```
INPUT: pet.birthDate

IF birthDate != null AND birthDate.isAfter(LocalDate.now()):
  → REJECT "typeMismatch.birthDate" on birthDate field
```

**Location**: `PetController.processCreationForm()`, `PetController.processUpdateForm()`

## Visit Date Validation

```
INPUT: visit.date

IF date != null AND NOT date.isAfter(LocalDate.now()):
  → REJECT "typeMismatch.visitDate" on date field
```

**Location**: `VisitController.processNewVisitForm()`

## Owner Model Attribute Resolution

```
INPUT: ownerId (path variable, optional)

IF ownerId is null → RETURN new Owner()
ELSE → RETURN owners.findById(ownerId).orElseThrow(IllegalArgumentException)
```

**Location**: `OwnerController.findOwner()`

## Pet Model Attribute Resolution

```
INPUT: ownerId (required), petId (optional)

IF petId is null → RETURN new Pet()
ELSE:
  owner = owners.findById(ownerId).orElseThrow()
  RETURN owner.getPet(petId)
```

**Location**: `PetController.findPet()`

## Pet Update Logic

```
INPUT: owner, pet (with updated fields)

existingPet = owner.getPet(pet.id)
IF existingPet != null:
  → UPDATE existingPet.name, birthDate, type
ELSE:
  → owner.addPet(pet) [add as new]
→ SAVE owner
```

**Location**: `PetController.updatePetDetails()`

## Owner.addPet() Logic

```
INPUT: pet

IF pet.isNew() (id is null):
  → ADD pet to pets list
ELSE:
  → DO NOTHING (pet already persisted)
```

**Location**: `Owner.addPet()`

## PetType Parsing Logic

```
INPUT: text (String from form)

FOR each PetType in repository:
  IF type.name equals text → RETURN type
THROW ParseException("type not found: " + text)
```

**Location**: `PetTypeFormatter.parse()`

## Related Documents

- [Business Logic](business-logic.md)
- [Workflows](workflows.md)
- [Error Handling](error-handling.md)
