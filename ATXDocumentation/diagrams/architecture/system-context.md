# Architecture Diagrams

## System Context Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        System Context                                 │
│                                                                       │
│                    ┌───────────────┐                                  │
│                    │   Browser     │                                  │
│                    │  (End User)   │                                  │
│                    └───────┬───────┘                                  │
│                            │ HTTP (port 8080)                         │
│                            ▼                                          │
│              ┌─────────────────────────────┐                         │
│              │   Spring PetClinic App      │                         │
│              │                             │                         │
│              │  ┌─────┐  ┌────┐  ┌─────┐  │                         │
│              │  │ MVC │  │JPA │  │Cache│  │                         │
│              │  └──┬──┘  └─┬──┘  └──┬──┘  │                         │
│              └─────┼───────┼────────┼─────┘                         │
│                    │       │        │                                 │
│                    │       ▼        ▼                                 │
│                    │  ┌─────────┐  ┌──────────┐                      │
│                    │  │Database │  │ Caffeine │                      │
│                    │  │H2/MySQL │  │ In-Memory│                      │
│                    │  │/Postgres│  │  Cache   │                      │
│                    │  └─────────┘  └──────────┘                      │
│                    │                                                  │
│                    ▼                                                  │
│              ┌──────────────┐                                        │
│              │  Static      │                                        │
│              │  Resources   │                                        │
│              │  (Bootstrap, │                                        │
│              │   Font Awe)  │                                        │
│              └──────────────┘                                        │
└─────────────────────────────────────────────────────────────────────┘
```

## Deployment Architecture (Kubernetes)

```
┌─────────────────────────────────────────────────────────┐
│                  Kubernetes Cluster                       │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │              petclinic Deployment                   │  │
│  │                                                    │  │
│  │  ┌──────────────────────────────────┐              │  │
│  │  │        Pod (workload)            │              │  │
│  │  │                                  │              │  │
│  │  │  Container: dsyer/petclinic      │              │  │
│  │  │  Port: 8080                      │              │  │
│  │  │  Profile: postgres               │              │  │
│  │  │                                  │              │  │
│  │  │  Volume: /bindings/secret        │              │  │
│  │  │    (projected from demo-db       │              │  │
│  │  │     Secret)                      │              │  │
│  │  │                                  │              │  │
│  │  │  Probes:                         │              │  │
│  │  │    liveness: /livez              │              │  │
│  │  │    readiness: /readyz            │              │  │
│  │  └──────────────────────────────────┘              │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                              │
│  ┌────────────────────┐   │ TCP:5432                     │
│  │  petclinic Service │   │                              │
│  │  NodePort 80→8080  │   ▼                              │
│  └────────────────────┘  ┌────────────────────────────┐  │
│                          │    demo-db Deployment       │  │
│                          │                            │  │
│                          │  Container: postgres:18.4  │  │
│                          │  Port: 5432               │  │
│                          │  Env from demo-db Secret   │  │
│                          │                            │  │
│                          │  Probes: TCP 5432          │  │
│                          └────────────────────────────┘  │
│                                                          │
│  ┌────────────────────┐  ┌─────────────────────────┐    │
│  │  demo-db Service   │  │  demo-db Secret         │    │
│  │  ClusterIP :5432   │  │  type: postgresql       │    │
│  └────────────────────┘  │  host/port/db/user/pass │    │
│                          └─────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

## Data Flow Diagram

```
┌──────────┐     HTTP Request      ┌───────────────┐
│  Browser │ ─────────────────────▶│  Controller   │
│          │◀───────────────────── │  (Spring MVC) │
│          │     HTML Response     └───────┬───────┘
└──────────┘                               │
                                           │ Method calls
                                           ▼
                              ┌─────────────────────────┐
                              │     Repository          │
                              │  (Spring Data JPA)      │
                              └─────────────┬───────────┘
                                            │
                              ┌─────────────┼───────────┐
                              │             │           │
                              ▼             ▼           ▼
                     ┌──────────┐  ┌─────────┐  ┌──────────┐
                     │   H2     │  │  MySQL  │  │ Postgres │
                     │(default) │  │(profile)│  │(profile) │
                     └──────────┘  └─────────┘  └──────────┘

                     ┌──────────────────────────────────────┐
                     │         Caching Layer                 │
                     │  VetRepository ─→ @Cacheable("vets") │
                     │       ↕                              │
                     │  Caffeine In-Memory Cache            │
                     └──────────────────────────────────────┘
```

## Service Communication Map

```
┌─────────────────────────────────────────┐
│           Single Monolith               │
│                                         │
│  No inter-service communication.        │
│  All components run in a single JVM.    │
│                                         │
│  External connections:                  │
│  ┌─────────┐      ┌──────────────┐     │
│  │ App JVM │─────▶│ Database     │     │
│  │         │ JDBC │ (H2/MySQL/PG)│     │
│  └─────────┘      └──────────────┘     │
│                                         │
│  No message queues, no REST calls       │
│  between services, no event bus.        │
└─────────────────────────────────────────┘
```

## Cross-References

- [Structural Diagrams](../structural/components.md) - Component diagrams
- [Behavioral Diagrams](../behavioral/sequences.md) - Sequence diagrams
- [System Overview](../../architecture/system-overview.md) - Architecture details
