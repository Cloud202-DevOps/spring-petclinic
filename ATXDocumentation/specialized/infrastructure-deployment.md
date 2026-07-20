# Specialized - Infrastructure and Deployment

## Docker Compose Configuration

### Services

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
    volumes: ["./conf.d:/etc/mysql/conf.d:ro"]

  postgres:
    image: postgres:18.4
    ports: ["5432:5432"]
    environment:
      POSTGRES_PASSWORD: petclinic
      POSTGRES_USER: petclinic
      POSTGRES_DB: petclinic
```

## Kubernetes Deployment

The project includes a `k8s/` directory with Kubernetes manifests for deployment.

## GraalVM Native Image Support

### Runtime Hints (`PetClinicRuntimeHints.java`)

Registers resources and reflection for native compilation:
- **Resources**: `db/*`, `db/*/*`, `messages/*`, `mysql-default-conf`
- **Reflection (serialization)**: `BaseEntity`, `Person`, `Vet`

### Build Plugins
- **Maven**: `org.graalvm.buildtools:native-maven-plugin`
- **Gradle**: `org.graalvm.buildtools.native:1.1.2`

## Build Systems

### Maven (`pom.xml`)
- Primary build tool
- Profiles: `css` (SCSS compilation), `m2e` (Eclipse IDE)
- Enforces Java 17 minimum
- Reproducible builds via `project.build.outputTimestamp`

### Gradle (`build.gradle`)
- Alternative build tool
- Same dependencies and plugins as Maven
- Uses `io.spring.dependency-management` for BOM resolution

## CI/CD Configuration

The `.github/` directory likely contains GitHub Actions workflows (excluded from analysis per transformation rules).

## Spring Boot Actuator

Provides production-ready features:
- **Build Info**: Generated at build time via `spring-boot-maven-plugin:build-info`
- **Git Info**: `git-commit-id-maven-plugin` generates git.properties
- **SBOM**: `cyclonedx-maven-plugin` generates Software Bill of Materials
- **All endpoints exposed**: `management.endpoints.web.exposure.include=*`

## Environment Variable Configuration

| Variable | Default | Profile | Purpose |
|----------|---------|---------|---------|
| `MYSQL_URL` | `jdbc:mysql://localhost/petclinic` | mysql | MySQL connection URL |
| `MYSQL_USER` | `petclinic` | mysql | MySQL username |
| `MYSQL_PASS` | `petclinic` | mysql | MySQL password |
| `POSTGRES_URL` | `jdbc:postgresql://localhost/petclinic` | postgres | PostgreSQL URL |
| `POSTGRES_USER` | `petclinic` | postgres | PostgreSQL username |
| `POSTGRES_PASS` | `petclinic` | postgres | PostgreSQL password |
