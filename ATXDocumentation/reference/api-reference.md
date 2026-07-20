# API Reference

## Web Endpoints

### Owner Endpoints

| Method | Path | Controller | Description |
|--------|------|-----------|-------------|
| GET | `/owners/new` | `OwnerController.initCreationForm()` | Display owner creation form |
| POST | `/owners/new` | `OwnerController.processCreationForm()` | Submit new owner |
| GET | `/owners/find` | `OwnerController.initFindForm()` | Display owner search form |
| GET | `/owners` | `OwnerController.processFindForm()` | Search owners by last name (paginated) |
| GET | `/owners/{ownerId}` | `OwnerController.showOwner()` | Display owner details |
| GET | `/owners/{ownerId}/edit` | `OwnerController.initUpdateOwnerForm()` | Display owner edit form |
| POST | `/owners/{ownerId}/edit` | `OwnerController.processUpdateOwnerForm()` | Submit owner update |

### Pet Endpoints

| Method | Path | Controller | Description |
|--------|------|-----------|-------------|
| GET | `/owners/{ownerId}/pets/new` | `PetController.initCreationForm()` | Display pet creation form |
| POST | `/owners/{ownerId}/pets/new` | `PetController.processCreationForm()` | Submit new pet |
| GET | `/owners/{ownerId}/pets/{petId}/edit` | `PetController.initUpdateForm()` | Display pet edit form |
| POST | `/owners/{ownerId}/pets/{petId}/edit` | `PetController.processUpdateForm()` | Submit pet update |

### Visit Endpoints

| Method | Path | Controller | Description |
|--------|------|-----------|-------------|
| GET | `/owners/{ownerId}/pets/{petId}/visits/new` | `VisitController.initNewVisitForm()` | Display visit form |
| POST | `/owners/{ownerId}/pets/{petId}/visits/new` | `VisitController.processNewVisitForm()` | Submit new visit |

### Vet Endpoints

| Method | Path | Controller | Description |
|--------|------|-----------|-------------|
| GET | `/vets.html` | `VetController.showVetList()` | HTML paginated vet list |
| GET | `/vets` | `VetController.showResourcesVetList()` | JSON vet list (`@ResponseBody`) |

### System Endpoints

| Method | Path | Controller | Description |
|--------|------|-----------|-------------|
| GET | `/` | `WelcomeController.welcome()` | Home page |
| GET | `/oups` | `CrashController.triggerException()` | Error demo (throws RuntimeException) |

### Actuator Endpoints (Auto-configured)

| Path | Description |
|------|-------------|
| `/actuator` | Actuator index |
| `/actuator/health` | Application health |
| `/actuator/info` | Build info |
| `/actuator/metrics` | Metrics |
| `/livez` | Kubernetes liveness probe |
| `/readyz` | Kubernetes readiness probe |

**Note**: `management.endpoints.web.exposure.include=*` exposes all actuator endpoints.

## Request/Response Examples

### GET /owners?lastName=Davis&page=0
**Response**: HTML page with paginated owner list matching "Davis*"

### GET /vets (JSON)
**Response**:
```json
{
  "vetList": [
    {
      "id": 1,
      "firstName": "James",
      "lastName": "Carter",
      "specialties": [],
      "nrOfSpecialties": 0
    },
    {
      "id": 2,
      "firstName": "Helen",
      "lastName": "Leary",
      "specialties": [{"id": 1, "name": "radiology"}],
      "nrOfSpecialties": 1
    }
  ]
}
```

## Query Parameters

| Endpoint | Parameter | Type | Description |
|----------|-----------|------|-------------|
| GET /owners | `lastName` | String | Last name prefix filter |
| GET /owners | `page` | int | Page number (0-based, size=5) |
| GET /vets.html | `page` | int | Page number (1-based, size=5) |
| Any endpoint | `lang` | String | Locale code (e.g., "de", "es") |

## Cross-References

- [Interfaces](interfaces.md) - Repository contracts
- [Data Models](data-models.md) - Entity definitions
- [Workflows](../behavior/workflows.md) - Process flows
