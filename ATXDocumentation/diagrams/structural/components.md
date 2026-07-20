# Structural Diagrams

## Component Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    Spring PetClinic Application                   │
│                                                                   │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐  │
│  │   Owner Module   │  │    Vet Module    │  │ System Module │  │
│  │                  │  │                  │  │               │  │
│  │ OwnerController  │  │  VetController   │  │ WebConfig     │  │
│  │ PetController    │  │  VetRepository   │  │ CacheConfig   │  │
│  │ VisitController  │  │  Vet, Specialty  │  │ WelcomeCtrl   │  │
│  │ OwnerRepository  │  │  Vets (wrapper)  │  │ CrashCtrl     │  │
│  │ PetTypeRepository│  │                  │  │               │  │
│  │ PetTypeFormatter │  └────────┬─────────┘  └───────────────┘  │
│  │ PetValidator     │           │                                │
│  │ Owner,Pet,Visit  │           │                                │
│  │ PetType          │           │                                │
│  └────────┬─────────┘           │                                │
│           │                     │                                │
│           ▼                     ▼                                │
│  ┌──────────────────────────────────────────┐                   │
│  │              Model Module                 │                   │
│  │   BaseEntity → NamedEntity → Person       │                   │
│  └──────────────────────────────────────────┘                   │
└─────────────────────────────────────────────────────────────────┘
```

## Class Hierarchy Diagram

```
┌─────────────────────┐
│  <<interface>>       │
│  Serializable        │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ <<MappedSuperclass>> │
│     BaseEntity       │
│ ─────────────────── │
│ - id: Integer        │
│ + getId()            │
│ + setId()            │
│ + isNew(): boolean   │
└──────────┬──────────┘
           │
     ┌─────┴─────────────────┐
     │                       │
┌────▼─────────────┐  ┌─────▼────────────┐
│<<MappedSuperclass>>│  │<<MappedSuperclass>>│
│   NamedEntity    │  │     Person       │
│ ──────────────── │  │ ──────────────── │
│ - name: String   │  │ - firstName      │
│ + getName()      │  │ - lastName       │
│ + setName()      │  │ + getFirstName() │
└────┬─────────────┘  └─────┬────────────┘
     │                       │
     ├──── PetType           ├──── Owner
     ├──── Specialty         └──── Vet
     └──── Pet

┌──────────────────────┐
│    <<Entity>>        │
│      Visit           │
│ ──────────────────── │
│ - date: LocalDate    │
│ - description: String│
│ extends BaseEntity   │
└──────────────────────┘
```

## Package Dependency Diagram

```
┌─────────────────────────────────┐
│        petclinic (root)         │
│  PetClinicApplication           │
│  PetClinicRuntimeHints          │
│         │                       │
│    uses │ (reflection hints)    │
│         ▼                       │
│  ┌─────────────┐               │
│  │   model     │◀──────────────┼────────┐
│  │ BaseEntity  │               │        │
│  │ NamedEntity │               │        │
│  │ Person      │               │        │
│  └─────────────┘               │        │
│         ▲          ▲           │        │
│         │          │           │        │
│  ┌──────┴──┐  ┌───┴────┐     │        │
│  │  owner  │  │  vet   │     │        │
│  │ 11 cls  │  │ 5 cls  │     │        │
│  └─────────┘  └────────┘     │        │
│                               │        │
│  ┌─────────┐                  │        │
│  │ system  │ (independent)    │        │
│  │ 4 cls   │                  │        │
│  └─────────┘                  │        │
└─────────────────────────────────┘        │
                                           │
                              uses model───┘
```

## Cross-References

- [Behavioral Diagrams](../behavioral/) - Sequence and activity diagrams
- [Architecture Diagrams](../architecture/) - System context
- [Components](../../architecture/components.md) - Component details
