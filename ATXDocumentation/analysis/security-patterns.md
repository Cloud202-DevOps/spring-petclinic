# Security Patterns

## Authentication & Authorization

**Status**: Not implemented

The application has no security layer configured. There is no:
- `spring-boot-starter-security` dependency
- Authentication mechanism (login/password, OAuth, etc.)
- Role-based access control
- CSRF protection (beyond Spring MVC defaults)

**Risk**: Medium — acceptable for a demo/sample application but not for production deployment.

## Input Validation

### Bean Validation (Jakarta Validation)

The application uses `@Valid` annotation on controller method parameters:

| Entity | Validations |
|--------|------------|
| Owner | `@NotBlank` (firstName, lastName, address, city), `@Size(max=30)` (firstName, lastName), `@Pattern("\d{10}")` (telephone) |
| NamedEntity | `@NotBlank` (name) |
| Person | `@NotBlank` (firstName, lastName), `@Size(max=30)` |
| Visit | `@NotBlank` (description) |

### Custom Validation

`PetValidator` implements `Validator` for:
- Name required (non-blank)
- Type required (new pets only)
- Birth date required

### Manual Validation in Controllers

- Birth date future check (PetController)
- Visit date future check (VisitController)
- Duplicate pet name check (PetController)
- Owner ID mismatch check (OwnerController)

## Mass Assignment Protection

**Pattern**: `WebDataBinder.setDisallowedFields("id", "*.id")`

Applied in:
- `OwnerController.setAllowedFields()` — prevents ID tampering on owner forms
- `PetController.initOwnerBinder()` — prevents ID tampering on owner
- `PetController.initPetBinder()` — prevents ID tampering on pet
- `VisitController.setAllowedFields()` — prevents ID tampering

This prevents attackers from injecting `id` values in form submissions to overwrite arbitrary records.

## SQL Injection Protection

**Status**: Protected via Spring Data JPA

All database access uses:
- Spring Data JPA derived query methods (parameterized by framework)
- `@Query` JPQL (parameterized, not native SQL)
- No raw SQL or string concatenation in queries

## Cross-Site Scripting (XSS) Protection

**Status**: Protected via Thymeleaf

Thymeleaf uses `th:text` which automatically HTML-escapes output. The templates use:
- `th:text` — escaped output (safe)
- `th:utext` — unescaped (not observed in templates)

## Sensitive Data Exposure

### Actuator Endpoints

**Risk**: High

```properties
management.endpoints.web.exposure.include=*
```

This exposes ALL actuator endpoints including:
- `/actuator/env` — environment variables (may contain secrets)
- `/actuator/configprops` — configuration properties
- `/actuator/heapdump` — JVM heap dump (contains in-memory data)
- `/actuator/threaddump` — thread state information

**Recommendation**: Restrict to health and info in production.

### Database Credentials

Docker Compose file exposes:
- MySQL: `MYSQL_ROOT_PASSWORD=` (empty root password), user `petclinic`/`petclinic`
- PostgreSQL: user `petclinic`/`petclinic`

These are development-only credentials and the `docker-compose.yml` is marked for local development use.

## Dependency Security

| Dependency | Known Vulnerabilities | Notes |
|-----------|----------------------|-------|
| Spring Boot 4.1.0 | None known at analysis time | Latest major |
| H2 Database | Historical CVEs in older versions | Managed version |
| MySQL Connector | Historical CVEs in older versions | Managed version |
| PostgreSQL Driver | Historical CVEs in older versions | Managed version |

## Security Recommendations

1. **Add Spring Security** for production deployments
2. **Restrict actuator endpoints** to authenticated admin users
3. **Enable CSRF protection** explicitly (Spring Security provides this)
4. **Add rate limiting** for search endpoints
5. **Implement proper error pages** that don't leak stack traces
6. **Add Content-Security-Policy headers**

## Related Documents

- [Error Handling](../behavior/error-handling.md)
- [Tech Debt](tech-debt.md)
- [Technical Debt Report](../technical-debt-report.md)
