# Complexity Analysis

## Method Complexity

### High Relative Complexity (within this codebase)

| Method | Class | Reason |
|--------|-------|--------|
| `processFindForm()` | `OwnerController` | 3-way branching (no results, single, multiple) + pagination |
| `processCreationForm()` | `PetController` | Validation + duplicate check + future date check + save |
| `processUpdateForm()` | `PetController` | Same as creation + exclude current pet from duplicate check |
| `processUpdateOwnerForm()` | `OwnerController` | ID mismatch check + validation + save |

### Low Complexity (majority)

Most methods in this codebase are simple delegations:
- Repository calls with single return
- Form initialization (return view name)
- Simple getters/setters on entities

## Cyclomatic Complexity Estimates

| Class | Methods | Avg Complexity | Max Complexity |
|-------|---------|----------------|----------------|
| `OwnerController` | 8 | Low-Medium | Medium (processFindForm) |
| `PetController` | 7 | Low-Medium | Medium (processCreationForm) |
| `VisitController` | 3 | Low | Low |
| `VetController` | 3 | Low | Low |
| `Owner` | 10 | Low | Low (getPet with filter) |
| `PetValidator` | 2 | Low | Low |
| `PetTypeFormatter` | 2 | Low | Low |

## Cognitive Complexity Hotspots

1. **`PetController` duplicate name logic**: Requires understanding of owner's pet collection, name comparison semantics (case-insensitive), and exclusion of new/current pet
2. **`OwnerController` search routing**: Three distinct outcomes from a single search action
3. **`Owner.getPet(String, boolean)`**: Overloaded method with `ignoreNew` flag for duplicate detection

## Coupling Analysis

| Class | Afferent (incoming) | Efferent (outgoing) | Instability |
|-------|--------------------|--------------------|-------------|
| `BaseEntity` | 7 | 0 | 0.0 (stable) |
| `Person` | 2 | 1 | 0.33 |
| `NamedEntity` | 3 | 1 | 0.25 |
| `Owner` | 3 | 3 | 0.5 |
| `OwnerRepository` | 3 | 1 | 0.25 |
| `PetTypeRepository` | 2 | 1 | 0.33 |
| `VetRepository` | 1 | 1 | 0.5 |

## Maintainability Assessment

| Aspect | Rating | Justification |
|--------|--------|---------------|
| Readability | High | Clear naming, simple patterns, Spring conventions |
| Testability | High | Constructor injection, small classes, mockable dependencies |
| Modularity | Medium | Package-by-feature, but no service layer abstraction |
| Extensibility | Medium | New entities easy to add; changing persistence strategy harder |

## Cross-References

- [Code Metrics](code-metrics.md) - Size metrics
- [Patterns](../architecture/patterns.md) - Design patterns
- [Maintenance Burden](../technical-debt/maintenance-burden.md) - Maintenance hotspots
