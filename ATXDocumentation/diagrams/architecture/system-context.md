# Architecture Diagrams

## System Context Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        External Context                           │
│                                                                   │
│   ┌───────────┐                              ┌───────────────┐  │
│   │  Browser  │                              │  Database      │  │
│   │  (User)   │                              │  Server        │  │
│   └─────┬─────┘                              │ (MySQL/PG)    │  │
│         │                                    └───────┬───────┘  │
│         │ HTTP                                       │ JDBC     │
│         │                                            │          │
│   ┌─────▼────────────────────────────────────────────▼───────┐  │
│   │                                                           │  │
│   │              Spring PetClinic Application                  │  │
│   │                                                           │  │
│   │  - Owner/Pet/Visit Management                             │  │
│   │  - Vet Directory                                          │  │
│   │  - Health Monitoring (Actuator)                           │  │
│   │                                                           │  │
│   └───────────────────────────────────────────────────────────┘  │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

## Integration Patterns

```
┌────────────────────────────────────────────────────────┐
│                   No External Integrations               │
│                                                          │
│  The application is self-contained:                      │
│  - No external API calls                                 │
│  - No message queues                                     │
│  - No external authentication providers                  │
│  - No external caching services                          │
│  - Database is the only external dependency              │
│                                                          │
│  Integration Points (potential):                         │
│  ┌──────────────┐                                       │
│  │  /vets (JSON) │ ← Only REST-like endpoint            │
│  └──────────────┘    (could be consumed by other apps)  │
│                                                          │
│  ┌──────────────────────┐                               │
│  │  /actuator/* (JSON)   │ ← Monitoring integration     │
│  └──────────────────────┘    (Prometheus, Grafana, etc) │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

## Service Map

```
┌───────────────────────────────────────────────────────┐
│                    HTTP Port 8080                       │
│                                                        │
│  ┌─────────────────────────────────────────────────┐  │
│  │              Public Endpoints                    │  │
│  │                                                  │  │
│  │  /                    → Welcome page             │  │
│  │  /owners/**           → Owner management         │  │
│  │  /owners/*/pets/**    → Pet management           │  │
│  │  /owners/*/pets/*/visits/** → Visit management   │  │
│  │  /vets.html           → Vet list (HTML)          │  │
│  │  /vets                → Vet list (JSON)          │  │
│  │  /oups                → Error demo               │  │
│  └─────────────────────────────────────────────────┘  │
│                                                        │
│  ┌─────────────────────────────────────────────────┐  │
│  │              Actuator Endpoints                  │  │
│  │                                                  │  │
│  │  /actuator/health     → Health check             │  │
│  │  /actuator/info       → Build info               │  │
│  │  /actuator/metrics    → Metrics                  │  │
│  │  /actuator/env        → Environment ⚠️           │  │
│  │  /actuator/heapdump   → Memory dump ⚠️           │  │
│  └─────────────────────────────────────────────────┘  │
│                                                        │
│  ┌─────────────────────────────────────────────────┐  │
│  │              Database Connection                 │  │
│  │                                                  │  │
│  │  Default: jdbc:h2:mem:testdb (embedded)          │  │
│  │  MySQL:   jdbc:mysql://localhost/petclinic        │  │
│  │  Postgres:jdbc:postgresql://localhost/petclinic   │  │
│  └─────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────┘
```

## Security Boundaries

```
┌────────────────────────────────────────────────────────┐
│                  NO SECURITY BOUNDARIES                  │
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │  All endpoints accessible without authentication │    │
│  │                                                  │    │
│  │  Browser ──── HTTP (no TLS required) ──── App    │    │
│  │                                                  │    │
│  │  App ──── JDBC (plain credentials) ──── Database │    │
│  │                                                  │    │
│  │  No network segmentation enforced                │    │
│  │  No rate limiting                                │    │
│  │  No IP whitelist                                 │    │
│  └────────────────────────────────────────────────┘    │
│                                                          │
│  Recommended Security Zones:                             │
│  ┌──────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │  Public  │───>│ Application  │───>│  Database    │  │
│  │  (users) │    │ (auth check) │    │ (private NW) │  │
│  └──────────┘    └──────────────┘    └──────────────┘  │
│                                                          │
└────────────────────────────────────────────────────────┘
```
