# Interfaces and Contracts

## Repository Interfaces

### OwnerRepository

**Location**: `src/main/java/.../owner/OwnerRepository.java`  
**Extends**: `JpaRepository<Owner, Integer>`

```java
public interface OwnerRepository extends JpaRepository<Owner, Integer> {
    Page<Owner> findByLastNameStartingWith(String lastName, Pageable pageable);
    Optional<Owner> findById(Integer id);
}
```

**Inherited methods** (from JpaRepository): `save()`, `findAll()`, `deleteById()`, `count()`, etc.

### PetTypeRepository

**Location**: `src/main/java/.../owner/PetTypeRepository.java`  
**Extends**: `JpaRepository<PetType, Integer>`

```java
public interface PetTypeRepository extends JpaRepository<PetType, Integer> {
    @Query("SELECT ptype FROM PetType ptype ORDER BY ptype.name")
    List<PetType> findPetTypes();
}
```

### VetRepository

**Location**: `src/main/java/.../vet/VetRepository.java`  
**Extends**: `Repository<Vet, Integer>` (base Repository, not JpaRepository — read-only)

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

## Formatter Interface

### PetTypeFormatter

**Location**: `src/main/java/.../owner/PetTypeFormatter.java`  
**Implements**: `Formatter<PetType>`

```java
@Component
public class PetTypeFormatter implements Formatter<PetType> {
    String print(PetType petType, Locale locale);
    PetType parse(String text, Locale locale) throws ParseException;
}
```

## Validator Interface

### PetValidator

**Location**: `src/main/java/.../owner/PetValidator.java`  
**Implements**: `Validator`

```java
public class PetValidator implements Validator {
    boolean supports(Class<?> clazz);   // supports Pet.class
    void validate(Object obj, Errors errors);
}
```

## Configuration Interface

### WebConfiguration

**Location**: `src/main/java/.../system/WebConfiguration.java`  
**Implements**: `WebMvcConfigurer`

```java
@Configuration
public class WebConfiguration implements WebMvcConfigurer {
    void addInterceptors(InterceptorRegistry registry);
}
```

## RuntimeHintsRegistrar Interface

### PetClinicRuntimeHints

**Location**: `src/main/java/.../PetClinicRuntimeHints.java`  
**Implements**: `RuntimeHintsRegistrar`

```java
public class PetClinicRuntimeHints implements RuntimeHintsRegistrar {
    void registerHints(RuntimeHints hints, ClassLoader classLoader);
}
```

## Entity Inheritance Hierarchy

```
Serializable
└── BaseEntity (@MappedSuperclass)
    ├── NamedEntity (@MappedSuperclass)
    │   ├── PetType (@Entity)
    │   ├── Specialty (@Entity)
    │   └── Pet (@Entity)
    ├── Person (@MappedSuperclass)
    │   ├── Owner (@Entity)
    │   └── Vet (@Entity)
    └── Visit (@Entity)
```

## Controller Contracts (HTTP)

### OwnerController
| Method | Path | Returns |
|--------|------|---------|
| GET | `/owners/new` | createOrUpdateOwnerForm view |
| POST | `/owners/new` | redirect:/owners/{id} |
| GET | `/owners/find` | findOwners view |
| GET | `/owners` | ownersList view / redirect |
| GET | `/owners/{ownerId}` | ownerDetails view |
| GET | `/owners/{ownerId}/edit` | createOrUpdateOwnerForm view |
| POST | `/owners/{ownerId}/edit` | redirect:/owners/{ownerId} |

### PetController (`/owners/{ownerId}`)
| Method | Path | Returns |
|--------|------|---------|
| GET | `/pets/new` | createOrUpdatePetForm view |
| POST | `/pets/new` | redirect:/owners/{ownerId} |
| GET | `/pets/{petId}/edit` | createOrUpdatePetForm view |
| POST | `/pets/{petId}/edit` | redirect:/owners/{ownerId} |

### VisitController
| Method | Path | Returns |
|--------|------|---------|
| GET | `/owners/{ownerId}/pets/{petId}/visits/new` | createOrUpdateVisitForm view |
| POST | `/owners/{ownerId}/pets/{petId}/visits/new` | redirect:/owners/{ownerId} |

### VetController
| Method | Path | Returns |
|--------|------|---------|
| GET | `/vets.html` | vetList view |
| GET | `/vets` | Vets JSON/XML (@ResponseBody) |

### WelcomeController
| Method | Path | Returns |
|--------|------|---------|
| GET | `/` | welcome view |

### CrashController
| Method | Path | Returns |
|--------|------|---------|
| GET | `/oups` | throws RuntimeException |

## Related Documents

- [Data Models](data-models.md)
- [API Reference](api-reference.md)
- [Components](../architecture/components.md)
