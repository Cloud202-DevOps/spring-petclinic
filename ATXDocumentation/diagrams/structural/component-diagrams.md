# Structural Diagrams

## Component Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                     Spring PetClinic Application                   │
│                                                                    │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                    Web Layer (Controllers)                    │  │
│  │                                                              │  │
│  │  ┌──────────────┐ ┌─────────────┐ ┌──────────────────────┐  │  │
│  │  │OwnerController│ │PetController│ │VisitController       │  │  │
│  │  └──────┬───────┘ └──────┬──────┘ └──────────┬───────────┘  │  │
│  │         │                │                    │              │  │
│  │  ┌──────┴───────┐ ┌─────┴──────┐             │              │  │
│  │  │VetController │ │WelcomeCtrl │             │              │  │
│  │  └──────┬───────┘ └────────────┘             │              │  │
│  └─────────┼────────────────┼────────────────────┼──────────────┘  │
│            │                │                    │                  │
│  ┌─────────┼────────────────┼────────────────────┼──────────────┐  │
│  │         ▼                ▼                    ▼               │  │
│  │  ┌─────────────┐ ┌────────────────┐ ┌─────────────────────┐ │  │
│  │  │OwnerRepo    │ │PetTypeRepo     │ │VetRepository        │ │  │
│  │  │(JpaRepo)    │ │(JpaRepo)       │ │(Repository+Cache)   │ │  │
│  │  └──────┬──────┘ └───────┬────────┘ └──────────┬──────────┘ │  │
│  │         Repository Layer (Spring Data JPA)                    │  │
│  └─────────┼────────────────┼────────────────────┼──────────────┘  │
│            │                │                    │                  │
│  ┌─────────▼────────────────▼────────────────────▼──────────────┐  │
│  │                    Database (H2/MySQL/PostgreSQL)              │  │
│  └───────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

## Class/Type Hierarchy Diagram

```
Serializable
└── BaseEntity (@MappedSuperclass)
    │   id: Integer (IDENTITY)
    │   isNew(): boolean
    │
    ├── NamedEntity (@MappedSuperclass)
    │   │   name: String (@NotBlank)
    │   │
    │   ├── PetType (@Entity, table: types)
    │   │
    │   ├── Specialty (@Entity, table: specialties)
    │   │
    │   └── Pet (@Entity, table: pets)
    │       birthDate: LocalDate
    │       type: PetType (ManyToOne)
    │       visits: Set<Visit> (OneToMany, CASCADE)
    │
    ├── Person (@MappedSuperclass)
    │   │   firstName: String (max 30)
    │   │   lastName: String (max 30)
    │   │
    │   ├── Owner (@Entity, table: owners)
    │   │   address, city, telephone
    │   │   pets: List<Pet> (OneToMany, CASCADE)
    │   │
    │   └── Vet (@Entity, table: vets)
    │       specialties: Set<Specialty> (ManyToMany)
    │
    └── Visit (@Entity, table: visits)
        date: LocalDate
        description: String
```

## Package Dependency Graph

```
┌─────────────────────────────────────────┐
│         model (base layer)               │
│  BaseEntity, NamedEntity, Person         │
└─────────────┬───────────────────────────┘
              │ (inheritance only)
    ┌─────────┼──────────┐
    ▼         ▼          ▼
┌────────┐ ┌───────┐ ┌────────┐
│ owner  │ │  vet  │ │ system │
│        │ │       │ │        │
│ (self- │ │(self- │ │ (no    │
│  cont.)│ │ cont.)│ │ domain)│
└────────┘ └───────┘ └────────┘
```

## Deployment Architecture

```
┌─────────────────────────────────────────────┐
│           Application Server                 │
│  ┌───────────────────────────────────────┐  │
│  │      Spring Boot (Embedded Tomcat)     │  │
│  │  ┌─────────────────────────────────┐  │  │
│  │  │   PetClinic Application (JAR)   │  │  │
│  │  │   - Controllers                 │  │  │
│  │  │   - Repositories                │  │  │
│  │  │   - Entities                    │  │  │
│  │  │   - Templates                   │  │  │
│  │  │   - Static Resources            │  │  │
│  │  └─────────────────────────────────┘  │  │
│  └───────────────────────────────────────┘  │
│                     │                        │
│              JDBC Connection                 │
│                     │                        │
│  ┌──────────────────▼────────────────────┐  │
│  │        Database                        │  │
│  │  ┌──────┐  ┌───────┐  ┌──────────┐   │  │
│  │  │  H2  │  │ MySQL │  │PostgreSQL│   │  │
│  │  │(embed)│  │(Docker)│ │(Docker)  │   │  │
│  │  └──────┘  └───────┘  └──────────┘   │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```
