# Architecture Diagrams

## System Context Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        System Context                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│     ┌──────────┐                          ┌──────────────────┐      │
│     │  User    │                          │  Administrator   │      │
│     │ (Browser)│                          │  (Browser)       │      │
│     └────┬─────┘                          └────────┬─────────┘      │
│          │ HTTP (HTML forms)                        │ HTTP (Actuator) │
│          │                                         │                 │
│          ▼                                         ▼                 │
│  ┌───────────────────────────────────────────────────────┐          │
│  │              Spring PetClinic Application               │          │
│  │                                                         │          │
│  │  ┌─────────┐  ┌─────────┐  ┌──────────┐  ┌────────┐ │          │
│  │  │ Owner   │  │  Pet    │  │  Visit   │  │  Vet   │ │          │
│  │  │ Mgmt    │  │  Mgmt   │  │  Booking │  │  Dir   │ │          │
│  │  └─────────┘  └─────────┘  └──────────┘  └────────┘ │          │
│  │                                                         │          │
│  │  ┌─────────────────────────────────────────────────┐  │          │
│  │  │            Spring Boot Actuator                  │  │          │
│  │  │  health │ info │ metrics │ env │ caches         │  │          │
│  │  └─────────────────────────────────────────────────┘  │          │
│  └──────────────────────────┬────────────────────────────┘          │
│                              │                                        │
│                              │ JDBC                                   │
│                              ▼                                        │
│  ┌───────────────────────────────────────────────────────┐          │
│  │                    Database Layer                       │          │
│  │                                                         │          │
│  │  ┌─────────┐      ┌─────────┐      ┌─────────┐      │          │
│  │  │   H2    │      │  MySQL  │      │PostgreSQL│      │          │
│  │  │(default)│      │  9.7    │      │  18.4   │      │          │
│  │  └─────────┘      └─────────┘      └─────────┘      │          │
│  └───────────────────────────────────────────────────────┘          │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

## Integration Patterns

```
┌──────────────────────────────────────────────────────────┐
│                   Request Flow                             │
├──────────────────────────────────────────────────────────┤
│                                                            │
│  HTTP Request                                              │
│      │                                                     │
│      ▼                                                     │
│  ┌────────────────────┐                                   │
│  │ Embedded Tomcat    │                                   │
│  │ (Servlet Container)│                                   │
│  └─────────┬──────────┘                                   │
│            │                                               │
│            ▼                                               │
│  ┌────────────────────┐                                   │
│  │ DispatcherServlet  │                                   │
│  └─────────┬──────────┘                                   │
│            │                                               │
│            ├──▶ LocaleChangeInterceptor (i18n)            │
│            │                                               │
│            ▼                                               │
│  ┌────────────────────┐                                   │
│  │  @Controller       │                                   │
│  │  Handler Method    │                                   │
│  └─────────┬──────────┘                                   │
│            │                                               │
│            ├──▶ @ModelAttribute (data binding)             │
│            ├──▶ @InitBinder (security filtering)          │
│            ├──▶ @Valid (Bean Validation)                   │
│            │                                               │
│            ▼                                               │
│  ┌────────────────────┐                                   │
│  │  Repository        │                                   │
│  │  (Spring Data JPA) │                                   │
│  └─────────┬──────────┘                                   │
│            │                                               │
│            ├──▶ @Cacheable (Caffeine via JCache)          │
│            │                                               │
│            ▼                                               │
│  ┌────────────────────┐                                   │
│  │  Hibernate/JPA     │                                   │
│  │  Entity Manager    │                                   │
│  └─────────┬──────────┘                                   │
│            │                                               │
│            ▼                                               │
│  ┌────────────────────┐                                   │
│  │  HikariCP          │                                   │
│  │  Connection Pool   │                                   │
│  └─────────┬──────────┘                                   │
│            │                                               │
│            ▼                                               │
│  ┌────────────────────┐                                   │
│  │  Database (JDBC)   │                                   │
│  └────────────────────┘                                   │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

## Service Map

```
┌────────────────────────────────────────────────────────────┐
│                     Service Communication                    │
├────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────┐               │
│  │           Web Layer (Port 8080)          │               │
│  │                                           │               │
│  │  /              → WelcomeController       │               │
│  │  /owners/**     → OwnerController         │               │
│  │  /owners/*/pets → PetController           │               │
│  │  /owners/*/pets/*/visits → VisitController│               │
│  │  /vets.html     → VetController (HTML)    │               │
│  │  /vets          → VetController (JSON)    │               │
│  │  /oups          → CrashController         │               │
│  │  /actuator/**   → Spring Boot Actuator    │               │
│  └─────────────────────────────────────────┘               │
│                         │                                    │
│                         │ Internal calls                     │
│                         ▼                                    │
│  ┌─────────────────────────────────────────┐               │
│  │           Data Layer                      │               │
│  │                                           │               │
│  │  OwnerRepository  → owners, pets, visits  │               │
│  │  PetTypeRepository → types                │               │
│  │  VetRepository     → vets, specialties    │               │
│  │                     (CACHED)              │               │
│  └─────────────────────────────────────────┘               │
│                         │                                    │
│                         │ JDBC                               │
│                         ▼                                    │
│  ┌─────────────────────────────────────────┐               │
│  │     Database (profile-dependent)          │               │
│  │                                           │               │
│  │  Tables: owners, pets, visits, types,     │               │
│  │          vets, specialties,               │               │
│  │          vet_specialties                  │               │
│  └─────────────────────────────────────────┘               │
│                                                              │
└────────────────────────────────────────────────────────────┘
```

## Security Boundaries

```
┌────────────────────────────────────────────────────────────┐
│              Security Boundary Analysis                      │
├────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─ EXTERNAL (untrusted) ─────────────────────────────┐    │
│  │                                                      │    │
│  │  User Browser → HTTP Requests                       │    │
│  │                                                      │    │
│  └──────────────────────┬───────────────────────────────┘    │
│                          │                                    │
│                          ▼ WebDataBinder filtering            │
│                          │ (disallowedFields: id, *.id)      │
│                          │                                    │
│  ┌─ APPLICATION BOUNDARY ─────────────────────────────┐     │
│  │                                                      │     │
│  │  ┌──────────────┐                                   │     │
│  │  │ Input Valid. │ @Valid, @NotBlank, @Size, @Pattern│     │
│  │  └──────┬───────┘                                   │     │
│  │         │                                            │     │
│  │         ▼                                            │     │
│  │  ┌──────────────┐                                   │     │
│  │  │ Business     │ Custom validators, manual checks  │     │
│  │  │ Validation   │                                   │     │
│  │  └──────┬───────┘                                   │     │
│  │         │                                            │     │
│  │         ▼                                            │     │
│  │  ┌──────────────┐                                   │     │
│  │  │ Data Access  │ Parameterized queries (JPA/JPQL) │     │
│  │  └──────┬───────┘                                   │     │
│  │         │                                            │     │
│  └─────────┼────────────────────────────────────────────┘     │
│            │                                                   │
│            ▼                                                   │
│  ┌─ DATABASE BOUNDARY ──────────────────────────────────┐    │
│  │  Schema constraints (NOT NULL, VARCHAR lengths)       │    │
│  │  No stored procedures / triggers                      │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                              │
│  ⚠️ GAPS:                                                    │
│  - No authentication/authorization boundary                  │
│  - No HTTPS enforcement                                      │
│  - Actuator endpoints fully accessible                       │
│                                                              │
└────────────────────────────────────────────────────────────┘
```
