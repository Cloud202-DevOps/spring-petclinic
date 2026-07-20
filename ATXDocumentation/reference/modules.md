# Modules

## Module Overview

The application is organized into four logical modules within a single deployable unit:

| Module | Package | Purpose | Dependencies |
|--------|---------|---------|--------------|
| model | `petclinic.model` | Base entity classes | None (standalone) |
| owner | `petclinic.owner` | Owner, Pet, Visit management | model |
| vet | `petclinic.vet` | Veterinarian directory | model |
| system | `petclinic.system` | Cross-cutting infrastructure | Spring Framework |

## Module Details

### model

**Package**: `org.springframework.samples.petclinic.model`  
**Files**: 4 (BaseEntity, NamedEntity, Person, package-info)  
**Dependencies**: Jakarta Persistence API, Jakarta Validation API  
**Consumers**: owner, vet, root (PetClinicRuntimeHints)

Provides the entity inheritance hierarchy used by all domain objects. Contains no business logic beyond basic identity management (`isNew()`).

### owner

**Package**: `org.springframework.samples.petclinic.owner`  
**Files**: 12 (Owner, Pet, PetType, Visit, OwnerController, PetController, VisitController, OwnerRepository, PetTypeRepository, PetTypeFormatter, PetValidator, package-info)  
**Dependencies**: model, Spring MVC, Spring Data JPA, Jakarta Validation  
**Consumers**: None (leaf module)

The largest module containing the core business domain. Manages the complete lifecycle of pet owners, their pets, and veterinary visits. Includes three controllers, two repositories, a custom formatter, and a custom validator.

### vet

**Package**: `org.springframework.samples.petclinic.vet`  
**Files**: 6 (Vet, Specialty, VetController, VetRepository, Vets, package-info)  
**Dependencies**: model, Spring MVC, Spring Data, Spring Cache, JAXB  
**Consumers**: None (leaf module)

Read-only module for veterinarian directory. Provides both HTML and JSON/XML representations. Uses caching for performance optimization.

### system

**Package**: `org.springframework.samples.petclinic.system`  
**Files**: 5 (CacheConfiguration, CrashController, WebConfiguration, WelcomeController, package-info)  
**Dependencies**: Spring Boot, Spring MVC, JCache API  
**Consumers**: All modules (via configuration)

Infrastructure module providing caching configuration, i18n support, and system-level controllers.

## Module Dependency Graph

```
        ┌─────────┐
        │  model  │ ← Base classes (no deps)
        └────┬────┘
             │
    ┌────────┴────────┐
    │                 │
┌───┴───┐       ┌────┴───┐
│ owner │       │  vet   │
└───────┘       └────────┘
                     
┌─────────┐
│ system  │ ← Independent (config only)
└─────────┘
```

## External Module Dependencies

| Spring Module | Used By |
|--------------|---------|
| spring-boot-starter-webmvc | owner, vet, system |
| spring-boot-starter-data-jpa | owner, vet |
| spring-boot-starter-validation | owner, model |
| spring-boot-starter-cache | system, vet |
| spring-boot-starter-thymeleaf | owner, vet, system |
| spring-boot-starter-actuator | system (runtime) |

## Related Documents

- [Program Structure](program-structure.md)
- [Components](../architecture/components.md)
- [Dependencies](../architecture/dependencies.md)
