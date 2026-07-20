# Reference - Data Models

## Entity Relationship Diagram (Text)

```
┌─────────────┐       ┌──────────────┐       ┌─────────────┐
│   owners    │──1:N──│     pets     │──N:1──│    types    │
│             │       │              │       │             │
│ id (PK)     │       │ id (PK)      │       │ id (PK)     │
│ first_name  │       │ name         │       │ name        │
│ last_name   │       │ birth_date   │       └─────────────┘
│ address     │       │ type_id (FK) │
│ city        │       │ owner_id (FK)│
│ telephone   │       └──────┬───────┘
└─────────────┘              │
                             │1:N
                      ┌──────┴───────┐
                      │    visits    │
                      │              │
                      │ id (PK)      │
                      │ pet_id (FK)  │
                      │ visit_date   │
                      │ description  │
                      └──────────────┘

┌─────────────┐       ┌────────────────────┐       ┌──────────────┐
│    vets     │──N:M──│  vet_specialties   │──N:M──│ specialties  │
│             │       │                    │       │              │
│ id (PK)     │       │ vet_id (FK)        │       │ id (PK)      │
│ first_name  │       │ specialty_id (FK)  │       │ name         │
│ last_name   │       └────────────────────┘       └──────────────┘
└─────────────┘
```

## Entity Definitions

### BaseEntity
| Field | Type | Annotations | Constraints |
|-------|------|-------------|-------------|
| `id` | `Integer` | `@Id`, `@GeneratedValue(IDENTITY)` | Auto-generated primary key |

### NamedEntity (extends BaseEntity)
| Field | Type | Annotations | Constraints |
|-------|------|-------------|-------------|
| `name` | `String` | `@Column`, `@NotBlank` | Not blank |

### Person (extends BaseEntity)
| Field | Type | Annotations | Constraints |
|-------|------|-------------|-------------|
| `firstName` | `String` | `@Column(length=30)`, `@Size(max=30)`, `@NotBlank` | Max 30 chars, not blank |
| `lastName` | `String` | `@Column(length=30)`, `@Size(max=30)`, `@NotBlank` | Max 30 chars, not blank |

### Owner (extends Person) → Table: `owners`
| Field | Type | Annotations | Constraints |
|-------|------|-------------|-------------|
| `address` | `String` | `@Column`, `@NotBlank` | Not blank |
| `city` | `String` | `@Column`, `@NotBlank` | Not blank |
| `telephone` | `String` | `@Column`, `@NotBlank`, `@Pattern("\\d{10}")` | Exactly 10 digits |
| `pets` | `List<Pet>` | `@OneToMany(CASCADE ALL, EAGER)`, `@JoinColumn(owner_id)`, `@OrderBy("name")` | Final list |

### Pet (extends NamedEntity) → Table: `pets`
| Field | Type | Annotations | Constraints |
|-------|------|-------------|-------------|
| `birthDate` | `LocalDate` | `@Column`, `@DateTimeFormat("yyyy-MM-dd")` | — |
| `type` | `PetType` | `@ManyToOne`, `@JoinColumn(type_id)` | — |
| `visits` | `Set<Visit>` | `@OneToMany(CASCADE ALL, EAGER)`, `@JoinColumn(pet_id)`, `@OrderBy("date ASC")` | Final LinkedHashSet |

### PetType (extends NamedEntity) → Table: `types`
No additional fields.

### Visit (extends BaseEntity) → Table: `visits`
| Field | Type | Annotations | Constraints |
|-------|------|-------------|-------------|
| `date` | `LocalDate` | `@Column(visit_date)`, `@DateTimeFormat("yyyy-MM-dd")` | Default: tomorrow |
| `description` | `String` | `@NotBlank` | Not blank |

### Vet (extends Person) → Table: `vets`
| Field | Type | Annotations | Constraints |
|-------|------|-------------|-------------|
| `specialties` | `Set<Specialty>` | `@ManyToMany(EAGER)`, `@JoinTable(vet_specialties)` | — |

### Specialty (extends NamedEntity) → Table: `specialties`
No additional fields.

### Vets (non-entity wrapper)
| Field | Type | Annotations |
|-------|------|-------------|
| `vets` | `List<Vet>` | `@XmlElement` |

## Database Indexes

| Table | Index | Column(s) |
|-------|-------|-----------|
| vets | vets_last_name | last_name |
| specialties | specialties_name | name |
| types | types_name | name |
| owners | owners_last_name | last_name |
| pets | pets_name | name |
| visits | visits_pet_id | pet_id |

## Related Documentation

- [Program Structure](program-structure.md)
- [Interfaces](interfaces.md)
- [API Reference](api-reference.md)
