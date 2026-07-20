# Structural Diagrams

## Component Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     Spring PetClinic Application                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │  <<controller>> │  │  <<controller>> │  │  <<controller>> │ │
│  │ OwnerController │  │  PetController  │  │ VisitController │ │
│  └────────┬────────┘  └───┬─────────┬──┘  └────────┬────────┘ │
│           │                │         │               │           │
│           ▼                ▼         ▼               ▼           │
│  ┌─────────────────┐  ┌─────────────────┐                      │
│  │ <<repository>>  │  │ <<repository>>  │                      │
│  │ OwnerRepository │  │PetTypeRepository│                      │
│  └────────┬────────┘  └────────┬────────┘                      │
│           │                     │                                │
│           ▼                     ▼                                │
│  ┌─────────────────────────────────────┐                        │
│  │           <<entity>>                 │                        │
│  │  Owner ──→ Pet ──→ Visit            │                        │
│  │              └──→ PetType            │                        │
│  └─────────────────────────────────────┘                        │
│                                                                   │
│  ┌─────────────────┐  ┌─────────────────┐                      │
│  │  <<controller>> │  │ <<repository>>  │                      │
│  │  VetController  │──▶│  VetRepository  │                      │
│  └─────────────────┘  └────────┬────────┘                      │
│                                 │                                │
│                                 ▼                                │
│                        ┌─────────────────┐                      │
│                        │    <<entity>>    │                      │
│                        │ Vet ──→ Specialty│                      │
│                        └─────────────────┘                      │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                  <<configuration>>                        │    │
│  │  CacheConfiguration │ WebConfiguration │ RuntimeHints    │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

## Class Hierarchy Diagram

```
                    ┌────────────────┐
                    │  Serializable  │
                    └───────┬────────┘
                            │
                    ┌───────┴────────┐
                    │  BaseEntity    │
                    │  ─────────     │
                    │  id: Integer   │
                    │  isNew(): bool │
                    └───┬────────┬───┘
                        │        │
           ┌────────────┘        └────────────┐
           │                                   │
   ┌───────┴────────┐                ┌────────┴───────┐
   │  NamedEntity   │                │    Person      │
   │  ──────────    │                │    ──────      │
   │  name: String  │                │  firstName     │
   └───┬───┬────┬───┘                │  lastName      │
       │   │    │                     └────┬──────┬───┘
       │   │    │                          │      │
       │   │    │                          │      │
   ┌───┘   │    └───┐              ┌──────┘      └──────┐
   │       │        │              │                     │
┌──┴──┐ ┌──┴───┐ ┌──┴──┐    ┌─────┴──┐           ┌─────┴──┐
│PetType│ │Spec. │ │ Pet │    │ Owner  │           │  Vet   │
└──────┘ └──────┘ └─────┘    └────────┘           └────────┘
                                  │
                            ┌─────┴──┐
                            │ Visit  │ (extends BaseEntity directly)
                            └────────┘
```

## Package Dependency Diagram

```
┌─────────────────────────────────────────────────┐
│            petclinic (root)                       │
│  PetClinicApplication, PetClinicRuntimeHints     │
└──────────┬────────────────────────┬──────────────┘
           │ imports                 │ imports
           ▼                        ▼
┌──────────────────┐    ┌───────────────────┐
│  petclinic.model │    │  petclinic.vet    │
│  ──────────────  │◀───│  ────────────     │
│  BaseEntity      │    │  Vet, Specialty   │
│  NamedEntity     │    │  VetController    │
│  Person          │    │  VetRepository    │
└────────┬─────────┘    └───────────────────┘
         │
         │ imports
         ▼
┌───────────────────┐
│  petclinic.owner  │
│  ──────────────── │
│  Owner, Pet       │
│  Visit, PetType   │
│  Controllers      │
│  Repositories     │
└───────────────────┘

┌───────────────────┐
│ petclinic.system  │  (independent - no app module deps)
│ ─────────────────  │
│ CacheConfiguration│
│ WebConfiguration  │
│ WelcomeController │
│ CrashController   │
└───────────────────┘
```

## Deployment Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Deployment Options                         │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Option 1: Local Development                                  │
│  ┌──────────────┐     ┌──────────────┐                      │
│  │  Spring Boot │────▶│  H2 (embed)  │                      │
│  │  (port 8080) │     │  In-memory   │                      │
│  └──────────────┘     └──────────────┘                      │
│                                                               │
│  Option 2: Docker Compose                                     │
│  ┌──────────────┐     ┌──────────────┐                      │
│  │  Spring Boot │────▶│ MySQL 9.7    │ (port 3306)          │
│  │  (port 8080) │     └──────────────┘                      │
│  │              │     ┌──────────────┐                      │
│  │              │────▶│ Postgres 18.4│ (port 5432)          │
│  └──────────────┘     └──────────────┘                      │
│                                                               │
│  Option 3: Kubernetes                                         │
│  ┌──────────────┐     ┌──────────────┐                      │
│  │   Pod(s)     │────▶│  DB Service  │                      │
│  │  Spring Boot │     │  (external)  │                      │
│  └──────────────┘     └──────────────┘                      │
│                                                               │
│  Option 4: GraalVM Native                                     │
│  ┌──────────────┐     ┌──────────────┐                      │
│  │ Native Image │────▶│  Any DB      │                      │
│  │  (fast start)│     │              │                      │
│  └──────────────┘     └──────────────┘                      │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```
