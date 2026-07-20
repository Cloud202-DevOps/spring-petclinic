# Security Patterns

## Authentication and Authorization

**Status**: No authentication or authorization implemented.

This is a sample/demo application with no security layer:
- No Spring Security dependency
- No login/logout functionality
- All endpoints publicly accessible
- No CSRF protection beyond Spring's defaults
- No role-based access control

## Input Validation

### Server-Side Validation (Present)

| Location | Mechanism | Fields |
|----------|-----------|--------|
| Owner entity | Bean Validation (`@NotBlank`, `@Size`, `@Pattern`) | firstName, lastName, address, city, telephone |
| Pet entity | Custom `PetValidator` | name, type, birthDate |
| Visit entity | Bean Validation (`@NotBlank`) | description |
| Controllers | `@InitBinder` disallows `id` field binding | Prevents mass assignment of IDs |

### Mass Assignment Protection

```java
@InitBinder
public void setAllowedFields(WebDataBinder dataBinder) {
    dataBinder.setDisallowedFields("id");
    dataBinder.setDisallowedFields("*.id");
}
```
- Present in `OwnerController`, `PetController`, `VisitController`
- Prevents clients from manipulating entity IDs via form submission

### SQL Injection Protection
- Spring Data JPA with parameterized queries (no raw SQL in application code)
- Named parameters in JPQL queries (`PetTypeRepository`)
- SQL initialization scripts use static values (sample data)

## Data Exposure

### Actuator Endpoints
- **Risk**: `management.endpoints.web.exposure.include=*` exposes ALL actuator endpoints
- **Impact**: Environment, beans, mappings, health details accessible without authentication
- **Recommendation**: Restrict exposure in production environments

### Database Credentials
- MySQL/PostgreSQL credentials use environment variables with defaults:
  - `${MYSQL_USER:petclinic}`, `${MYSQL_PASS:petclinic}`
  - `${POSTGRES_USER:petclinic}`, `${POSTGRES_PASS:petclinic}`
- Kubernetes deployment uses secrets for database credentials
- **Assessment**: Appropriate pattern for dev (defaults) and prod (env vars/secrets)

## XSS Protection

- Thymeleaf template engine auto-escapes `th:text` output by default
- No use of `th:utext` (unescaped) in templates
- Content-Type headers managed by Spring MVC

## Session Security

- Session-based locale storage (`SessionLocaleResolver`)
- No sensitive data stored in session
- Spring Boot default session configuration

## Infrastructure Security

### Kubernetes
- Database credentials stored as Kubernetes Secrets
- Service binding pattern for credential injection
- Container probes configured (liveness, readiness, startup)

### Docker Compose
- MySQL allows empty root password (`MYSQL_ALLOW_EMPTY_PASSWORD=true`) — dev only
- PostgreSQL uses simple credentials — dev only

## Security Recommendations

1. Add Spring Security for authentication/authorization in production
2. Restrict actuator endpoint exposure (`health,info` only for production)
3. Remove empty root password from Docker Compose for non-dev environments
4. Consider adding rate limiting for search endpoints
5. Add HTTPS configuration for production deployment

## Cross-References

- [Error Handling](../behavior/error-handling.md) - Exception patterns
- [System Overview](../architecture/system-overview.md) - Deployment model
- [Tech Debt](tech-debt.md) - Technical debt assessment
