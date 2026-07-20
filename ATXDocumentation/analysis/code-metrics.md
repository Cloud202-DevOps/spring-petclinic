# Code Metrics

## Project Size

| Metric | Value |
|--------|-------|
| Total source lines (all files) | ~15,200 |
| Main Java source files | 19 (excluding package-info) |
| Test Java source files | 14 |
| Thymeleaf templates | 10 |
| Configuration files | 5 |
| SQL scripts | 6 |

## Package Metrics

| Package | Classes | Entities | Controllers | Repositories |
|---------|---------|----------|-------------|-------------|
| model | 3 | 0 (mapped superclasses) | 0 | 0 |
| owner | 11 | 4 | 3 | 2 |
| system | 4 | 0 | 2 | 0 |
| vet | 5 | 2 | 1 | 1 |
| **Total** | **23** | **6** | **6** | **3** |

## Method Complexity Indicators

### Highest Complexity Methods

| Method | Class | Indicators |
|--------|-------|-----------|
| `processFindForm` | OwnerController | 3 conditional branches, pagination logic |
| `processCreationForm` | PetController | 3 validation checks, duplicate detection |
| `processUpdateForm` | PetController | 3 validation checks, in-place update logic |
| `processUpdateOwnerForm` | OwnerController | 2 validation checks + ID mismatch detection |
| `getPet(String, boolean)` | Owner | Loop with conditional matching |

### Lowest Complexity (Simple Delegations)

| Method | Class |
|--------|-------|
| `initCreationForm` | OwnerController (returns view name) |
| `initUpdateForm` | PetController (returns view name) |
| `welcome` | WelcomeController (returns view name) |
| `triggerException` | CrashController (throws exception) |

## Coupling Metrics

| Class | Afferent (used by) | Efferent (uses) |
|-------|-------------------|-----------------|
| OwnerRepository | 3 controllers | 1 (JpaRepository) |
| Owner | 3 controllers, 1 repository | BaseEntity, Person, Pet, Visit |
| BaseEntity | All entities (6) | 0 |
| PetTypeRepository | 1 controller, 1 formatter | 1 (JpaRepository) |

## Test Coverage Indicators

| Area | Test Classes | Test Focus |
|------|-------------|------------|
| Owner domain | 5 test classes | Controller, validator, formatter |
| Vet domain | 2 test classes | Controller, entity |
| System | 4 test classes | Controllers, i18n |
| Integration | 3 test classes | MySQL, PostgreSQL, H2 |
| Model | 1 test class | Validation |

## Cross-References

- [Complexity Analysis](complexity-analysis.md)
- [Dependency Analysis](dependency-analysis.md)
- [Program Structure](../reference/program-structure.md)
