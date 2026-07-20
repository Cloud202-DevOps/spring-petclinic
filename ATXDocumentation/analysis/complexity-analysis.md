# Complexity Analysis

## Cyclomatic Complexity Assessment

### High Complexity (3+ branches)

#### OwnerController.processFindForm()
- **Branches**: 3 (empty results → error, single result → redirect, multiple → list)
- **Additional**: null check on lastName, pagination logic
- **Risk**: Low - well-structured with clear separation of outcomes

#### PetController.processCreationForm()
- **Branches**: 3 (duplicate name check, future date check, validation errors)
- **Risk**: Low - standard validation pattern

#### PetController.processUpdateForm()
- **Branches**: 3 (duplicate name check with ID comparison, future date check, validation errors)
- **Risk**: Low - mirrors creation logic

#### Owner.getPet(String, boolean)
- **Branches**: Loop with nested conditionals (null check, case-insensitive match, ignoreNew flag)
- **Risk**: Low - straightforward iteration

### Medium Complexity (2 branches)

| Method | Class | Branch Count |
|--------|-------|-------------|
| processUpdateOwnerForm | OwnerController | 2 (validation + ID mismatch) |
| processNewVisitForm | VisitController | 2 (date validation + binding errors) |
| updatePetDetails | PetController | 2 (existing pet → update, else → add) |
| addPet | Owner | 1 (isNew check) |

### Low Complexity (0-1 branches)

Most controller init methods, all getter/setter methods, repository interfaces.

## Cognitive Complexity Hotspots

### 1. PetController (Overall)
- Manages complex parent-child relationship (Owner → Pet)
- @ModelAttribute methods load context before every request
- Two forms (create/update) with slightly different validation logic
- In-place entity update pattern in `updatePetDetails`

### 2. OwnerController.processFindForm()
- Three distinct outcomes based on result count
- Pagination delegation
- Implicit behavior: empty lastName = "find all"

### 3. VisitController.loadPetWithVisit()
- Multiple entity lookups with null checking
- Side effects: creates Visit, adds to Pet, puts both in model
- Could fail at two points (owner not found, pet not found)

## Architectural Complexity

| Aspect | Complexity Level | Rationale |
|--------|-----------------|-----------|
| Package structure | Low | 4 clearly separated packages |
| Entity relationships | Medium | 3-level nesting (Owner → Pet → Visit) |
| Controller logic | Low-Medium | Direct repository access, no service layer |
| Configuration | Low | Profile-based with sensible defaults |
| Build system | Medium | Dual Maven + Gradle maintenance |
| Testing | Low | Standard Spring Boot test patterns |

## Maintainability Index Factors

**Positive factors**:
- Small codebase (~19 production classes)
- Clear naming conventions (Spring Data, controller conventions)
- Separation by domain package
- Comprehensive test coverage across all controllers

**Negative factors**:
- No service layer (business logic in controllers)
- Dual build system maintenance overhead
- Three database schema variants to maintain in sync
- EAGER fetching makes performance optimization harder later

## Cross-References

- [Code Metrics](code-metrics.md)
- [Patterns](../architecture/patterns.md)
- [Maintenance Burden](../technical-debt/maintenance-burden.md)
