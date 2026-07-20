# Data Models

## Entity Relationship Diagram

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│   owners     │       │    pets      │       │   visits     │
├──────────────┤       ├──────────────┤       ├──────────────┤
│ id (PK)      │──┐    │ id (PK)      │──┐    │ id (PK)      │
│ first_name   │  │    │ name         │  │    │ pet_id (FK)  │
│ last_name    │  │    │ birth_date   │  │    │ visit_date   │
│ address      │  └───▶│ owner_id(FK) │  └───▶│ description  │
│ city         │       │ type_id (FK) │       └──────────────┘
│ telephone    │       └──────┬───────┘
└──────────────┘              │
                              ▼
                       ┌──────────────┐
                       │    types     │
                       ├──────────────┤
                       │ id (PK)      │
                       │ name         │
                       └──────────────┘

┌──────────────┐       ┌────────────────────┐       ┌──────────────┐
│    vets      │       │  vet_specialties   │       │ specialties  │
├──────────────┤       ├────────────────────┤       ├──────────────┤
│ id (PK)      │──────▶│ vet_id (FK)        │◀──────│ id (PK)      │
│ first_name   │       │ specialty_id (FK)  │       │ name         │
│ last_name    │       └────────────────────┘       └──────────────┘
└──────────────┘
```

## Entity Definitions

### BaseEntity
| Field | Type | Constraints |
|-------|------|-------------|
| id | Integer | `@Id`, `@GeneratedValue(IDENTITY)` |

### NamedEntity (extends BaseEntity)
| Field | Type | Constraints |
|-------|------|-------------|
| name | String | `@NotBlank`, `@Column` |

### Person (extends BaseEntity)
| Field | Type | Constraints |
|-------|------|-------------|
| firstName | String | `@NotBlank`, `@Size(max=30)`, `@Column(length=30)` |
| lastName | String | `@NotBlank`, `@Size(max=30)`, `@Column(length=30)` |

### Owner (extends Person)
| Field | Type | Constraints | JPA Mapping |
|-------|------|-------------|-------------|
| address | String | `@NotBlank` | `@Column` |
| city | String | `@NotBlank` | `@Column` |
| telephone | String | `@NotBlank`, `@Pattern(\d{10})` | `@Column` |
| pets | List&lt;Pet&gt; | — | `@OneToMany(cascade=ALL, fetch=EAGER)`, `@JoinColumn(name="owner_id")`, `@OrderBy("name")` |

### Pet (extends NamedEntity)
| Field | Type | Constraints | JPA Mapping |
|-------|------|-------------|-------------|
| birthDate | LocalDate | — | `@Column`, `@DateTimeFormat("yyyy-MM-dd")` |
| type | PetType | — | `@ManyToOne`, `@JoinColumn(name="type_id")` |
| visits | Set&lt;Visit&gt; | — | `@OneToMany(cascade=ALL, fetch=EAGER)`, `@JoinColumn(name="pet_id")`, `@OrderBy("date ASC")` |

### PetType (extends NamedEntity)
- No additional fields
- Table: `types`

### Visit (extends BaseEntity)
| Field | Type | Constraints | JPA Mapping |
|-------|------|-------------|-------------|
| date | LocalDate | — | `@Column(name="visit_date")`, `@DateTimeFormat("yyyy-MM-dd")` |
| description | String | `@NotBlank` | default column |

### Vet (extends Person)
| Field | Type | Constraints | JPA Mapping |
|-------|------|-------------|-------------|
| specialties | Set&lt;Specialty&gt; | — | `@ManyToMany(fetch=EAGER)`, `@JoinTable(name="vet_specialties")` |

### Specialty (extends NamedEntity)
- No additional fields
- Table: `specialties`

### Vets (XML Wrapper)
| Field | Type | Annotations |
|-------|------|-------------|
| vets | List&lt;Vet&gt; | `@XmlElement`, `@XmlRootElement` |

## Database Tables

| Table | Primary Key | Foreign Keys | Indexes |
|-------|------------|--------------|---------|
| owners | id (auto) | — | last_name |
| pets | id (auto) | owner_id → owners, type_id → types | name |
| visits | id (auto) | pet_id → pets | pet_id |
| types | id (auto) | — | name |
| vets | id (auto) | — | last_name |
| specialties | id (auto) | — | name |
| vet_specialties | (composite) | vet_id → vets, specialty_id → specialties | unique(vet_id, specialty_id) |

## Sample Data

- 10 owners, 13 pets, 4 visits
- 6 vets, 3 specialties, 6 pet types

## Cross-References

- [Interfaces](interfaces.md) - Repository contracts
- [API Reference](api-reference.md) - Endpoints
- [Program Structure](program-structure.md) - File layout
