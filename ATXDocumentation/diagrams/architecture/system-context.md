# Architecture Diagrams

## System Context

```
┌─────────────────────────────────────────────────────────┐
│                    External Context                       │
│                                                          │
│   ┌──────────┐                      ┌──────────────┐   │
│   │  Browser  │───── HTTP/80 ──────►│  PetClinic   │   │
│   │  (User)   │◄──── HTML/JSON ─────│  Application │   │
│   └──────────┘                      └──────┬───────┘   │
│                                             │            │
│                                    JDBC/5432 or 3306    │
│                                             │            │
│                                      ┌──────▼───────┐   │
│                                      │   Database    │   │
│                                      │ H2/MySQL/PG  │   │
│                                      └──────────────┘   │
└─────────────────────────────────────────────────────────┘
```

## Deployment Architecture (Kubernetes)

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                         │
│                                                              │
│  ┌────────────────────────────┐  ┌────────────────────────┐│
│  │   PetClinic Deployment     │  │   PostgreSQL Deployment ││
│  ├────────────────────────────┤  ├────────────────────────┤│
│  │ Image: dsyer/petclinic     │  │ Image: postgres:18.4   ││
│  │ Port: 8080                 │  │ Port: 5432             ││
│  │ Profile: postgres          │  │                        ││
│  │ Probes:                    │  │ Probes:                ││
│  │   /livez (liveness)        │  │   pg_isready (tcp)     ││
│  │   /readyz (readiness)      │  │                        ││
│  │                            │  │ Secret: demo-db        ││
│  │ Volume: /bindings/demo-db  │──►  (service binding)     ││
│  └─────────────┬──────────────┘  └────────────────────────┘│
│                │                                             │
│  ┌─────────────▼──────────────┐                             │
│  │   Service: petclinic       │                             │
│  │   Type: NodePort           │                             │
│  │   Port: 80 → 8080         │                             │
│  └────────────────────────────┘                             │
└─────────────────────────────────────────────────────────────┘
```

## Integration Patterns

```
┌─────────────────────────────────────────────────┐
│              Application Internal                 │
│                                                   │
│  ┌─────────┐    ┌──────────┐    ┌───────────┐  │
│  │ Browser │────│ Thymeleaf│────│Controllers│  │
│  │ Request │    │ Rendering│    │           │  │
│  └─────────┘    └──────────┘    └─────┬─────┘  │
│                                        │         │
│                              ┌─────────▼────┐   │
│                              │ Repositories  │   │
│                              │ (Spring Data) │   │
│                              └─────────┬────┘   │
│                                        │         │
│                              ┌─────────▼────┐   │
│                              │   JPA/Hib    │   │
│                              │   (ORM)      │   │
│                              └─────────┬────┘   │
│                                        │         │
│  ┌───────────┐               ┌─────────▼────┐  │
│  │  Caffeine │◄──── JCache ──│ HikariCP     │  │
│  │   Cache   │               │ Connection   │  │
│  └───────────┘               │ Pool         │  │
│                              └─────────┬────┘   │
└────────────────────────────────────────│────────┘
                                         │
                                    ┌────▼────┐
                                    │Database │
                                    └─────────┘
```

## Security Boundaries

```
┌─────────────────────────────────────────────────────┐
│                   NO SECURITY BOUNDARY               │
│                   (No Authentication)                 │
│                                                      │
│  ┌─────────────────────────────────────────────┐    │
│  │              All Endpoints                    │    │
│  │  /owners/** /vets/** /actuator/**            │    │
│  │         (Fully Open Access)                   │    │
│  └─────────────────────────────────────────────┘    │
│                                                      │
│  Only protection: @InitBinder disallows "id" fields  │
│  CSRF: Enabled by default (Spring Boot)              │
└─────────────────────────────────────────────────────┘
```

## Cross-References

- [Structural Diagrams](../structural/)
- [Behavioral Diagrams](../behavioral/)
- [System Overview](../../architecture/system-overview.md)
- [Security Patterns](../../analysis/security-patterns.md)
