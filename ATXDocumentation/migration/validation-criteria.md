# Validation Criteria

## Migration Success Criteria

### Mandatory (All Must Pass)

| # | Criterion | Verification Method |
|---|-----------|-------------------|
| 1 | Application compiles without errors | `./mvnw compile` or `./gradlew compileJava` |
| 2 | All existing unit tests pass | `./mvnw test` or `./gradlew test` |
| 3 | Application context loads | `PetClinicIntegrationTests` passes |
| 4 | H2 database initializes with schema and data | Application starts on default profile |
| 5 | All controller endpoints respond | Integration tests pass |
| 6 | Vet caching functions correctly | VetControllerTests pass |
| 7 | i18n works for all locales | I18nPropertiesSyncTest passes |
| 8 | No regression in existing functionality | Full test suite passes |

### Profile-Specific

| # | Criterion | Profile | Verification |
|---|-----------|---------|-------------|
| 9 | MySQL connectivity | mysql | MySqlIntegrationTests passes |
| 10 | PostgreSQL connectivity | postgres | PostgresIntegrationTests passes |

### GraalVM Native (Optional)

| # | Criterion | Verification |
|---|-----------|-------------|
| 11 | Native image compiles | `./mvnw -Pnative native:compile` |
| 12 | Native image starts and responds | Manual verification |

## Quality Gates

### Code Quality

| Gate | Tool | Threshold |
|------|------|-----------|
| Formatting | spring-javaformat | No violations |
| Checkstyle | nohttp-checkstyle | No violations |
| Code coverage | JaCoCo | No decrease from current |

### Dependency Health

| Gate | Criterion |
|------|-----------|
| No new CVEs | All dependencies checked against vulnerability databases |
| No version downgrades | All dependency versions >= current |
| BOM alignment | Spring Boot BOM resolves all managed versions |

### Functional Completeness

| Gate | Criterion |
|------|-----------|
| All endpoints operational | Every GET/POST endpoint returns expected response |
| Data persistence | Create/Update operations persist to database |
| Cascade operations | Owner → Pet → Visit cascade saves work |
| Validation | All validation rules enforced |

## Rollback Criteria

If any of these occur, rollback the migration:

1. Compilation failure that cannot be resolved
2. More than 10% of tests failing after migration
3. Application fails to start on any supported profile
4. Data loss or corruption detected
5. Security regression (new vulnerabilities introduced)

## Post-Migration Verification Checklist

- [ ] `./mvnw clean verify` passes (or `./gradlew clean check`)
- [ ] Application starts with `java -jar target/*.jar`
- [ ] Home page loads at `http://localhost:8080/`
- [ ] Owner search works
- [ ] Pet creation works
- [ ] Visit booking works
- [ ] Vet list loads (HTML and JSON)
- [ ] Actuator health endpoint responds: `/actuator/health`
- [ ] Build info available: `/actuator/info`

## Related Documents

- [Component Order](component-order.md)
- [Test Specifications](test-specifications.md)
- [Technical Debt Report](../technical-debt-report.md)
