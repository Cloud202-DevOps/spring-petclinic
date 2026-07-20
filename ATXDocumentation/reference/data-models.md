# Data Models

## Entity Relationship Diagram (Text)

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│   owners     │       │    pets      │       │   visits     │
├──────────────┤       ├──────────────┤       ├──────────────┤
│ id (PK)      │──┐    │ id (PK)      │──┐    │ id (PK)      │
│ first_name   │  │    │ name         │  │    │ pet_id (FK)  │
│ last_name    │  │    │ birth_date   │  │    │ visit_date   │
│ address      │  └───>│ owner_id(FK) │  └───>│ description  │
│ city         │       │ type_id (FK) │       └──────────────┘
│ telephone    │       └──────────────┘
└──────────────┘              │
                              │
                    ┌─────────┘
                    ▼
              ┌──────────────┐
              │    types     │
              ├──────────────┤
              │ id (PK)      │
              │ name         │
              └──────────────┘

┌──────────────┐       ┌──────────────────┐       ┌──────────────┐
│    vets      │       │ vet_specialties  │       │ specialties  │
├──────────────┤       ├──────────────────┤       ├──────────────┤
│ id (PK)      │──────>│ vet_id (FK)      │<──────│ id (PK)      │
│ first_name   │       │ specialty_id(FK) │       │ name         │
│ last_name    │       └──────────────────┘       └──────────────┘
└──────────────┘
```

## JPA Entity Definitions

### BaseEntity

| Field | Type | Column | Constraints |
|-------|------|--------|-------------|
| id | Integer | id | @Id, @GeneratedValue(IDENTITY) |

### NamedEntity (extends BaseEntity)

| Field | Type | Column | Constraints |
|-------|------|--------|-------------|
| name | String | name | @NotBlank |

### Person (extends BaseEntity)

| Field | Type | Column | Constraints |
|-------|------|--------|-------------|
| firstName | String | first_name (snake_case) | @NotBlank, @Size(max=30), length=30 |
| lastName | String | last_name (snake_case) | @NotBlank, @Size(max=30), length=30 |

### Owner (extends Person) — Table: `owners`

| Field | Type | Column | Constraints |
|-------|------|--------|-------------|
| address | String | address | @NotBlank |
| city | String | city | @NotBlank |
| telephone | String | telephone | @NotBlank, @Pattern(`\d{10}`) |
| pets | List\<Pet\> | — | @OneToMany(CASCADE_ALL, EAGER), @JoinColumn(owner_id), @OrderBy(name) |

### Pet (extends NamedEntity) — Table: `pets`

| Field | Type | Column | Constraints |
|-------|------|--------|-------------|
| birthDate | LocalDate | birth_date | @DateTimeFormat(yyyy-MM-dd) |
| type | PetType | type_id (FK) | @ManyToOne |
| visits | Set\<Visit\> | — | @OneToMany(CASCADE_ALL, EAGER), @JoinColumn(pet_id), @OrderBy(date ASC) |

### PetType (extends NamedEntity) — Table: `types`

No additional fields.

### Visit (extends BaseEntity) — Table: `visits`

| Field | Type | Column | Constraints |
|-------|------|--------|-------------|
| date | LocalDate | visit_date | @DateTimeFormat(yyyy-MM-dd), default=tomorrow |
| description | String | description | @NotBlank |

### Vet (extends Person) — Table: `vets`

| Field | Type | Column | Constraints |
|-------|------|--------|-------------|
| specialties | Set\<Specialty\> | — | @ManyToMany(EAGER), @JoinTable(vet_specialties) |

### Specialty (extends NamedEntity) — Table: `specialties`

No additional fields.

### Vets (DTO)

| Field | Type | Annotations |
|-------|------|-------------|
| vets | List\<Vet\> | @XmlElement |

Class-level: `@XmlRootElement`

## Database Schema (H2 Variant)

Tables: `vets`, `specialties`, `vet_specialties`, `types`, `owners`, `pets`, `visits`

### Naming Strategy

The application uses `PhysicalNamingStrategySnakeCaseImpl` — Java camelCase fields map to snake_case columns automatically.

### Initialization

- Schema created from `db/{database}/schema.sql`
- Seed data from `db/{database}/data.sql`
- `spring.jpa.hibernate.ddl-auto=none` — Hibernate does NOT manage schema

## Related Documents

- [Interfaces](interfaces.md)
- [API Reference](api-reference.md)
- [Program Structure](program-structure.md)
