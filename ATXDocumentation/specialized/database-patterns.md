# Database Schemas and Query Patterns

## Schema Overview

The application uses SQL-based schema initialization with separate scripts per database type.

## Tables and Relationships

```
┌─────────┐     ┌──────┐     ┌────────┐
│  owners │────►│ pets  │────►│ visits │
│         │  1:N│      │  1:N│        │
└─────────┘     └──┬───┘     └────────┘
                   │
                   │ N:1
                   ▼
                ┌───────┐
                │ types  │
                └───────┘

┌──────┐     ┌─────────────────┐     ┌──────────────┐
│ vets │────►│ vet_specialties │◄────│ specialties  │
│      │  1:N│  (join table)   │  N:1│              │
└──────┘     └─────────────────┘     └──────────────┘
```

## Query Patterns (Spring Data JPA)

### Derived Queries (No SQL Written)
- `OwnerRepository.findByLastNameStartingWith(String, Pageable)` → `SELECT * FROM owners WHERE last_name LIKE ?% LIMIT ? OFFSET ?`
- `OwnerRepository.findById(Integer)` → `SELECT * FROM owners WHERE id = ?`
- `VetRepository.findAll()` → `SELECT * FROM vets` (with eager join fetch of specialties)
- `VetRepository.findAll(Pageable)` → `SELECT * FROM vets LIMIT ? OFFSET ?`

### Custom JPQL Query
- `PetTypeRepository.findPetTypes()` → `SELECT ptype FROM PetType ptype ORDER BY ptype.name`

### Cascade Operations
- Saving an Owner cascades to Pets and Visits (CascadeType.ALL)
- No explicit DELETE operations in the application code

## Hibernate Configuration

```properties
spring.jpa.hibernate.ddl-auto=none          # Schema managed by SQL scripts
spring.jpa.open-in-view=false               # No lazy loading outside transactions
spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategySnakeCaseImpl
spring.jpa.properties.hibernate.default_batch_fetch_size=16
```

## Performance Characteristics

| Aspect | Pattern | Impact |
|--------|---------|--------|
| Fetching | EAGER on all relations | Full object graph loaded always |
| Batch fetching | Size 16 | Reduces N+1 for batch operations |
| Pagination | PageRequest(page-1, 5) | 5 items per page |
| Caching | Caffeine via JCache | Vets cached in memory |
| Connection pool | HikariCP (default) | Managed by Spring Boot |

## Cross-References

- [Data Models](../reference/data-models.md)
- [Dependency Analysis](../analysis/dependency-analysis.md)
- [Components](../architecture/components.md)
