# Interfaces and Contracts

## Repository Interfaces

### OwnerRepository
```java
public interface OwnerRepository extends JpaRepository<Owner, Integer> {
    Page<Owner> findByLastNameStartingWith(String lastName, Pageable pageable);
    Optional<Owner> findById(Integer id);
}
```
- **Extends**: `JpaRepository<Owner, Integer>` (provides full CRUD + pagination)
- **Custom methods**: Last name prefix search with pagination

### PetTypeRepository
```java
public interface PetTypeRepository extends JpaRepository<PetType, Integer> {
    @Query("SELECT ptype FROM PetType ptype ORDER BY ptype.name")
    List<PetType> findPetTypes();
}
```
- **Extends**: `JpaRepository<PetType, Integer>`
- **Custom methods**: Ordered listing of all pet types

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
- **Extends**: `Repository<Vet, Integer>` (minimal interface, read-only)
- **Caching**: Both methods cached under "vets" key
- **Transaction**: Read-only transactions

## Formatter Interface

### PetTypeFormatter
```java
@Component
public class PetTypeFormatter implements Formatter<PetType> {
    String print(PetType petType, Locale locale);
    PetType parse(String text, Locale locale) throws ParseException;
}
```
- **Contract**: Bidirectional conversion between `PetType` and `String`
- **print**: Returns `petType.getName()`
- **parse**: Looks up PetType by name from repository; throws `ParseException` if not found

## Validator Interface

### PetValidator
```java
public class PetValidator implements Validator {
    boolean supports(Class<?> clazz);  // returns Pet.class.isAssignableFrom(clazz)
    void validate(Object obj, Errors errors);
}
```
- **Contract**: Validates Pet entities for required fields (name, type for new, birthDate)

## Configuration Interfaces

### WebMvcConfigurer (WebConfiguration)
```java
@Configuration
public class WebConfiguration implements WebMvcConfigurer {
    void addInterceptors(InterceptorRegistry registry);
}
```
- **Contract**: Registers `LocaleChangeInterceptor` for i18n support

### RuntimeHintsRegistrar (PetClinicRuntimeHints)
```java
public class PetClinicRuntimeHints implements RuntimeHintsRegistrar {
    void registerHints(RuntimeHints hints, ClassLoader classLoader);
}
```
- **Contract**: Registers resource patterns and reflection hints for GraalVM native image

### JCacheManagerCustomizer (CacheConfiguration)
```java
@Bean
public JCacheManagerCustomizer petclinicCacheConfigurationCustomizer();
```
- **Contract**: Creates "vets" cache with statistics enabled

## Cross-References

- [Data Models](data-models.md) - Entity definitions
- [API Reference](api-reference.md) - Endpoint documentation
- [Components](../architecture/components.md) - Component details
