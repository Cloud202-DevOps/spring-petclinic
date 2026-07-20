> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Workflows

## Owner Registration Workflow

**Entry Point**: `GET /owners/new` → `POST /owners/new`

```
User navigates to /owners/new
  → OwnerController.initCreationForm()
  → Renders createOrUpdateOwnerForm.html with empty Owner

User submits form
  → OwnerController.processCreationForm(owner, bindingResult)
  → Bean Validation runs (@NotBlank, @Size, @Pattern)
  → IF validation errors:
      → Re-render form with error messages
  → ELSE:
      → OwnerRepository.save(owner)
      → Flash message: "New Owner Created"
      → Redirect to /owners/{id}
```

## Owner Search Workflow

**Entry Point**: `GET /owners/find` → `GET /owners?lastName=...&page=...`

```
User navigates to /owners/find
  → OwnerController.initFindForm()
  → Renders findOwners.html

User submits search (or navigates to /owners)
  → OwnerController.processFindForm(page, owner, result, model)
  → Extract lastName (default to "" if null)
  → Query: findByLastNameStartingWith(lastName, PageRequest(page-1, 5))
  → IF no results:
      → Add "notFound" error to lastName field
      → Re-render findOwners.html
  → IF exactly 1 result:
      → Redirect to /owners/{id} (direct to detail)
  → IF multiple results:
      → Render ownersList.html with pagination (currentPage, totalPages, totalItems)
```

## Owner Edit Workflow

**Entry Point**: `GET /owners/{ownerId}/edit` → `POST /owners/{ownerId}/edit`

```
User navigates to /owners/{id}/edit
  → @ModelAttribute loads Owner from DB (or throws if not found)
  → OwnerController.initUpdateOwnerForm()
  → Renders createOrUpdateOwnerForm.html pre-filled

User submits form
  → OwnerController.processUpdateOwnerForm(owner, result, ownerId)
  → Bean Validation runs
  → IF validation errors:
      → Flash error message
      → Re-render form
  → Check owner.getId() matches ownerId from URL
  → IF mismatch:
      → Reject with "mismatch" error
      → Flash error: "Owner ID mismatch"
      → Redirect back to edit form
  → ELSE:
      → Set owner ID, save
      → Flash: "Owner Values Updated"
      → Redirect to /owners/{ownerId}
```

## Pet Creation Workflow

**Entry Point**: `GET /owners/{ownerId}/pets/new` → `POST /owners/{ownerId}/pets/new`

```
User navigates to /owners/{ownerId}/pets/new
  → @ModelAttribute loads Owner, creates new Pet
  → PetController.initCreationForm(owner, model)
  → Adds empty pet to owner
  → Renders createOrUpdatePetForm.html with pet types dropdown

User submits form
  → PetController.processCreationForm(owner, pet, result)
  → PetValidator validates (name, type, birthDate required)
  → Check duplicate name (same owner, ignoring unsaved)
  → Check birthDate not in future
  → IF errors:
      → Re-render form
  → ELSE:
      → owner.addPet(pet)
      → OwnerRepository.save(owner) [cascades pet]
      → Flash: "New Pet has been Added"
      → Redirect to /owners/{ownerId}
```

## Visit Booking Workflow

**Entry Point**: `GET /owners/{ownerId}/pets/{petId}/visits/new` → `POST ...`

```
User navigates to visit form
  → @ModelAttribute loadPetWithVisit(ownerId, petId, model)
      → Loads Owner (throws if not found)
      → Gets Pet from owner (throws if not found)
      → Creates new Visit (default date: tomorrow)
      → Adds visit to pet
      → Puts pet and owner in model
  → VisitController.initNewVisitForm()
  → Renders createOrUpdateVisitForm.html

User submits form
  → VisitController.processNewVisitForm(owner, petId, visit, result)
  → Check visit.date is after today
  → IF date not future:
      → Reject "typeMismatch.visitDate"
  → Bean Validation on description (@NotBlank)
  → IF errors:
      → Re-render form
  → ELSE:
      → owner.addVisit(petId, visit)
      → OwnerRepository.save(owner) [cascades visit]
      → Flash: "Your visit has been booked"
      → Redirect to /owners/{ownerId}
```

## Vet Directory Workflow

**Entry Point**: `GET /vets.html` or `GET /vets`

```
User navigates to /vets.html
  → VetController.showVetList(page, model)
  → findPaginated(page): PageRequest(page-1, 5)
  → VetRepository.findAll(pageable) [CACHED]
  → Render vets/vetList.html with pagination

OR

API client requests GET /vets
  → VetController.showResourcesVetList()
  → VetRepository.findAll() [CACHED]
  → Returns Vets wrapper as JSON/XML (@ResponseBody)
```

## Related Documents

- [Business Logic](business-logic.md)
- [Decision Logic](decision-logic.md)
- [Error Handling](error-handling.md)
