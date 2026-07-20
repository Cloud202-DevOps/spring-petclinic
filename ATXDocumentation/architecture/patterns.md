# Architectural and Design Patterns

## Architectural Patterns

### MVC (Model-View-Controller)
- **Usage**: Core application architecture
- **Implementation**: Spring MVC with `@Controller` classes, Thymeleaf views, JPA entities as model
- **Controllers**: `OwnerController`, `PetController`, `VisitController`, `VetController`, `WelcomeController`, `CrashController`

### Repository Pattern
- **Usage**: Data access abstraction
- **Implementation**: Spring Data JPA interfaces extending `JpaRepository` or `Repository`
- **Repositories**: `OwnerRepository`, `PetTypeRepository`, `VetRepository`
- **No explicit service layer** - controllers call repositories directly

### Domain Model (Rich Entity)
- **Usage**: Business entities contain behavior
- **Implementation**: `Owner.addPet()`, `Owner.getPet()`, `Owner.addVisit()`, `Pet.addVisit()`
- Entities manage their own collections and provide query methods

## Design Patterns

### Template Method (Entity Hierarchy)
```
BaseEntity (id, isNew())
  ├── NamedEntity (name)
  │     ├── PetType
  │     └── Specialty
  └── Person (firstName, lastName)
        ├── Owner
        └── Vet
```

### Strategy Pattern (Validation)
- Bean Validation annotations for declarative rules (`@NotBlank`, `@Size`, `@Pattern`)
- Custom `PetValidator` implementing `Validator` interface for complex rules
- Validator registered via `@InitBinder` in controllers

### Formatter Pattern (Type Conversion)
- `PetTypeFormatter` implements `Formatter<PetType>` for bidirectional String↔PetType conversion
- Registered as `@Component` for automatic Spring MVC form binding

### Caching Pattern
- `@Cacheable("vets")` on `VetRepository` methods
- Cache configured via `JCacheManagerCustomizer` bean
- Caffeine as underlying cache provider

### Interceptor Pattern (Cross-Cutting Concerns)
- `LocaleChangeInterceptor` in `WebConfiguration`
- Intercepts all requests to check for `lang` query parameter
- Session-based locale persistence

### Builder Pattern (toString)
- `Owner.toString()` uses Spring's `ToStringCreator` for structured output

## Framework Patterns Used

### Dependency Injection
- Constructor injection in all controllers
- `@Component` annotation for automatic bean detection (`PetTypeFormatter`)

### Convention over Configuration
- Spring Boot auto-configuration for JPA, Thymeleaf, actuator
- Profile-based configuration (`application-mysql.properties`, `application-postgres.properties`)

### Data Initialization via SQL
- Database-specific schema and data SQL scripts loaded by profile
- H2 uses `DROP/CREATE`, MySQL/PostgreSQL use `IF NOT EXISTS` / `INSERT IGNORE`

### GraalVM Native Image Support
- `PetClinicRuntimeHints` registers reflection and resource hints
- `@ImportRuntimeHints` on main application class

## Anti-Patterns Identified

### Eager Fetching Everywhere
- `Owner.pets` uses `FetchType.EAGER` - loads all pets with every owner query
- `Pet.visits` uses `FetchType.EAGER` - loads all visits with every pet query
- `Vet.specialties` uses `FetchType.EAGER` - loads all specialties with every vet query
- **Impact**: Potential N+1 queries and excessive memory usage at scale

### No Service Layer
- Controllers directly call repositories
- **Impact**: Business logic scattered across controllers, harder to reuse or test in isolation
- **Mitigation**: Acceptable for this simple CRUD application

### Mixed Validation Strategies
- Jakarta Bean Validation annotations on entities
- Custom `PetValidator` for Pet-specific rules
- Manual validation in controller methods (duplicate name check, future date check)
- **Impact**: Validation logic distributed across multiple locations

## Cross-References

- [Components](components.md) - Component structure
- [Business Logic](../behavior/business-logic.md) - Business rules
- [Complexity Analysis](../analysis/complexity-analysis.md) - Code quality
