# Component Migration Order

## Migration Strategy

For upgrading this application (e.g., Java 17 → 21), components should be migrated in dependency order, starting from the leaves of the dependency graph.

## Recommended Order

### Phase 1: Build Infrastructure
1. **Build configuration** (pom.xml, build.gradle)
   - Update Java version property
   - Update plugin versions (Checkstyle → v13)
   - Verify all managed dependencies are compatible

### Phase 2: Core Domain (No Dependencies)
2. **model package** (BaseEntity, NamedEntity, Person)
   - Foundation classes with no internal dependencies
   - Verify JPA annotations compatibility
   - Validate serialization behavior

### Phase 3: Domain Entities
3. **owner domain entities** (Owner, Pet, PetType, Visit)
   - Depends on model package
   - Verify entity relationships and cascading
4. **vet domain entities** (Vet, Specialty, Vets)
   - Depends on model package
   - Verify XML binding annotations

### Phase 4: Data Access
5. **Repositories** (OwnerRepository, PetTypeRepository, VetRepository)
   - Verify Spring Data query derivation
   - Verify caching annotations

### Phase 5: Web Layer
6. **Controllers** (OwnerController, PetController, VisitController, VetController)
   - Verify form binding, validation, model attributes
7. **System configuration** (CacheConfiguration, WebConfiguration)
   - Verify Spring Boot auto-configuration compatibility
8. **Formatters and Validators** (PetTypeFormatter, PetValidator)
   - Verify interface compatibility

### Phase 6: Resources
9. **Templates and static resources**
   - Verify Thymeleaf expression compatibility
   - Test all form submissions
10. **Database scripts**
    - Verify SQL compatibility (typically no changes needed)

### Phase 7: Testing
11. **Unit tests** - Verify all pass
12. **Integration tests** - Verify with Testcontainers
13. **Performance tests** - Verify with JMeter plan

## Dependency Graph for Migration

```
Phase 1: pom.xml / build.gradle
    │
Phase 2: model (BaseEntity → NamedEntity, Person)
    │
Phase 3: owner entities, vet entities
    │
Phase 4: repositories
    │
Phase 5: controllers, configurations
    │
Phase 6: templates, SQL scripts
    │
Phase 7: tests
```

## Cross-References

- [Test Specifications](test-specifications.md)
- [Validation Criteria](validation-criteria.md)
- [Remediation Plan](../technical-debt/remediation-plan.md)
