# Modules

## Module Organization

The application is a single-module Maven/Gradle project with package-based logical separation.

### Package: `org.springframework.samples.petclinic`

**Root module** - Application entry point and GraalVM runtime hints.

| Class | Role |
|-------|------|
| PetClinicApplication | `@SpringBootApplication` - component scanning, auto-configuration |
| PetClinicRuntimeHints | Registers reflection/resource hints for GraalVM native image |

### Package: `org.springframework.samples.petclinic.model`

**Shared domain base classes** - Provides common entity structure.

| Class | Role |
|-------|------|
| BaseEntity | Identity (id), newness check |
| NamedEntity | Adds name to identity |
| Person | Adds firstName/lastName to identity |

**Dependencies**: None (leaf module)

### Package: `org.springframework.samples.petclinic.owner`

**Owner domain module** - Core business domain for pet clinic operations.

| Class | Role |
|-------|------|
| Owner, Pet, PetType, Visit | Domain entities |
| OwnerController, PetController, VisitController | Web controllers |
| OwnerRepository, PetTypeRepository | Data access |
| PetTypeFormatter | Form binding support |
| PetValidator | Custom validation |

**Dependencies**: `model` package (BaseEntity, NamedEntity, Person)

### Package: `org.springframework.samples.petclinic.system`

**System infrastructure module** - Cross-cutting configurations.

| Class | Role |
|-------|------|
| CacheConfiguration | JCache/Caffeine cache setup |
| WebConfiguration | i18n locale handling |
| WelcomeController | Home page |
| CrashController | Error handling demo |

**Dependencies**: None (Spring framework only)

### Package: `org.springframework.samples.petclinic.vet`

**Vet domain module** - Veterinarian listing and specialties.

| Class | Role |
|-------|------|
| Vet, Specialty | Domain entities |
| Vets | XML wrapper for REST responses |
| VetController | Web + REST controller |
| VetRepository | Data access (cached) |

**Dependencies**: `model` package (NamedEntity, Person)

## Module Dependency Graph

```
petclinic (root)
  └── Scans all sub-packages

owner ──→ model (BaseEntity, NamedEntity, Person)
vet ──→ model (NamedEntity, Person)
system ──→ (no internal deps)
model ──→ (no internal deps)
```

## Resource Modules

### Database Scripts (`resources/db/`)
- `h2/`: schema.sql + data.sql (default)
- `mysql/`: schema.sql + data.sql
- `postgres/`: schema.sql + data.sql

### Templates (`resources/templates/`)
- `fragments/`: Shared layout, inputField, selectField
- `owners/`: Owner CRUD views
- `pets/`: Pet CRUD views + visit form
- `vets/`: Vet list view
- `welcome.html`, `error.html`

### Messages (`resources/messages/`)
- 9 locale-specific property files

## Cross-References

- [Program Structure](program-structure.md)
- [Components](../architecture/components.md)
- [Dependencies](../architecture/dependencies.md)
