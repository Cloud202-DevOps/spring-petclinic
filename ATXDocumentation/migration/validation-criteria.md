# Validation Criteria

## Migration Success Criteria

### Build Validation

| Criterion | Command | Expected |
|-----------|---------|----------|
| Maven compilation | `./mvnw compile` | BUILD SUCCESS |
| Gradle compilation | `./gradlew compileJava` | BUILD SUCCESSFUL |
| Maven tests | `./mvnw test` | All tests pass |
| Gradle tests | `./gradlew test` | All tests pass |
| Checkstyle | `./mvnw checkstyle:check` | No violations |
| Native image build | `./mvnw -Pnative native:compile` | Builds successfully |

### Runtime Validation

| Criterion | Verification |
|-----------|-------------|
| Application starts | `curl http://localhost:8080/` returns 200 |
| Database initialized | H2 console shows tables with data |
| Owner operations work | Create/read/update owner succeeds |
| Pet operations work | Add/edit pet for owner succeeds |
| Visit booking works | Book visit with future date succeeds |
| Vet listing works | `/vets.html` shows paginated vets |
| REST endpoint works | `/vets` returns JSON |
| Actuator works | `/actuator/health` returns UP |
| i18n works | `/?lang=de` renders German labels |
| Caching works | Second vet query served from cache |

### Compatibility Validation

| Criterion | Verification |
|-----------|-------------|
| H2 profile | Default startup with H2 works |
| MySQL profile | `--spring.profiles.active=mysql` with container |
| PostgreSQL profile | `--spring.profiles.active=postgres` with container |
| Docker Compose | `docker compose up` starts databases |
| Kubernetes | Manifests deploy successfully |

### Code Quality Validation

| Criterion | Verification |
|-----------|-------------|
| No deprecation warnings | Compilation produces no warnings |
| Test coverage maintained | JaCoCo report shows no regression |
| No security regressions | InitBinder restrictions still in place |
| No API changes | All endpoints respond as before |

## Rollback Criteria

If any of the following occur, migration should be rolled back:
- More than 10% of tests fail after migration
- Application fails to start
- Data corruption or loss detected
- Security vulnerability introduced

## Cross-References

- [Component Order](component-order.md)
- [Test Specifications](test-specifications.md)
- [Technical Debt Report](../technical-debt-report.md)
