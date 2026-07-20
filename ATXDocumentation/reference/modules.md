# Reference - Modules

## Module Organization

The application follows a package-by-feature organization within a single deployable module.

### Root Package: `org.springframework.samples.petclinic`

| Sub-package | Responsibility | Key Classes |
|-------------|---------------|-------------|
| `model` | Shared base entity classes (no business logic) | BaseEntity, NamedEntity, Person |
| `owner` | Owner/Pet/Visit domain and web layer | Owner, Pet, Visit, Controllers, Repositories |
| `system` | Cross-cutting infrastructure configuration | CacheConfiguration, WebConfiguration, WelcomeController |
| `vet` | Veterinarian domain and web layer | Vet, Specialty, VetController, VetRepository |

## Module Dependencies

```
         ┌─────────┐
         │  model  │ (no dependencies on other packages)
         └────┬────┘
              │ extends
    ┌─────────┼─────────┐
    ▼         ▼         ▼
┌───────┐ ┌───────┐ ┌───────┐
│ owner │ │  vet  │ │system │
└───────┘ └───────┘ └───────┘
    (self-contained, no cross-dependencies between owner/vet/system)
```

### Dependency Rules
- `model` → no internal dependencies (base layer)
- `owner` → depends on `model` (entity inheritance)
- `vet` → depends on `model` (entity inheritance)
- `system` → no domain dependencies (pure infrastructure)
- No circular dependencies exist

## Resource Modules

### Configuration Resources
| File | Purpose |
|------|---------|
| `application.properties` | Default configuration (H2) |
| `application-mysql.properties` | MySQL profile |
| `application-postgres.properties` | PostgreSQL profile |

### Database Resources (`db/`)
| Directory | Purpose |
|-----------|---------|
| `db/h2/` | H2 DDL and seed data |
| `db/mysql/` | MySQL DDL, seed data, user setup |
| `db/postgres/` | PostgreSQL DDL and seed data |

### Template Resources (`templates/`)
| Directory | Purpose |
|-----------|---------|
| `templates/fragments/` | Reusable layout and form components |
| `templates/owners/` | Owner CRUD views |
| `templates/pets/` | Pet/Visit form views |
| `templates/vets/` | Vet list view |

### Static Resources (`static/`)
| Directory | Purpose |
|-----------|---------|
| `static/resources/css/` | Compiled CSS (from SCSS) |
| `static/resources/images/` | Application images |

### Internationalization (`messages/`)
| File | Purpose |
|------|---------|
| `messages/messages.properties` | Default (English) messages |
| `messages/messages_de.properties` | German translations |
| `messages/messages_es.properties` | Spanish translations |

## Build Modules

The project is a single-module Maven/Gradle project (no multi-module structure).

| File | Build System | Purpose |
|------|-------------|---------|
| `pom.xml` | Maven | Primary build definition |
| `build.gradle` | Gradle | Alternative build definition |
| `settings.gradle` | Gradle | Project name |

## Related Documentation

- [Program Structure](program-structure.md)
- [Dependencies](../architecture/dependencies.md)
- [Components](../architecture/components.md)
