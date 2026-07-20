# API Reference

## Web Endpoints (Spring MVC Controllers)

### WelcomeController

| Method | URL | HTTP | Response |
|--------|-----|------|----------|
| welcome | `/` | GET | Renders `welcome.html` |

### OwnerController

| Method | URL | HTTP | Response |
|--------|-----|------|----------|
| initCreationForm | `/owners/new` | GET | Renders owner create form |
| processCreationForm | `/owners/new` | POST | Creates owner, redirects to detail |
| initFindForm | `/owners/find` | GET | Renders search form |
| processFindForm | `/owners?page=N` | GET | Search/list owners (paginated) |
| initUpdateOwnerForm | `/owners/{ownerId}/edit` | GET | Renders owner edit form |
| processUpdateOwnerForm | `/owners/{ownerId}/edit` | POST | Updates owner, redirects to detail |
| showOwner | `/owners/{ownerId}` | GET | Renders owner detail page |

### PetController (scoped under `/owners/{ownerId}`)

| Method | URL | HTTP | Response |
|--------|-----|------|----------|
| initCreationForm | `/owners/{ownerId}/pets/new` | GET | Renders pet create form |
| processCreationForm | `/owners/{ownerId}/pets/new` | POST | Creates pet, redirects to owner |
| initUpdateForm | `/owners/{ownerId}/pets/{petId}/edit` | GET | Renders pet edit form |
| processUpdateForm | `/owners/{ownerId}/pets/{petId}/edit` | POST | Updates pet, redirects to owner |

### VisitController

| Method | URL | HTTP | Response |
|--------|-----|------|----------|
| initNewVisitForm | `/owners/{ownerId}/pets/{petId}/visits/new` | GET | Renders visit form |
| processNewVisitForm | `/owners/{ownerId}/pets/{petId}/visits/new` | POST | Creates visit, redirects to owner |

### VetController

| Method | URL | HTTP | Response |
|--------|-----|------|----------|
| showVetList | `/vets.html?page=N` | GET | Renders paginated vet list HTML |
| showResourcesVetList | `/vets` | GET | Returns `Vets` as JSON/XML |

### CrashController

| Method | URL | HTTP | Response |
|--------|-----|------|----------|
| triggerException | `/oups` | GET | Throws RuntimeException (error demo) |

## Actuator Endpoints

All Spring Boot Actuator endpoints are exposed:
- `GET /actuator` - HAL links to all endpoints
- `GET /actuator/health` - Health status
- `GET /actuator/info` - Build info + git info
- `GET /actuator/metrics` - Application metrics
- `GET /actuator/caches` - Cache statistics
- `GET /actuator/sbom` - CycloneDX SBOM
- (All other standard Actuator endpoints)

## Repository Methods (Data Access Layer)

### OwnerRepository
| Method | Return Type | Description |
|--------|------------|-------------|
| `findByLastNameStartingWith(String, Pageable)` | `Page<Owner>` | Paginated search by last name prefix |
| `findById(Integer)` | `Optional<Owner>` | Find owner by ID |
| `save(Owner)` | `Owner` | Save/update owner (inherited from JpaRepository) |

### PetTypeRepository
| Method | Return Type | Description |
|--------|------------|-------------|
| `findPetTypes()` | `List<PetType>` | All pet types ordered by name |

### VetRepository
| Method | Return Type | Description |
|--------|------------|-------------|
| `findAll()` | `Collection<Vet>` | All vets (cached, read-only) |
| `findAll(Pageable)` | `Page<Vet>` | Paginated vets (cached, read-only) |

## Cross-References

- [Interfaces](interfaces.md)
- [Data Models](data-models.md)
- [Workflows](../behavior/workflows.md)
- [Components](../architecture/components.md)
