# Behavioral Diagrams

## Owner Search Sequence Diagram

```
Browser          OwnerController       OwnerRepository       Database
  │                    │                      │                  │
  │ GET /owners?       │                      │                  │
  │ lastName=Davis     │                      │                  │
  │───────────────────▶│                      │                  │
  │                    │ findByLastName        │                  │
  │                    │ StartingWith()        │                  │
  │                    │─────────────────────▶│                  │
  │                    │                      │ SELECT * FROM    │
  │                    │                      │ owners WHERE...  │
  │                    │                      │─────────────────▶│
  │                    │                      │                  │
  │                    │                      │◀─────────────────│
  │                    │◀─────────────────────│                  │
  │                    │                      │                  │
  │                    │ [0 results] → error  │                  │
  │                    │ [1 result] → redirect│                  │
  │                    │ [N results] → list   │                  │
  │◀───────────────────│                      │                  │
  │  HTML response     │                      │                  │
```

## Pet Creation Sequence Diagram

```
Browser          PetController      OwnerRepository   PetTypeRepository
  │                   │                   │                  │
  │ POST /owners/1/   │                   │                  │
  │ pets/new          │                   │                  │
  │──────────────────▶│                   │                  │
  │                   │                   │                  │
  │                   │ findById(1)       │                  │
  │                   │──────────────────▶│                  │
  │                   │◀──────────────────│                  │
  │                   │                   │                  │
  │                   │ PetValidator      │                  │
  │                   │ .validate(pet)    │                  │
  │                   │                   │                  │
  │                   │ Check duplicate   │                  │
  │                   │ name in owner.pets│                  │
  │                   │                   │                  │
  │                   │ Check birthDate   │                  │
  │                   │ not in future     │                  │
  │                   │                   │                  │
  │                   │ owner.addPet(pet) │                  │
  │                   │                   │                  │
  │                   │ save(owner)       │                  │
  │                   │──────────────────▶│                  │
  │                   │◀──────────────────│ (cascade saves pet)
  │                   │                   │                  │
  │◀──────────────────│                   │                  │
  │ Redirect /owners/1│                   │                  │
```

## Vet Listing with Cache Sequence Diagram

```
Browser          VetController        VetRepository        Cache         Database
  │                   │                    │                  │              │
  │ GET /vets.html    │                    │                  │              │
  │──────────────────▶│                    │                  │              │
  │                   │ findAll(pageable)   │                  │              │
  │                   │───────────────────▶│                  │              │
  │                   │                    │ @Cacheable       │              │
  │                   │                    │ check "vets"     │              │
  │                   │                    │─────────────────▶│              │
  │                   │                    │                  │              │
  │                   │                    │ [CACHE HIT]      │              │
  │                   │                    │◀─────────────────│              │
  │                   │                    │                  │              │
  │                   │                    │ [CACHE MISS]     │              │
  │                   │                    │                  │ SELECT...    │
  │                   │                    │─────────────────────────────────▶│
  │                   │                    │◀─────────────────────────────────│
  │                   │                    │ store in cache   │              │
  │                   │                    │─────────────────▶│              │
  │                   │                    │                  │              │
  │                   │◀───────────────────│                  │              │
  │◀──────────────────│                    │                  │              │
  │ HTML vet list     │                    │                  │              │
```

## Visit Creation Activity Diagram

```
┌─────────────────┐
│  User clicks    │
│  "Add Visit"    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Load Owner by ID│
│ Find Pet by ID  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Create new Visit│
│ date = tomorrow │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Display form    │
│ (date, desc)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ User submits    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│ Description     │────▶│ Show error:     │
│ blank?          │ Yes │ "required"      │
└────────┬────────┘     └─────────────────┘
         │ No
         ▼
┌─────────────────┐     ┌─────────────────┐
│ Date before     │────▶│ Show error:     │
│ tomorrow?       │ Yes │ "must be future"│
└────────┬────────┘     └─────────────────┘
         │ No
         ▼
┌─────────────────┐
│ Add visit to pet│
│ Save owner      │
│ (cascades)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Redirect to     │
│ owner details   │
└─────────────────┘
```

## Cross-References

- [Structural Diagrams](../structural/components.md) - Component structure
- [Architecture Diagrams](../architecture/system-context.md) - System boundaries
- [Workflows](../../behavior/workflows.md) - Detailed process flows
