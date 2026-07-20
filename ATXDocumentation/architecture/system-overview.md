# Architecture - System Overview

## High-Level Architecture

Spring PetClinic follows a **layered MVC architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────┐
│                  Presentation Layer                   │
│  (Thymeleaf Templates + Bootstrap CSS + WebJars)     │
├─────────────────────────────────────────────────────┤
│                   Controller Layer                    │
│  (OwnerController, PetController, VisitController,   │
│   VetController, WelcomeController, CrashController) │
├─────────────────────────────────────────────────────┤
│                 Domain Model Layer                    │
│  (Owner, Pet, PetType, Visit, Vet, Specialty)        │
├─────────────────────────────────────────────────────┤
│                  Repository Layer                     │
│  (Spring Data JPA: OwnerRepository, VetRepository,   │
│   PetTypeRepository)                                 │
├─────────────────────────────────────────────────────┤
│                  Database Layer                       │
│  (H2 / MySQL / PostgreSQL via Spring profiles)       │
└─────────────────────────────────────────────────────┘
```

## Architectural Style

- **Pattern**: Server-side MVC with thin controllers
- **Data Access**: Repository pattern via Spring Data JPA
- **View**: Server-side rendered HTML (Thymeleaf)
- **Configuration**: Convention over configuration (Spring Boot auto-configuration)
- **Profiles**: Database switching via Spring profiles (h2, mysql, postgres)

## Deployment Model

- **Standalone**: Embedded Tomcat via Spring Boot
- **Container**: Docker Compose for development (MySQL/PostgreSQL)
- **Kubernetes**: Manifests in `k8s/` directory
- **Native**: GraalVM native image support via `PetClinicRuntimeHints`

## Key Architectural Decisions

1. **No Service Layer**: Controllers interact directly with repositories (appropriate for simple CRUD)
2. **Entity-as-DTO**: JPA entities are used directly in controllers/views (no separate DTOs)
3. **Eager Fetching**: Owner->Pets and Pet->Visits use `FetchType.EAGER` for simple view rendering
4. **Cache on Repository**: Vet data cached at repository level using JCache/Caffeine
5. **Open-in-View Disabled**: `spring.jpa.open-in-view=false` - explicit data loading required
6. **ID Generation**: `GenerationType.IDENTITY` for database-native auto-increment

## Cross-Cutting Concerns

| Concern | Implementation |
|---------|----------------|
| Caching | JCache + Caffeine (vets cache) |
| Internationalization | `SessionLocaleResolver` + `?lang=` parameter |
| Validation | Jakarta Bean Validation + custom `PetValidator` |
| Error Handling | Default Spring Boot error page + `CrashController` demo |
| Security | None (no authentication/authorization) |
| Monitoring | Spring Boot Actuator (all endpoints exposed) |

## Related Documentation

- [Components](components.md)
- [Dependencies](dependencies.md)
- [Patterns](patterns.md)
- [Project Overview](../project-overview.md)
