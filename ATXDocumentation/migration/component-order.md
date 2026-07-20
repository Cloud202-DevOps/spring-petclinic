# Component Migration Order

## Recommended Migration Sequence

When modernizing this application (e.g., Java 17 → 21 upgrade, adding service layer, or migrating to microservices), components should be addressed in this order based on their dependency relationships:

### Phase 1: Foundation (No Dependencies)

| Order | Component | Reason |
|-------|-----------|--------|
| 1 | `model/BaseEntity` | Root of inheritance hierarchy, all entities depend on it |
| 2 | `model/NamedEntity` | Extended by PetType, Specialty, Pet |
| 3 | `model/Person` | Extended by Owner, Vet |

### Phase 2: Infrastructure (Framework Dependencies Only)

| Order | Component | Reason |
|-------|-----------|--------|
| 4 | `system/CacheConfiguration` | Standalone cache setup, consumed by VetRepository |
| 5 | `system/WebConfiguration` | i18n setup, no app module deps |

### Phase 3: Domain Entities (Depend on Model)

| Order | Component | Reason |
|-------|-----------|--------|
| 6 | `owner/PetType` | Reference data, depends only on NamedEntity |
| 7 | `vet/Specialty` | Reference data, depends only on NamedEntity |
| 8 | `owner/Visit` | Simple entity, depends only on BaseEntity |
| 9 | `owner/Pet` | Depends on NamedEntity, PetType, Visit |
| 10 | `owner/Owner` | Depends on Person, Pet, Visit (aggregate root) |
| 11 | `vet/Vet` | Depends on Person, Specialty |

### Phase 4: Data Access (Depend on Entities)

| Order | Component | Reason |
|-------|-----------|--------|
| 12 | `owner/PetTypeRepository` | Depends on PetType |
| 13 | `owner/OwnerRepository` | Depends on Owner |
| 14 | `vet/VetRepository` | Depends on Vet, uses cache |

### Phase 5: Support Components (Depend on Repositories)

| Order | Component | Reason |
|-------|-----------|--------|
| 15 | `owner/PetTypeFormatter` | Depends on PetTypeRepository |
| 16 | `owner/PetValidator` | Depends on Pet entity |
| 17 | `vet/Vets` | DTO wrapper for Vet list |

### Phase 6: Controllers (Depend on Everything)

| Order | Component | Reason |
|-------|-----------|--------|
| 18 | `system/WelcomeController` | No app dependencies, simple |
| 19 | `system/CrashController` | No app dependencies, simple |
| 20 | `vet/VetController` | Depends on VetRepository |
| 21 | `owner/VisitController` | Depends on OwnerRepository |
| 22 | `owner/PetController` | Depends on OwnerRepository + PetTypeRepository |
| 23 | `owner/OwnerController` | Depends on OwnerRepository |

### Phase 7: Application Bootstrap

| Order | Component | Reason |
|-------|-----------|--------|
| 24 | `PetClinicRuntimeHints` | References model classes |
| 25 | `PetClinicApplication` | Entry point, depends on all |

## Migration Dependency Graph

```
Phase 1: [BaseEntity] → [NamedEntity, Person]
Phase 2: [CacheConfig, WebConfig]
Phase 3: [PetType, Specialty, Visit] → [Pet] → [Owner, Vet]
Phase 4: [PetTypeRepo, OwnerRepo, VetRepo]
Phase 5: [PetTypeFormatter, PetValidator, Vets]
Phase 6: [WelcomeCtrl, CrashCtrl] → [VetCtrl] → [VisitCtrl, PetCtrl, OwnerCtrl]
Phase 7: [RuntimeHints] → [Application]
```

## Related Documents

- [Test Specifications](test-specifications.md)
- [Validation Criteria](validation-criteria.md)
- [Components](../architecture/components.md)
