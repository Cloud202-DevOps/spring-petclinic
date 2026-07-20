# Components

## Package Structure

```
org.springframework.samples.petclinic
├── PetClinicApplication.java          # Main application entry point
├── PetClinicRuntimeHints.java         # GraalVM native image hints
├── model/                             # Base domain model classes
│   ├── BaseEntity.java                # Root entity with ID
│   ├── NamedEntity.java               # Entity with name
│   └── Person.java                    # Entity with firstName/lastName
├── owner/                             # Owner management module
│   ├── Owner.java                     # Owner entity
│   ├── OwnerController.java           # Owner CRUD controller
│   ├── OwnerRepository.java           # Owner data access
│   ├── Pet.java                       # Pet entity
│   ├── PetController.java             # Pet CRUD controller
│   ├── PetType.java                   # Pet type entity
│   ├── PetTypeFormatter.java          # PetType ↔ String converter
│   ├── PetTypeRepository.java         # PetType data access
│   ├── PetValidator.java              # Custom pet validation
│   ├── Visit.java                     # Visit entity
│   └── VisitController.java           # Visit creation controller
├── system/                            # System-level configuration
│   ├── CacheConfiguration.java        # JCache/Caffeine setup
│   ├── CrashController.java           # Error demonstration
│   ├── WebConfiguration.java          # i18n and locale setup
│   └── WelcomeController.java         # Home page controller
└── vet/                               # Veterinarian module
    ├── Specialty.java                  # Vet specialty entity
    ├── Vet.java                        # Vet entity
    ├── VetController.java             # Vet listing controller
    ├── VetRepository.java             # Vet data access (cached)
    └── Vets.java                      # XML wrapper for vet list
```

## Component Responsibilities

### Application Core

| Component | Responsibility |
|-----------|---------------|
| `PetClinicApplication` | Spring Boot application bootstrap, component scanning |
| `PetClinicRuntimeHints` | Registers resource patterns and reflection hints for GraalVM native images |

### Model Layer (`model/`)

Base classes providing common entity infrastructure:

| Class | Fields | Purpose |
|-------|--------|---------|
| `BaseEntity` | `id: Integer` | Root JPA entity with auto-generated ID and `isNew()` check |
| `NamedEntity` | `name: String` | Adds validated name field; used by PetType, Specialty |
| `Person` | `firstName, lastName: String` | Adds person fields with @Size(max=30) validation |

### Owner Module (`owner/`)

Manages pet owners, their pets, and veterinary visits:

| Component | Type | Responsibility |
|-----------|------|----------------|
| `Owner` | Entity | Pet owner with address, city, telephone; manages pet collection |
| `Pet` | Entity | Named pet with birthDate, type, and visit history |
| `PetType` | Entity | Reference data (cat, dog, hamster, etc.) |
| `Visit` | Entity | Veterinary visit record with date and description |
| `OwnerController` | Controller | CRUD operations for owners with pagination search |
| `PetController` | Controller | Pet creation/editing within owner context |
| `VisitController` | Controller | Visit creation for specific pets |
| `OwnerRepository` | Repository | JPA repository with paginated last-name search |
| `PetTypeRepository` | Repository | JPA repository with ordered type list query |
| `PetTypeFormatter` | Formatter | Converts PetType ↔ String for form binding |
| `PetValidator` | Validator | Custom validation: name required, type required (new pets), birthDate required |

### System Module (`system/`)

Cross-cutting infrastructure:

| Component | Type | Responsibility |
|-----------|------|----------------|
| `CacheConfiguration` | Configuration | Creates "vets" JCache cache with statistics enabled |
| `WebConfiguration` | Configuration | Session locale resolver + locale change interceptor for i18n |
| `WelcomeController` | Controller | Serves welcome page at `/` |
| `CrashController` | Controller | Demonstrates error handling by throwing RuntimeException at `/oups` |

### Vet Module (`vet/`)

Veterinarian directory:

| Component | Type | Responsibility |
|-----------|------|----------------|
| `Vet` | Entity | Veterinarian with many-to-many specialties |
| `Specialty` | Entity | Vet specialty reference data |
| `VetController` | Controller | Paginated HTML listing + JSON REST endpoint |
| `VetRepository` | Repository | Cached read-only repository |
| `Vets` | DTO | XML wrapper class for JAXB marshalling |

## Related Documents

- [System Overview](system-overview.md)
- [Dependencies](dependencies.md)
- [Data Models](../reference/data-models.md)
