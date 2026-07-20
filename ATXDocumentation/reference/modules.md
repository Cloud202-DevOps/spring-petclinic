# Modules

## Module Overview

The application is organized into 4 logical modules within a single deployable unit (monolith):

| Module | Package | Files | Responsibility |
|--------|---------|-------|----------------|
| Model | `o.s.s.petclinic.model` | 3 | Base entity abstractions |
| Owner | `o.s.s.petclinic.owner` | 11 | Owner/Pet/Visit domain |
| System | `o.s.s.petclinic.system` | 4 | Cross-cutting infrastructure |
| Vet | `o.s.s.petclinic.vet` | 5 | Veterinarian domain |

## Module Details

### Model Module
**Package**: `org.springframework.samples.petclinic.model`

| Class | Type | Purpose |
|-------|------|---------|
| `BaseEntity` | `@MappedSuperclass` | Root entity with ID generation |
| `NamedEntity` | `@MappedSuperclass` | Adds name field |
| `Person` | `@MappedSuperclass` | Adds first/last name |

**Dependencies**: None (base module)
**Dependents**: Owner module, Vet module

### Owner Module
**Package**: `org.springframework.samples.petclinic.owner`

| Class | Type | Purpose |
|-------|------|---------|
| `Owner` | `@Entity` | Pet owner aggregate root |
| `Pet` | `@Entity` | Animal managed by owner |
| `PetType` | `@Entity` | Reference data (cat, dog, etc.) |
| `Visit` | `@Entity` | Vet visit record |
| `OwnerController` | `@Controller` | Owner CRUD endpoints |
| `PetController` | `@Controller` | Pet CRUD endpoints |
| `VisitController` | `@Controller` | Visit creation endpoint |
| `OwnerRepository` | Interface | Owner data access |
| `PetTypeRepository` | Interface | PetType data access |
| `PetTypeFormatter` | `@Component` | Type↔String conversion |
| `PetValidator` | Class | Custom pet validation |

**Dependencies**: Model module
**Dependents**: None

### System Module
**Package**: `org.springframework.samples.petclinic.system`

| Class | Type | Purpose |
|-------|------|---------|
| `CacheConfiguration` | `@Configuration` | JCache "vets" cache setup |
| `WebConfiguration` | `@Configuration` | i18n locale interceptor |
| `WelcomeController` | `@Controller` | Home page |
| `CrashController` | `@Controller` | Error demonstration |

**Dependencies**: None (infrastructure only)
**Dependents**: None (provides cross-cutting services)

### Vet Module
**Package**: `org.springframework.samples.petclinic.vet`

| Class | Type | Purpose |
|-------|------|---------|
| `Vet` | `@Entity` | Veterinarian |
| `Specialty` | `@Entity` | Vet specialty |
| `Vets` | Class | XML/JSON collection wrapper |
| `VetController` | `@Controller` | Vet listing endpoints |
| `VetRepository` | Interface | Cached vet data access |

**Dependencies**: Model module
**Dependents**: None

## Module Dependency Graph

```
         ┌────────┐
         │ Model  │
         └───┬────┘
             │
     ┌───────┼───────┐
     ▼       │       ▼
┌────────┐   │  ┌────────┐
│ Owner  │   │  │  Vet   │
└────────┘   │  └────────┘
             │
         ┌───┴────┐
         │ System │ (independent)
         └────────┘
```

## Cross-References

- [Program Structure](program-structure.md) - Full file layout
- [Components](../architecture/components.md) - Component details
- [Dependencies](../architecture/dependencies.md) - External dependencies
