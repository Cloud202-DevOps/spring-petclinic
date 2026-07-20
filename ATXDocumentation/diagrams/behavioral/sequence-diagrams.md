# Sequence Diagrams

## Owner Creation Sequence

```
User          Browser        OwnerController    OwnerRepository    Database
 │               │                │                  │                │
 │──GET /owners/new──►           │                  │                │
 │               │────────────►  │                  │                │
 │               │  initCreationForm()              │                │
 │               │◄──── form HTML ───               │                │
 │◄──── form ────│                                  │                │
 │               │                                  │                │
 │──fill form───►│                                  │                │
 │               │──POST /owners/new──►             │                │
 │               │               │  @Valid Owner    │                │
 │               │               │  validate()      │                │
 │               │               │──── save(owner) ──►               │
 │               │               │                  │──INSERT──►     │
 │               │               │                  │◄── OK ────     │
 │               │               │◄── saved owner ──│                │
 │               │◄── redirect /owners/{id} ──      │                │
 │◄── owner detail page ──      │                  │                │
```

## Owner Search Sequence

```
User          Browser        OwnerController    OwnerRepository    Database
 │               │                │                  │                │
 │──GET /owners?lastName=X──►    │                  │                │
 │               │────────────►  │                  │                │
 │               │               │  processFindForm()                │
 │               │               │──findByLastNameStartingWith──►    │
 │               │               │                  │──SELECT──►     │
 │               │               │                  │◄── results ──  │
 │               │               │◄── Page<Owner> ──│                │
 │               │               │                  │                │
 │               │               │  [0 results] → error form        │
 │               │               │  [1 result]  → redirect          │
 │               │               │  [N results] → paginated list    │
 │               │◄── response ──│                  │                │
 │◄── page ──────│               │                  │                │
```

## Visit Creation Sequence

```
User          Browser        VisitController    OwnerRepository    Database
 │               │                │                  │                │
 │──GET .../visits/new──►        │                  │                │
 │               │────────────►  │                  │                │
 │               │               │  loadPetWithVisit()               │
 │               │               │──findById(ownerId)──►             │
 │               │               │                  │──SELECT──►     │
 │               │               │◄── Owner ────────│                │
 │               │               │  owner.getPet(petId)              │
 │               │               │  new Visit() [date=tomorrow]     │
 │               │               │  pet.addVisit(visit)             │
 │               │◄── visit form ──                 │                │
 │◄── form ──────│               │                  │                │
 │               │                                  │                │
 │──POST form───►│                                  │                │
 │               │──POST .../visits/new──►          │                │
 │               │               │  validate date > today            │
 │               │               │  owner.addVisit(petId, visit)    │
 │               │               │──── save(owner) ──►               │
 │               │               │                  │──INSERT──►     │
 │               │               │◄── OK ───────────│                │
 │               │◄── redirect /owners/{id} ──      │                │
 │◄── owner detail ──           │                  │                │
```

## Vet Listing Sequence (Cached)

```
User          Browser        VetController      VetRepository      Cache     Database
 │               │                │                  │               │          │
 │──GET /vets.html──►            │                  │               │          │
 │               │────────────►  │                  │               │          │
 │               │               │──findAll(page)──►│               │          │
 │               │               │                  │──check cache──►          │
 │               │               │                  │               │          │
 │               │               │         [Cache HIT]              │          │
 │               │               │                  │◄── cached ────│          │
 │               │               │◄── Page<Vet> ────│               │          │
 │               │               │                  │               │          │
 │               │               │         [Cache MISS]             │          │
 │               │               │                  │               │──SELECT──►
 │               │               │                  │◄──────────────│──results─│
 │               │               │                  │──store cache──►          │
 │               │               │◄── Page<Vet> ────│               │          │
 │               │◄── vet list HTML ──              │               │          │
 │◄── page ──────│               │                  │               │          │
```

## Cross-References

- [Structural Diagrams](../structural/)
- [Architecture Diagrams](../architecture/)
- [Workflows](../../behavior/workflows.md)
