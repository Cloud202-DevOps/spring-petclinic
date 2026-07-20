# Interfaces

## Repository Interfaces

### OwnerRepository
```java
public interface OwnerRepository extends JpaRepository<Owner, Integer> {
    Page<Owner> findByLastNameStartingWith(String lastName, Pageable pageable);
    Optional<Owner> findById(Integer id);
}
```
- **Extends**: `JpaRepository<Owner, Integer>` (full CRUD + pagination)
- **Custom methods**: `findByLastNameStartingWith` uses Spring Data query derivation

### PetTypeRepository
```java
public interface PetTypeRepository extends JpaRepository<PetType, Integer> {
    @Query("SELECT ptype FROM PetType ptype ORDER BY ptype.name")
    List<PetType> findPetTypes();
}
```
- **Extends**: `JpaRepository<PetType, Integer>`
- **Custom methods**: `findPetTypes()` returns all types ordered by name

### VetRepository
```java
public interface VetRepository extends Repository<Vet, Integer> {
    @Transactional(readOnly = true)
    @Cacheable("vets")
    Collection<Vet> findAll() throws DataAccessException;

    @Transactional(readOnly = true)
    @Cacheable("vets")
    Page<Vet> findAll(Pageable pageable) throws DataAccessException;
}
```
- **Extends**: `Repository<Vet, Integer>` (marker interface, no inherited CRUD)
- **Features**: Read-only transactions, cached results

## Formatter Interface

### PetTypeFormatter
```java
@Component
public class PetTypeFormatter implements Formatter<PetType> {
    String print(PetType petType, Locale locale);
    PetType parse(String text, Locale locale) throws ParseException;
}
```
- Converts between `PetType` entity and its `name` String representation
- Used by Spring MVC for form select binding

## Validator Interface

### PetValidator
```java
public class PetValidator implements Validator {
    boolean supports(Class<?> clazz);
    void validate(Object obj, Errors errors);
}
```
- Supports: `Pet.class` and subclasses
- Validates: name (required), type (required for new pets), birthDate (required)

## Configuration Interfaces

### WebMvcConfigurer (implemented by WebConfiguration)
```java
@Configuration
public class WebConfiguration implements WebMvcConfigurer {
    void addInterceptors(InterceptorRegistry registry);
}
```

### RuntimeHintsRegistrar (implemented by PetClinicRuntimeHints)
```java
public class PetClinicRuntimeHints implements RuntimeHintsRegistrar {
    void registerHints(RuntimeHints hints, ClassLoader classLoader);
}
```

## Entity Contracts

### BaseEntity Contract
- `getId()`: Returns Integer id (null if new)
- `setId(Integer)`: Sets id
- `isNew()`: Returns true if id is null

### NamedEntity Contract (extends BaseEntity)
- `getName()`: Returns String name
- `setName(String)`: Sets name
- `toString()`: Returns name

### Person Contract (extends BaseEntity)
- `getFirstName()` / `setFirstName(String)`: max 30 chars, non-blank
- `getLastName()` / `setLastName(String)`: max 30 chars, non-blank

## Cross-References

- [Data Models](data-models.md)
- [API Reference](api-reference.md)
- [Program Structure](program-structure.md)
- [Components](../architecture/components.md)
