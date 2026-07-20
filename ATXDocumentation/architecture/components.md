# Components

## Package Structure

```
org.springframework.samples.petclinic
├── model/          # Base entity classes (shared domain)
├── owner/          # Owner, Pet, Visit domain + controllers + repositories
├── system/         # System configuration and utility controllers
└── vet/            # Vet domain + controller + repository
```

## Component Details

### Root Package: `org.springframework.samples.petclinic`

| Class | Responsibility |
|-------|---------------|
| `PetClinicApplication` | Spring Boot entry point (`@SpringBootApplication`) |
| `PetClinicRuntimeHints` | GraalVM native image reflection hints registration |

### Model Package: `org.springframework.samples.petclinic.model`

Base classes shared across all domain entities.

| Class | Type | Responsibility |
|-------|------|---------------|
| `BaseEntity` | `@MappedSuperclass` | Provides `id` field with `@GeneratedValue(IDENTITY)` and `isNew()` check |
| `NamedEntity` | `@MappedSuperclass` extends `BaseEntity` | Adds `name` field |
| `Person` | `@MappedSuperclass` extends `BaseEntity` | Adds `firstName`, `lastName` with validation |

### Owner Package: `org.springframework.samples.petclinic.owner`

Core business domain handling pet owners, their pets, and veterinary visits.

| Class | Type | Responsibility |
|-------|------|---------------|
| `Owner` | `@Entity` extends `Person` | Pet owner with address, city, telephone; manages pet collection |
| `Pet` | `@Entity` extends `NamedEntity` | Pet with birth date, type, and visits |
| `PetType` | `@Entity` extends `NamedEntity` | Pet type reference data (cat, dog, etc.) |
| `Visit` | `@Entity` extends `BaseEntity` | Veterinary visit with date and description |
| `OwnerController` | `@Controller` | CRUD operations for owners with pagination |
| `PetController` | `@Controller` | CRUD operations for pets within owner context |
| `VisitController` | `@Controller` | Creating new visits for pets |
| `OwnerRepository` | `JpaRepository<Owner, Integer>` | Owner data access with paginated search |
| `PetTypeRepository` | `JpaRepository<PetType, Integer>` | Pet type reference data access |
| `PetTypeFormatter` | `@Component` implements `Formatter<PetType>` | Converts PetType to/from String for form binding |
| `PetValidator` | implements `Validator` | Custom validation: name required, type required (new), birthDate required |

### System Package: `org.springframework.samples.petclinic.system`

Infrastructure and cross-cutting concerns.

| Class | Type | Responsibility |
|-------|------|---------------|
| `CacheConfiguration` | `@Configuration @EnableCaching` | JCache configuration with "vets" cache |
| `WebConfiguration` | `@Configuration` implements `WebMvcConfigurer` | i18n setup with locale resolver and interceptor |
| `WelcomeController` | `@Controller` | Maps `/` to welcome page |
| `CrashController` | `@Controller` | Demonstrates error handling (throws RuntimeException) |

### Vet Package: `org.springframework.samples.petclinic.vet`

Veterinarian domain and listing.

| Class | Type | Responsibility |
|-------|------|---------------|
| `Vet` | `@Entity` extends `Person` | Veterinarian with specialties (many-to-many) |
| `Specialty` | `@Entity` extends `NamedEntity` | Vet specialty reference data |
| `Vets` | `@XmlRootElement` | XML wrapper for vet collection (REST/XML response) |
| `VetController` | `@Controller` | Paginated HTML list + JSON/XML REST endpoint |
| `VetRepository` | extends `Repository<Vet, Integer>` | Data access with `@Cacheable("vets")` |

## Component Interactions

- `OwnerController` → `OwnerRepository` (find, save owners)
- `PetController` → `OwnerRepository` + `PetTypeRepository` (manage pets via owner aggregate)
- `VisitController` → `OwnerRepository` (add visits via owner aggregate root)
- `VetController` → `VetRepository` (read-only, cached)
- `PetTypeFormatter` → `PetTypeRepository` (type resolution for form binding)

## Cross-References

- [System Overview](system-overview.md)
- [Dependencies](dependencies.md)
- [Data Models](../reference/data-models.md)
- [Interfaces](../reference/interfaces.md)
