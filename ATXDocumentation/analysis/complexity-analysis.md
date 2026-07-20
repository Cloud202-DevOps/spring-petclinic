# Complexity Analysis

## Cyclomatic Complexity Assessment

### High Complexity Methods

| Method | Class | Complexity | Reason |
|--------|-------|-----------|--------|
| `processFindForm()` | OwnerController | Moderate | 3 branches (empty, single, multiple results) |
| `processCreationForm()` | PetController | Moderate | Duplicate check + date check + error check |
| `processUpdateForm()` | PetController | Moderate | Same as creation + existing pet check |
| `getPet(String, boolean)` | Owner | Moderate | Loop with nested conditionals |
| `validate()` | PetValidator | Low-Moderate | 3 sequential validation checks |

### Low Complexity (Simple CRUD)

Most methods in the application are simple CRUD operations with linear flow:
- `initCreationForm()` — single return
- `showOwner()` — lookup + return
- `showVetList()` — paginate + return
- All repository methods — declarative queries

## Structural Complexity

### Entity Relationships

```
Depth of inheritance: 3 levels max (BaseEntity → Person → Owner)
Number of entity relationships: 4
  - Owner → Pet (1:N, bidirectional via JoinColumn)
  - Pet → PetType (N:1)
  - Pet → Visit (1:N)
  - Vet → Specialty (N:M)
```

### Controller Complexity

| Controller | Endpoints | @ModelAttribute | @InitBinder | Complexity |
|-----------|-----------|----------------|-------------|------------|
| OwnerController | 7 | 1 (findOwner) | 1 | Moderate |
| PetController | 4 | 3 (types, owner, pet) | 2 | Moderate |
| VisitController | 2 | 2 (visit, minDate) | 1 | Low-Moderate |
| VetController | 2 | 0 | 0 | Low |
| WelcomeController | 1 | 0 | 0 | Minimal |
| CrashController | 1 | 0 | 0 | Minimal |

## Coupling Analysis

### Afferent Coupling (Ca) — Who depends on this?

| Component | Dependents |
|-----------|-----------|
| BaseEntity | NamedEntity, Person, Visit (3) |
| Person | Owner, Vet (2) |
| NamedEntity | PetType, Specialty, Pet (3) |
| OwnerRepository | OwnerController, PetController, VisitController (3) |
| Owner | OwnerController, PetController, VisitController (3) |

### Efferent Coupling (Ce) — What does this depend on?

| Component | Dependencies |
|-----------|-------------|
| OwnerController | OwnerRepository, Owner (2) |
| PetController | OwnerRepository, PetTypeRepository, Owner, Pet, PetValidator (5) |
| VisitController | OwnerRepository, Owner, Pet, Visit (4) |
| VetController | VetRepository, Vet, Vets (3) |

## Hotspot Analysis

### Change-Prone Areas

Based on structural analysis, these files are most likely to require changes:

1. **Owner.java** — Central aggregate root, changes to pet/visit management propagate here
2. **OwnerController.java** — Most complex controller, handles search + CRUD
3. **PetController.java** — Complex validation logic with multiple cross-cutting concerns

### Risk Assessment

| Risk Factor | Assessment |
|-------------|-----------|
| Single point of failure | OwnerRepository (used by 3 controllers) |
| Cascading changes | Owner entity (changes affect all controllers) |
| Test coverage gap | Integration between controllers not tested |
| Performance risk | EAGER loading on all relationships |

## Related Documents

- [Code Metrics](code-metrics.md)
- [Patterns](../architecture/patterns.md)
- [Maintenance Burden](../technical-debt/maintenance-burden.md)
