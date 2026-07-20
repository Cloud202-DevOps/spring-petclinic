# Components

## Package Structure

```
org.springframework.samples.petclinic
├── PetClinicApplication.java          # Spring Boot entry point
├── PetClinicRuntimeHints.java         # GraalVM native image hints
├── model/                             # Base entity classes
│   ├── BaseEntity.java
│   ├── NamedEntity.java
│   └── Person.java
├── owner/                             # Owner domain module
│   ├── Owner.java                     # Entity
│   ├── Pet.java                       # Entity
│   ├── PetType.java                   # Entity
│   ├── Visit.java                     # Entity
│   ├── OwnerController.java           # Web controller
│   ├── PetController.java             # Web controller
│   ├── VisitController.java           # Web controller
│   ├── OwnerRepository.java           # Data access
│   ├── PetTypeRepository.java         # Data access
│   ├── PetTypeFormatter.java          # MVC formatter
│   └── PetValidator.java              # Custom validator
├── system/                            # Infrastructure module
│   ├── CacheConfiguration.java        # JCache/Caffeine config
│   ├── WebConfiguration.java          # i18n/locale config
│   ├── WelcomeController.java         # Home page
│   └── CrashController.java           # Error demonstration
└── vet/                               # Vet domain module
    ├── Vet.java                       # Entity
    ├── Specialty.java                 # Entity
    ├── Vets.java                      # XML wrapper
    ├── VetController.java             # Web controller
    └── VetRepository.java             # Data access (cached)
```

## Component Responsibilities

### Application Core (`petclinic` root)

| Component | Responsibility |
|-----------|---------------|
| `PetClinicApplication` | Spring Boot bootstrap, component scanning |
| `PetClinicRuntimeHints` | Registers resources and reflection hints for GraalVM native compilation |

### Model Layer (`model` package)

| Component | Responsibility |
|-----------|---------------|
| `BaseEntity` | Root entity with auto-generated ID and `isNew()` check |
| `NamedEntity` | Adds `name` field with `@NotBlank` validation |
| `Person` | Adds `firstName` and `lastName` with size/blank validation |

### Owner Module (`owner` package)

| Component | Responsibility |
|-----------|---------------|
| `Owner` | Pet owner with address, city, telephone; manages pet collection |
| `Pet` | Named pet with birth date, type, and visit history |
| `PetType` | Reference data for animal types (cat, dog, etc.) |
| `Visit` | Veterinary visit with date and description |
| `OwnerController` | CRUD operations for owners with pagination (page size 5) |
| `PetController` | Pet creation/update within owner context |
| `VisitController` | Visit creation with future-date validation |
| `OwnerRepository` | JPA repository with last-name prefix search |
| `PetTypeRepository` | JPA repository with ordered type listing |
| `PetTypeFormatter` | Converts between PetType objects and display names for form binding |
| `PetValidator` | Custom validator requiring name, type (new pets), and birthDate |

### System Module (`system` package)

| Component | Responsibility |
|-----------|---------------|
| `CacheConfiguration` | Configures JCache "vets" cache with statistics enabled |
| `WebConfiguration` | Session-based locale resolver with `lang` parameter interceptor |
| `WelcomeController` | Serves the home page (`/`) |
| `CrashController` | Demonstrates error handling (`/oups`) |

### Vet Module (`vet` package)

| Component | Responsibility |
|-----------|---------------|
| `Vet` | Veterinarian with many-to-many specialties relationship |
| `Specialty` | Named specialty (radiology, surgery, dentistry) |
| `Vets` | JAXB XML wrapper for vet collection |
| `VetController` | HTML paginated list and JSON endpoint |
| `VetRepository` | Cached data access (read-only, `@Cacheable("vets")`) |

## Component Interactions

```
Browser → Controllers → Repositories → JPA/Hibernate → Database
                ↕                            ↕
         Thymeleaf Views              Entity Model
                ↕
         PetTypeFormatter (form binding)
         PetValidator (custom validation)
```

## Cross-References

- [System Overview](system-overview.md) - High-level architecture
- [Dependencies](dependencies.md) - External library usage
- [Program Structure](../reference/program-structure.md) - Full structural hierarchy
