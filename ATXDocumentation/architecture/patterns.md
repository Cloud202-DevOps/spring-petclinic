# Architectural Patterns

## Primary Architecture: Layered MVC

The application follows a traditional layered architecture:

```
[View Layer]        Thymeleaf HTML templates
      ↕
[Controller Layer]  Spring MVC @Controller classes
      ↕
[Repository Layer]  Spring Data JPA interfaces
      ↕
[Database Layer]    H2 / MySQL / PostgreSQL
```

There is no explicit service layer; controllers interact directly with repositories.

## Design Patterns Identified

### 1. Repository Pattern
- `OwnerRepository`, `PetTypeRepository`: extend `JpaRepository` (full CRUD)
- `VetRepository`: extends `Repository` (read-only, custom method signatures)
- Spring Data JPA generates implementations at runtime

### 2. Aggregate Root Pattern (DDD-lite)
- `Owner` acts as an aggregate root for `Pet` and `Visit`
- Pets are always accessed and saved through their Owner
- Visits are added through `Owner.addVisit(petId, visit)`
- Cascading persistence: `@OneToMany(cascade = CascadeType.ALL)`

### 3. Template Method / Inheritance Hierarchy
- `BaseEntity` → `NamedEntity` → `PetType`, `Specialty`
- `BaseEntity` → `Person` → `Owner`, `Vet`
- `BaseEntity` → `Visit`
- `NamedEntity` → `Pet`

### 4. Formatter Pattern (Spring MVC)
- `PetTypeFormatter` implements `Formatter<PetType>` for bidirectional String↔Object conversion in form binding

### 5. Custom Validator Pattern
- `PetValidator` implements Spring's `Validator` interface
- Registered via `@InitBinder("pet")` on `PetController`
- Validates name, type, and birthDate programmatically

### 6. Model Attribute Pattern
- `@ModelAttribute` methods pre-load entities from database before handler methods
- Used for owner lookup by path variable, pet type population

### 7. Configuration as Code
- `CacheConfiguration`: Programmatic JCache setup via `JCacheManagerCustomizer`
- `WebConfiguration`: Programmatic i18n setup via `WebMvcConfigurer`

### 8. Profile-Based Configuration
- `application.properties` (default: H2)
- `application-mysql.properties` (MySQL profile)
- `application-postgres.properties` (PostgreSQL profile)
- Activated via `spring.profiles.active`

## Anti-Patterns Identified

### 1. Missing Service Layer
- Controllers contain business logic (validation, entity manipulation)
- No transaction boundaries explicitly defined in controllers
- Makes unit testing harder and reduces reusability

### 2. EAGER Fetching Everywhere
- All relationships use `FetchType.EAGER`
- Acceptable for a small sample but creates performance issues at scale

### 3. No Security Layer
- No authentication or authorization
- Actuator endpoints fully exposed

### 4. Exception Handling via IllegalArgumentException
- Controllers throw `IllegalArgumentException` for not-found entities
- No `@ControllerAdvice` for centralized error handling (beyond default Spring Boot error page)

## Cross-References

- [System Overview](system-overview.md)
- [Components](components.md)
- [Business Logic](../behavior/business-logic.md)
- [Complexity Analysis](../analysis/complexity-analysis.md)
