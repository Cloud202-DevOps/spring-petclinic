# Specialized Documentation

## Database Schemas and Query Patterns

### Supported Databases

| Database | Profile | Schema File | Data File |
|----------|---------|-------------|-----------|
| H2 (default) | (none) | `db/h2/schema.sql` | `db/h2/data.sql` |
| MySQL | `mysql` | `db/mysql/schema.sql` | `db/mysql/data.sql` |
| PostgreSQL | `postgres` | `db/postgres/schema.sql` | `db/postgres/data.sql` |

### Schema Initialization Strategy

- **H2**: Destructive — `DROP TABLE IF EXISTS` then `CREATE TABLE`
- **MySQL**: Idempotent — `CREATE TABLE IF NOT EXISTS` + `INSERT IGNORE`
- **PostgreSQL**: Idempotent — `CREATE TABLE IF NOT EXISTS` + `INSERT ... WHERE NOT EXISTS`

### JPA Naming Strategy

```properties
spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategySnakeCaseImpl
```
Java field `firstName` → database column `first_name`

### Query Patterns

| Repository | Method | Query Type |
|-----------|--------|-----------|
| `OwnerRepository` | `findByLastNameStartingWith` | Spring Data derived query |
| `OwnerRepository` | `findById` | Spring Data standard |
| `PetTypeRepository` | `findPetTypes` | `@Query` JPQL (custom ordering) |
| `VetRepository` | `findAll()` | Spring Data standard (cached) |
| `VetRepository` | `findAll(Pageable)` | Spring Data pagination (cached) |

### Batch Fetching Configuration

```properties
spring.jpa.properties.hibernate.default_batch_fetch_size=16
```
Hibernate loads lazy collections in batches of 16 to mitigate N+1 queries.

## Infrastructure and Deployment

### Docker Compose Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| mysql | mysql:9.7 | 3306 | Development MySQL |
| postgres | postgres:18.4 | 5432 | Development PostgreSQL |

### Kubernetes Resources

| Resource | Name | Type | Purpose |
|----------|------|------|---------|
| Secret | demo-db | servicebinding.io/postgresql | DB credentials |
| Service | demo-db | ClusterIP:5432 | DB service discovery |
| Deployment | demo-db | postgres:18.4 | DB pod |
| Service | petclinic | NodePort 80→8080 | App service |
| Deployment | petclinic | dsyer/petclinic | App pod |

### Service Binding Pattern

The application uses Kubernetes Service Binding specification:
- `SERVICE_BINDING_ROOT=/bindings`
- Secrets projected as volume mounts
- Spring Boot auto-detects binding type and configures datasource

### Health Probes

| Probe | Path | Protocol |
|-------|------|----------|
| Liveness | `/livez` | HTTP |
| Readiness | `/readyz` | HTTP |
| Startup | (TCP port) | TCP |

## UI Component Documentation

### Template Structure

```
templates/
├── fragments/
│   ├── layout.html          # Main layout (navbar, footer, CSS/JS includes)
│   ├── inputField.html      # Reusable text/date input with validation
│   └── selectField.html     # Reusable dropdown with validation
├── welcome.html             # Home page
├── error.html               # Error page (status-aware)
├── owners/
│   ├── findOwners.html      # Search form
│   ├── ownersList.html      # Paginated results table
│   ├── ownerDetails.html    # Owner detail with pets/visits
│   └── createOrUpdateOwnerForm.html  # Create/edit form
├── pets/
│   ├── createOrUpdatePetForm.html    # Pet form with type dropdown
│   └── createOrUpdateVisitForm.html  # Visit form with history
└── vets/
    └── vetList.html         # Paginated vet table with specialties
```

### CSS/Styling

- **Framework**: Bootstrap 5.3.8 (via WebJars)
- **Icons**: Font Awesome 4.7.0 (via WebJars)
- **Custom CSS**: `petclinic.css` (compiled from SCSS)
- **SCSS sources**: `header.scss`, `petclinic.scss`, `responsive.scss`, `typography.scss`

### Reusable Fragments

| Fragment | Parameters | Usage |
|----------|-----------|-------|
| `inputField` | label, name, type(text/date) | All forms |
| `selectField` | label, name, options | Pet type selection |
| `layout` | title, content | All pages |

## Cross-References

- [System Overview](../architecture/system-overview.md) - Technology stack
- [Data Models](../reference/data-models.md) - Entity definitions
- [API Reference](../reference/api-reference.md) - Endpoints
