# Reference - API Reference

## Web Endpoints

### Owner Endpoints (OwnerController)

| Method | URL | Handler | Description |
|--------|-----|---------|-------------|
| GET | `/owners/new` | `initCreationForm()` | Display owner creation form |
| POST | `/owners/new` | `processCreationForm(@Valid Owner, BindingResult, RedirectAttributes)` | Create new owner |
| GET | `/owners/find` | `initFindForm()` | Display owner search form |
| GET | `/owners?page=1` | `processFindForm(int page, Owner, BindingResult, Model)` | Search owners by last name |
| GET | `/owners/{ownerId}` | `showOwner(int ownerId)` | Display owner details |
| GET | `/owners/{ownerId}/edit` | `initUpdateOwnerForm()` | Display owner edit form |
| POST | `/owners/{ownerId}/edit` | `processUpdateOwnerForm(@Valid Owner, BindingResult, int ownerId, RedirectAttributes)` | Update owner |

### Pet Endpoints (PetController)
**Base path**: `/owners/{ownerId}`

| Method | URL | Handler | Description |
|--------|-----|---------|-------------|
| GET | `/owners/{ownerId}/pets/new` | `initCreationForm(Owner, ModelMap)` | Display pet creation form |
| POST | `/owners/{ownerId}/pets/new` | `processCreationForm(Owner, @Valid Pet, BindingResult, RedirectAttributes)` | Create new pet |
| GET | `/owners/{ownerId}/pets/{petId}/edit` | `initUpdateForm()` | Display pet edit form |
| POST | `/owners/{ownerId}/pets/{petId}/edit` | `processUpdateForm(Owner, @Valid Pet, BindingResult, RedirectAttributes)` | Update pet |

### Visit Endpoints (VisitController)

| Method | URL | Handler | Description |
|--------|-----|---------|-------------|
| GET | `/owners/{ownerId}/pets/{petId}/visits/new` | `initNewVisitForm()` | Display visit form |
| POST | `/owners/{ownerId}/pets/{petId}/visits/new` | `processNewVisitForm(Owner, int petId, @Valid Visit, BindingResult, RedirectAttributes)` | Create visit |

### Veterinarian Endpoints (VetController)

| Method | URL | Handler | Response |
|--------|-----|---------|----------|
| GET | `/vets.html?page=1` | `showVetList(int page, Model)` | HTML (paginated) |
| GET | `/vets` | `showResourcesVetList()` | JSON/XML (`@ResponseBody`) |

### System Endpoints

| Method | URL | Handler | Description |
|--------|-----|---------|-------------|
| GET | `/` | `WelcomeController.welcome()` | Welcome page |
| GET | `/oups` | `CrashController.triggerException()` | Error demo (throws RuntimeException) |

### Spring Boot Actuator Endpoints

| URL | Description |
|-----|-------------|
| `/actuator` | Actuator discovery |
| `/actuator/health` | Application health |
| `/actuator/info` | Build and git info |
| `/actuator/metrics` | Application metrics |
| `/actuator/env` | Environment properties |
| `/actuator/configprops` | Configuration properties |
| `/actuator/beans` | Spring beans |
| `/actuator/mappings` | Request mappings |
| `/actuator/sbom` | Software Bill of Materials |

**Note**: All actuator endpoints are exposed (`management.endpoints.web.exposure.include=*`).

## Model Attributes (Populated per Request)

| Controller | Attribute | Source |
|-----------|-----------|--------|
| OwnerController | `owner` | `findOwner()` - loaded from DB or new |
| PetController | `types` | `populatePetTypes()` - all PetType records |
| PetController | `owner` | `findOwner()` - loaded from DB |
| PetController | `pet` | `findPet()` - loaded from owner or new |
| VisitController | `visit` | `loadPetWithVisit()` - new Visit added to pet |
| VisitController | `minVisitDate` | `minVisitDate()` - tomorrow's date |

## Related Documentation

- [Program Structure](program-structure.md)
- [Interfaces](interfaces.md)
- [Data Models](data-models.md)
- [Modules](modules.md)
