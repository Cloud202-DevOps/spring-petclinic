# Migration - Component Order

## Recommended Migration Order

When modernizing this application, components should be migrated in dependency order (leaves first):

### Phase 1: Foundation (No Dependencies)
1. **model package** — `BaseEntity`, `NamedEntity`, `Person`
   - No dependencies on other application packages
   - All other entities extend these classes
   - Must be migrated first to establish base types

### Phase 2: Domain Entities
2. **owner/PetType** — Extends NamedEntity, no other app dependencies
3. **owner/Visit** — Extends BaseEntity, no entity relationships
4. **vet/Specialty** — Extends NamedEntity, no other app dependencies
5. **owner/Pet** — Depends on NamedEntity, PetType, Visit
6. **vet/Vet** — Depends on Person, Specialty
7. **owner/Owner** — Depends on Person, Pet (highest entity complexity)

### Phase 3: Data Access
8. **owner/PetTypeRepository** — Simple interface, depends on PetType
9. **owner/OwnerRepository** — Depends on Owner
10. **vet/VetRepository** — Depends on Vet

### Phase 4: Support Components
11. **owner/PetValidator** — Depends on Pet
12. **owner/PetTypeFormatter** — Depends on PetType, PetTypeRepository

### Phase 5: Controllers (Highest Dependency Count)
13. **system/WelcomeController** — No domain dependencies
14. **system/CrashController** — No domain dependencies
15. **vet/VetController** — Depends on VetRepository, Vet, Vets
16. **owner/VisitController** — Depends on OwnerRepository, Owner, Pet, Visit
17. **owner/PetController** — Depends on OwnerRepository, PetTypeRepository, Owner, Pet
18. **owner/OwnerController** — Depends on OwnerRepository, Owner

### Phase 6: Configuration
19. **system/CacheConfiguration** — Depends on JCache API
20. **system/WebConfiguration** — Depends on Spring MVC
21. **PetClinicApplication** — Main entry point
22. **PetClinicRuntimeHints** — Depends on model classes

### Phase 7: Resources
23. **Database schemas** — Must match entity model
24. **Thymeleaf templates** — Must match controller model attributes
25. **Configuration properties** — Must match application requirements

## Dependency Graph (Migration Critical Path)

```
BaseEntity → NamedEntity → PetType → PetTypeRepository → PetTypeFormatter → PetController
         └→ Person → Owner → OwnerRepository → OwnerController
                   └→ Vet → VetRepository → VetController
         └→ Visit
NamedEntity → Pet (depends on PetType, Visit)
Person → Owner (depends on Pet)
```

## Related Documentation

- [Test Specifications](test-specifications.md)
- [Validation Criteria](validation-criteria.md)
- [Components](../architecture/components.md)
