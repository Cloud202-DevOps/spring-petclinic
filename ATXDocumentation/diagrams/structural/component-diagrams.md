# Component Diagram

## System Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                    Spring PetClinic Application                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │   owner package   │  │   vet package     │  │ system pkg   │  │
│  ├──────────────────┤  ├──────────────────┤  ├──────────────┤  │
│  │ OwnerController  │  │ VetController    │  │ CacheConfig  │  │
│  │ PetController    │  │ VetRepository    │  │ WebConfig    │  │
│  │ VisitController  │  │ Vet              │  │ WelcomeCtrl  │  │
│  │ OwnerRepository  │  │ Specialty        │  │ CrashCtrl    │  │
│  │ PetTypeRepo      │  │ Vets (XML)       │  └──────────────┘  │
│  │ PetTypeFormatter │  └──────────────────┘                     │
│  │ PetValidator     │                                            │
│  │ Owner,Pet,Visit  │  ┌──────────────────┐                     │
│  │ PetType          │  │  model package    │                     │
│  └────────┬─────────┘  ├──────────────────┤                     │
│           │             │ BaseEntity       │                     │
│           └─────────────│ NamedEntity      │                     │
│                         │ Person           │                     │
│                         └──────────────────┘                     │
└─────────────────────────────────────────────────────────────────┘
         │                        │                    │
         ▼                        ▼                    ▼
┌─────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│   H2 Database   │  │  MySQL Database   │  │ PostgreSQL DB    │
│   (default)     │  │  (mysql profile)  │  │ (postgres prof)  │
└─────────────────┘  └──────────────────┘  └──────────────────┘
```

## Class Diagram - Entity Hierarchy

```
┌───────────────────────┐
│     BaseEntity        │
│  ─────────────────    │
│  - id: Integer        │
│  + getId(): Integer   │
│  + setId(Integer)     │
│  + isNew(): boolean   │
└───────────┬───────────┘
            │
    ┌───────┴───────────────┐
    │                       │
┌───┴───────────────┐  ┌───┴───────────────┐
│   NamedEntity     │  │     Person         │
│  ─────────────    │  │  ─────────────     │
│  - name: String   │  │  - firstName       │
│  + getName()      │  │  - lastName        │
│  + toString()     │  │  + getFirstName()  │
└───────┬───────────┘  │  + getLastName()   │
        │              └───────┬────────────┘
   ┌────┼────┐                 │
   │    │    │            ┌────┴────┐
   ▼    ▼    ▼            ▼         ▼
 PetType Pet Specialty  Owner      Vet
```

## Cross-References

- [Behavioral Diagrams](../behavioral/)
- [Architecture Diagrams](../architecture/)
- [Components](../../architecture/components.md)
