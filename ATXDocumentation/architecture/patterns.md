# Architectural Patterns

## Design Patterns Identified

### 1. Model-View-Controller (MVC)

The application follows the classic Spring MVC pattern:
- **Model**: JPA entities (`Owner`, `Pet`, `Visit`, `Vet`, etc.)
- **View**: Thymeleaf HTML templates in `src/main/resources/templates/`
- **Controller**: Spring `@Controller` classes handling HTTP requests

### 2. Repository Pattern

Spring Data JPA repositories abstract data access:
- `OwnerRepository extends JpaRepository<Owner, Integer>` — full CRUD + custom queries
- `PetTypeRepository extends JpaRepository<PetType, Integer>` — JPQL query method
- `VetRepository extends Repository<Vet, Integer>` — read-only with caching

### 3. Template Method (Entity Hierarchy)

```
BaseEntity (id, isNew())
├── NamedEntity (name) — used by PetType, Specialty
└── Person (firstName, lastName) — used by Owner, Vet
```

### 4. Formatter/Converter Pattern

`PetTypeFormatter` implements Spring's `Formatter<PetType>` interface to convert between `PetType` entities and their string representation for form binding.

### 5. Cache-Aside Pattern

`VetRepository.findAll()` uses `@Cacheable("vets")` — data is loaded from DB on first access, then served from Caffeine cache on subsequent requests.

### 6. Aggregate Root Pattern (Partial)

`Owner` acts as an aggregate root for `Pet` and `Visit`:
- Pets are loaded eagerly with Owner
- Visits are loaded eagerly with Pet
- `owner.addPet()`, `owner.addVisit()` manage the lifecycle

### 7. WebDataBinder Security Pattern

Controllers use `@InitBinder` to configure `WebDataBinder.setDisallowedFields("id", "*.id")` preventing mass-assignment of entity IDs through form submissions.

### 8. Profile-Based Configuration

Database selection uses Spring profiles:
- Default: H2 in-memory
- `mysql`: MySQL via `application-mysql.properties`
- `postgres`: PostgreSQL via `application-postgres.properties`

## Anti-Patterns Identified

### 1. Anemic Domain Model (Partial)

While `Owner` has some behavior (`addPet()`, `getPet()`, `addVisit()`), most entities are pure data holders. Business logic lives in controllers rather than domain objects.

### 2. Missing Service Layer

Controllers directly access repositories, combining presentation logic with data access orchestration. This makes:
- Unit testing harder (must mock repository in controller tests)
- Transaction boundaries less clear
- Business logic scattered across controllers

### 3. EAGER Loading Everywhere

All `@OneToMany` and `@ManyToMany` relationships use `FetchType.EAGER`:
- `Owner.pets`: EAGER
- `Pet.visits`: EAGER
- `Vet.specialties`: EAGER

This creates unnecessary data loading and potential performance issues.

### 4. Mixed Validation Strategies

The application uses three different validation approaches:
1. Jakarta Bean Validation annotations (`@NotBlank`, `@Size`, `@Pattern`)
2. Custom `Validator` implementation (`PetValidator`)
3. Manual validation in controllers (birth date future check)

## Architectural Strengths

1. **Convention over Configuration**: Leverages Spring Boot auto-configuration effectively
2. **Clean Package Structure**: Domain-driven package organization (owner, vet, system, model)
3. **GraalVM Ready**: Runtime hints registered for native image compilation
4. **Multi-Database Support**: Clean profile-based database switching
5. **Internationalization**: Full i18n support with 9 locales

## Related Documents

- [System Overview](system-overview.md)
- [Components](components.md)
- [Complexity Analysis](../analysis/complexity-analysis.md)
