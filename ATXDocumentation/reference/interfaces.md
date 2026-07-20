# Reference - Interfaces

## Repository Interfaces

### OwnerRepository
**File**: `owner/OwnerRepository.java`  
**Extends**: `JpaRepository<Owner, Integer>`

| Method | Return Type | Parameters | Description |
|--------|-------------|------------|-------------|
| `findByLastNameStartingWith` | `Page<Owner>` | `String lastName, Pageable pageable` | Search owners by last name prefix |
| `findById` | `Optional<Owner>` | `Integer id` | Find owner by primary key |

### PetTypeRepository
**File**: `owner/PetTypeRepository.java`  
**Extends**: `JpaRepository<PetType, Integer>`

| Method | Return Type | Parameters | Description |
|--------|-------------|------------|-------------|
| `findPetTypes` | `List<PetType>` | none | All types ordered by name (`@Query`) |

### VetRepository
**File**: `vet/VetRepository.java`  
**Extends**: `Repository<Vet, Integer>`

| Method | Return Type | Parameters | Annotations |
|--------|-------------|------------|-------------|
| `findAll` | `Collection<Vet>` | none | `@Transactional(readOnly=true)`, `@Cacheable("vets")` |
| `findAll` | `Page<Vet>` | `Pageable pageable` | `@Transactional(readOnly=true)`, `@Cacheable("vets")` |

## Formatter Interface Implementation

### PetTypeFormatter
**File**: `owner/PetTypeFormatter.java`  
**Implements**: `Formatter<PetType>`

| Method | Return Type | Parameters | Description |
|--------|-------------|------------|-------------|
| `print` | `String` | `PetType petType, Locale locale` | Returns name or "<null>" |
| `parse` | `PetType` | `String text, Locale locale` | Finds type by name, throws ParseException |

## Validator Interface Implementation

### PetValidator
**File**: `owner/PetValidator.java`  
**Implements**: `org.springframework.validation.Validator`

| Method | Return Type | Parameters | Description |
|--------|-------------|------------|-------------|
| `validate` | `void` | `Object obj, Errors errors` | Validates Pet name, type, birthDate |
| `supports` | `boolean` | `Class<?> clazz` | Returns true for Pet.class |

## Configuration Interfaces

### WebConfiguration
**File**: `system/WebConfiguration.java`  
**Implements**: `WebMvcConfigurer`

| Method | Return Type | Description |
|--------|-------------|-------------|
| `addInterceptors` | `void` | Registers LocaleChangeInterceptor |

## RuntimeHintsRegistrar Implementation

### PetClinicRuntimeHints
**File**: `PetClinicRuntimeHints.java`  
**Implements**: `RuntimeHintsRegistrar`

| Method | Return Type | Description |
|--------|-------------|-------------|
| `registerHints` | `void` | Registers resource patterns and reflection types for GraalVM |

## Related Documentation

- [Program Structure](program-structure.md)
- [Data Models](data-models.md)
- [API Reference](api-reference.md)
