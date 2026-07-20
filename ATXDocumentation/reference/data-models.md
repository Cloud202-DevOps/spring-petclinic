# Data Models

## Entity-Relationship Overview

```
owners (1) ──── (N) pets (1) ──── (N) visits
                     │
                     └── (N:1) types

vets (N) ──── (M) specialties
     via vet_specialties join table
```

## Database Tables

### owners
| Column | Type | Constraints |
|--------|------|-------------|
| id | INTEGER | PK, auto-increment |
| first_name | VARCHAR(30) | NOT NULL |
| last_name | VARCHAR(30) | NOT NULL |
| address | VARCHAR(255) | NOT NULL |
| city | VARCHAR(255) | NOT NULL |
| telephone | VARCHAR(255) | NOT NULL, 10-digit pattern |

### pets
| Column | Type | Constraints |
|--------|------|-------------|
| id | INTEGER | PK, auto-increment |
| name | VARCHAR(255) | - |
| birth_date | DATE | - |
| type_id | INTEGER | FK → types.id |
| owner_id | INTEGER | FK → owners.id |

### types
| Column | Type | Constraints |
|--------|------|-------------|
| id | INTEGER | PK, auto-increment |
| name | VARCHAR(255) | - |

### visits
| Column | Type | Constraints |
|--------|------|-------------|
| id | INTEGER | PK, auto-increment |
| pet_id | INTEGER | FK → pets.id |
| visit_date | DATE | - |
| description | VARCHAR(255) | NOT NULL |

### vets
| Column | Type | Constraints |
|--------|------|-------------|
| id | INTEGER | PK, auto-increment |
| first_name | VARCHAR(30) | - |
| last_name | VARCHAR(30) | - |

### specialties
| Column | Type | Constraints |
|--------|------|-------------|
| id | INTEGER | PK, auto-increment |
| name | VARCHAR(255) | - |

### vet_specialties (join table)
| Column | Type | Constraints |
|--------|------|-------------|
| vet_id | INTEGER | FK → vets.id |
| specialty_id | INTEGER | FK → specialties.id |

## JPA Mapping Details

### BaseEntity → All Entities
- `@Id @GeneratedValue(strategy = GenerationType.IDENTITY)`
- ID type: `Integer`

### Owner
- Table: `owners`
- `@OneToMany(cascade = ALL, fetch = EAGER) @JoinColumn(name = "owner_id") @OrderBy("name")`
- Pets loaded eagerly, ordered alphabetically

### Pet
- Table: `pets`
- `@ManyToOne @JoinColumn(name = "type_id")` → PetType
- `@OneToMany(cascade = ALL, fetch = EAGER) @JoinColumn(name = "pet_id") @OrderBy("date ASC")`
- Visits loaded eagerly, ordered chronologically

### Vet
- Table: `vets`
- `@ManyToMany(fetch = EAGER) @JoinTable(name = "vet_specialties", joinColumns = @JoinColumn(name = "vet_id"), inverseJoinColumns = @JoinColumn(name = "specialty_id"))`

## Naming Strategy

- Physical naming: `PhysicalNamingStrategySnakeCaseImpl` (camelCase → snake_case)
- Example: `firstName` → `first_name` column

## Sample Data (H2)

The `data.sql` pre-loads:
- 6 pet types (cat, dog, lizard, snake, bird, hamster)
- 10 owners with pets
- Multiple visits
- 6 veterinarians with specialties (radiology, surgery, dentistry)

## Cross-References

- [Interfaces](interfaces.md)
- [Program Structure](program-structure.md)
- [API Reference](api-reference.md)
- [Dependency Analysis](../analysis/dependency-analysis.md)
