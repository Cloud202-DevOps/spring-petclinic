# Architecture - Components

## Component Inventory

### Application Entry Point

| Component | File | Purpose |
|-----------|------|---------|
| `PetClinicApplication` | `PetClinicApplication.java:8` | Spring Boot main class with `@SpringBootApplication` |
| `PetClinicRuntimeHints` | `PetClinicRuntimeHints.java:10` | GraalVM native image resource/reflection hints |

### Domain Model (`model` package)

| Component | File | Responsibility |
|-----------|------|----------------|
| `BaseEntity` | `model/BaseEntity.java:12` | `@MappedSuperclass` with auto-generated `Integer id` |
| `NamedEntity` | `model/NamedEntity.java:9` | Extends BaseEntity, adds `@NotBlank name` field |
| `Person` | `model/Person.java:9` | Extends BaseEntity, adds `firstName`/`lastName` (max 30 chars) |

### Owner Module (`owner` package)

| Component | File | Responsibility |
|-----------|------|----------------|
| `Owner` | `owner/Owner.java:20` | Entity: address, city, telephone, `List<Pet>` (CascadeType.ALL, EAGER) |
| `OwnerController` | `owner/OwnerController.java:22` | CRUD for owners with pagination (page size 5) |
| `OwnerRepository` | `owner/OwnerRepository.java:8` | JPA repository with `findByLastNameStartingWith` |
| `Pet` | `owner/Pet.java:18` | Entity: birthDate, PetType, `Set<Visit>` (CascadeType.ALL, EAGER) |
| `PetController` | `owner/PetController.java:19` | CRUD for pets nested under owners |
| `PetType` | `owner/PetType.java:7` | Entity: lookup table for pet categories |
| `PetTypeFormatter` | `owner/PetTypeFormatter.java:9` | Spring `Formatter<PetType>` for form select binding |
| `PetTypeRepository` | `owner/PetTypeRepository.java:7` | JPA repository with custom `findPetTypes()` query |
| `PetValidator` | `owner/PetValidator.java:7` | Custom validator: name required, type required (new pets), birthDate required |
| `Visit` | `owner/Visit.java:13` | Entity: visit_date (default tomorrow), description |
| `VisitController` | `owner/VisitController.java:14` | Creates new visits for pets |

### Veterinarian Module (`vet` package)

| Component | File | Responsibility |
|-----------|------|----------------|
| `Vet` | `vet/Vet.java:15` | Entity: extends Person, `ManyToMany` with Specialty |
| `Specialty` | `vet/Specialty.java:7` | Entity: extends NamedEntity (radiology, surgery, etc.) |
| `VetController` | `vet/VetController.java:13` | Paginated HTML list + JSON REST endpoint |
| `VetRepository` | `vet/VetRepository.java:10` | Cacheable repository interface |
| `Vets` | `vet/Vets.java:9` | XML wrapper for List<Vet> (used in JSON/XML responses) |

### System Module (`system` package)

| Component | File | Responsibility |
|-----------|------|----------------|
| `CacheConfiguration` | `system/CacheConfiguration.java:9` | Creates JCache "vets" cache with statistics enabled |
| `CrashController` | `system/CrashController.java:7` | Demo endpoint `/oups` that throws RuntimeException |
| `WebConfiguration` | `system/WebConfiguration.java:11` | i18n setup: SessionLocaleResolver + LocaleChangeInterceptor |
| `WelcomeController` | `system/WelcomeController.java:7` | Root `/` mapping returns welcome view |

## Component Interactions

```
OwnerController ──→ OwnerRepository ──→ Database (owners, pets, visits)
PetController ────→ OwnerRepository ──→ Database (owners, pets)
                 └→ PetTypeRepository → Database (types)
VisitController ──→ OwnerRepository ──→ Database (owners, pets, visits)
VetController ────→ VetRepository ────→ Database (vets, specialties)
                                    └→ JCache (caffeine "vets" cache)
```

## Related Documentation

- [System Overview](system-overview.md)
- [Dependencies](dependencies.md)
- [Data Models](../reference/data-models.md)
