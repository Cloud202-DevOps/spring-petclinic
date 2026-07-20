# Infrastructure and Deployment Configuration

## Docker Compose

**File**: `docker-compose.yml`

Provides two database containers for local development:

### MySQL Service
```yaml
image: mysql:9.7
ports: 3306:3306
environment:
  MYSQL_ROOT_PASSWORD: (empty)
  MYSQL_ALLOW_EMPTY_PASSWORD: true
  MYSQL_USER: petclinic
  MYSQL_PASSWORD: petclinic
  MYSQL_DATABASE: petclinic
volumes: ./conf.d:/etc/mysql/conf.d:ro
```

### PostgreSQL Service
```yaml
image: postgres:18.4
ports: 5432:5432
environment:
  POSTGRES_PASSWORD: petclinic
  POSTGRES_USER: petclinic
  POSTGRES_DB: petclinic
```

## Kubernetes (k8s/)

The `k8s/` directory contains Kubernetes manifests for container deployment. Specific manifests should be reviewed for production use.

## Spring Profiles

| Profile | Activation | Database | Config File |
|---------|-----------|----------|-------------|
| (default) | No profile set | H2 in-memory | `application.properties` |
| mysql | `--spring.profiles.active=mysql` | MySQL 9.7 | `application-mysql.properties` |
| postgres | `--spring.profiles.active=postgres` | PostgreSQL 18.4 | `application-postgres.properties` |

## GraalVM Native Image

Supported via:
- `native-maven-plugin` (GraalVM Build Tools)
- `PetClinicRuntimeHints.java` — registers reflection and resource hints

Build command: `./mvnw -Pnative native:compile`

### Registered Hints
- Resources: `db/*`, `db/*/*`, `messages/*`, `mysql-default-conf`
- Reflection: `BaseEntity`, `Person`, `Vet` (with Java serialization)

## Build Configurations

### Maven (`pom.xml`)
- Java 17 enforced via `maven-enforcer-plugin`
- Fat JAR via `spring-boot-maven-plugin`
- Code coverage via `jacoco-maven-plugin`
- SBOM via `cyclonedx-maven-plugin`
- Git info via `git-commit-id-maven-plugin`
- Reproducible builds: `project.build.outputTimestamp=2024-11-28T14:37:52Z`

### Gradle (`build.gradle`)
- Java 17 toolchain
- Same plugins as Maven (Spring Boot, native, CycloneDX, checkstyle, javaformat)
- JUnit Platform for testing

## CI/CD (`.github/`)

GitHub Actions workflows available in `.github/` directory for automated builds and testing.

## IDE Support

- **Gitpod**: `.gitpod.yml` for cloud IDE
- **DevContainers**: `.devcontainer/` for VS Code remote containers
- **EditorConfig**: `.editorconfig` for consistent formatting

## Related Documents

- [System Overview](../architecture/system-overview.md)
- [Dependencies](../architecture/dependencies.md)
- [Validation Criteria](../migration/validation-criteria.md)
