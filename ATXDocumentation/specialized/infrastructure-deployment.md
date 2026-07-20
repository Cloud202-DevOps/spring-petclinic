# Infrastructure and Deployment

## Docker Compose (Development)

### Services Defined

```yaml
services:
  mysql:
    image: mysql:9.7
    ports: ["3306:3306"]
    environment:
      MYSQL_ROOT_PASSWORD: ""
      MYSQL_ALLOW_EMPTY_PASSWORD: true
      MYSQL_USER: petclinic
      MYSQL_PASSWORD: petclinic
      MYSQL_DATABASE: petclinic

  postgres:
    image: postgres:18.4
    ports: ["5432:5432"]
    environment:
      POSTGRES_PASSWORD: petclinic
      POSTGRES_USER: petclinic
      POSTGRES_DB: petclinic
```

### Usage
- Start databases: `docker compose up -d`
- Run with MySQL: `./mvnw spring-boot:run -Dspring-boot.run.profiles=mysql`
- Run with PostgreSQL: `./mvnw spring-boot:run -Dspring-boot.run.profiles=postgres`

## Kubernetes Deployment

### Components

1. **PostgreSQL Database** (k8s/db.yml)
   - Secret with service binding type
   - ClusterIP Service on port 5432
   - Deployment with health probes (pg_isready)

2. **PetClinic Application** (k8s/petclinic.yml)
   - NodePort Service (80 → 8080)
   - Deployment with environment configuration
   - Volume mount for service binding credentials
   - Health probes: `/livez` (liveness), `/readyz` (readiness)

### Configuration
```yaml
env:
  - name: SPRING_PROFILES_ACTIVE
    value: postgres
  - name: SERVICE_BINDING_ROOT
    value: /bindings
```

## Container Image Build

No Dockerfile present. Uses Spring Boot's built-in OCI image builder:
```bash
./mvnw spring-boot:build-image
# or
./gradlew bootBuildImage
```

## GraalVM Native Image

```bash
./mvnw -Pnative native:compile
# or
./gradlew nativeCompile
```

Requires `PetClinicRuntimeHints` for reflection registration of:
- All JPA entity classes
- Resource patterns for templates and static files

## Cross-References

- [System Overview](../architecture/system-overview.md)
- [Architecture Diagrams](../diagrams/architecture/system-context.md)
- [Security Patterns](../analysis/security-patterns.md)
