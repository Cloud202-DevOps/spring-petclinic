# API Reference

## Web Endpoints

### Owner Endpoints

#### GET /owners/new
- **Controller**: `OwnerController.initCreationForm()`
- **Response**: HTML form (createOrUpdateOwnerForm view)
- **Model Attributes**: `owner` (new empty Owner)

#### POST /owners/new
- **Controller**: `OwnerController.processCreationForm()`
- **Request Body**: Form-encoded Owner fields (firstName, lastName, address, city, telephone)
- **Validation**: `@Valid` Bean Validation
- **Success Response**: 302 redirect to `/owners/{id}`
- **Error Response**: Re-renders form with validation messages

#### GET /owners?page={page}
- **Controller**: `OwnerController.processFindForm()`
- **Parameters**: `page` (int, default 1), `lastName` (from Owner model binding)
- **Response**: HTML (ownersList or redirect)
- **Pagination**: 5 items per page

#### GET /owners/{ownerId}
- **Controller**: `OwnerController.showOwner()`
- **Path Variables**: `ownerId` (int)
- **Response**: HTML (ownerDetails view)
- **Error**: 500 if owner not found (IllegalArgumentException)

#### GET /owners/{ownerId}/edit
- **Controller**: `OwnerController.initUpdateOwnerForm()`
- **Response**: HTML form pre-filled with owner data

#### POST /owners/{ownerId}/edit
- **Controller**: `OwnerController.processUpdateOwnerForm()`
- **Request Body**: Form-encoded Owner fields
- **Success Response**: 302 redirect to `/owners/{ownerId}`

### Pet Endpoints

#### GET /owners/{ownerId}/pets/new
- **Controller**: `PetController.initCreationForm()`
- **Response**: HTML form with pet types dropdown
- **Model Attributes**: `types` (all PetTypes), `owner`, `pet` (new)

#### POST /owners/{ownerId}/pets/new
- **Controller**: `PetController.processCreationForm()`
- **Request Body**: Form-encoded Pet fields (name, birthDate, type)
- **Custom Validation**: PetValidator + duplicate name check + future date check
- **Success Response**: 302 redirect to `/owners/{ownerId}`

#### GET /owners/{ownerId}/pets/{petId}/edit
- **Controller**: `PetController.initUpdateForm()`
- **Response**: HTML form pre-filled with pet data

#### POST /owners/{ownerId}/pets/{petId}/edit
- **Controller**: `PetController.processUpdateForm()`
- **Success Response**: 302 redirect to `/owners/{ownerId}`

### Visit Endpoints

#### GET /owners/{ownerId}/pets/{petId}/visits/new
- **Controller**: `VisitController.initNewVisitForm()`
- **Response**: HTML form
- **Model Attributes**: `visit` (new, date=tomorrow), `pet`, `owner`, `minVisitDate`

#### POST /owners/{ownerId}/pets/{petId}/visits/new
- **Controller**: `VisitController.processNewVisitForm()`
- **Request Body**: Form-encoded Visit fields (date, description)
- **Validation**: date must be future, description non-blank
- **Success Response**: 302 redirect to `/owners/{ownerId}`

### Vet Endpoints

#### GET /vets.html?page={page}
- **Controller**: `VetController.showVetList()`
- **Parameters**: `page` (int, default 1)
- **Response**: HTML (vetList view with pagination)
- **Caching**: Results cached under "vets" key

#### GET /vets
- **Controller**: `VetController.showResourcesVetList()`
- **Response**: JSON (Vets object with vetList array)
- **Content-Type**: `application/json` (via @ResponseBody)
- **Caching**: Results cached under "vets" key

**Sample Response**:
```json
{
  "vetList": [
    {
      "id": 1,
      "firstName": "James",
      "lastName": "Carter",
      "specialties": []
    },
    {
      "id": 2,
      "firstName": "Helen",
      "lastName": "Leary",
      "specialties": [{"id": 1, "name": "radiology"}]
    }
  ]
}
```

### System Endpoints

#### GET /
- **Controller**: `WelcomeController.welcome()`
- **Response**: HTML (welcome view)

#### GET /oups
- **Controller**: `CrashController.triggerException()`
- **Response**: Always throws RuntimeException → error.html

### Actuator Endpoints (Spring Boot Actuator)

All endpoints exposed via `management.endpoints.web.exposure.include=*`:

| Endpoint | Purpose |
|----------|---------|
| GET /actuator/health | Application health status |
| GET /actuator/info | Build and git info |
| GET /actuator/metrics | Application metrics |
| GET /actuator/env | Environment properties |
| GET /actuator/beans | Spring bean listing |
| GET /actuator/caches | Cache statistics |
| GET /actuator/sbom | Software Bill of Materials |

## Repository Query Methods

### OwnerRepository
```java
Page<Owner> findByLastNameStartingWith(String lastName, Pageable pageable);
Optional<Owner> findById(Integer id);
// Inherited: save(), findAll(), deleteById(), count(), existsById()
```

### PetTypeRepository
```java
@Query("SELECT ptype FROM PetType ptype ORDER BY ptype.name")
List<PetType> findPetTypes();
```

### VetRepository
```java
@Cacheable("vets") Collection<Vet> findAll();
@Cacheable("vets") Page<Vet> findAll(Pageable pageable);
```

## Related Documents

- [Interfaces](interfaces.md)
- [Data Models](data-models.md)
- [Workflows](../behavior/workflows.md)
