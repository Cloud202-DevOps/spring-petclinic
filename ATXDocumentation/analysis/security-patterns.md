# Security Patterns

## Authentication & Authorization

**Status**: No security layer present.

The application does not include `spring-boot-starter-security` and has no authentication or authorization mechanisms. This is acceptable for a sample/demo application but represents a gap for production deployment.

## Input Validation

### Data Binding Protection
All controllers implement `@InitBinder` to prevent mass-assignment attacks:
```java
@InitBinder
public void setAllowedFields(WebDataBinder dataBinder) {
    dataBinder.setDisallowedFields("id", "*.id");
}
```
This prevents clients from injecting or overriding entity IDs through form submissions.

### Bean Validation
- `Owner`: `@NotBlank` on address, city, telephone; `@Pattern(regexp = "\\d{10}")` on telephone; `@Size(max = 30)` on names
- `Visit`: `@NotBlank` on description
- `Person`: `@NotBlank` and `@Size(max = 30)` on firstName, lastName
- Custom `PetValidator` for Pet entity

### Business Logic Validation
- Owner ID mismatch detection in update operations
- Duplicate pet name detection within owner scope
- Future date enforcement for visits
- Birth date cannot be in the future for pets

## Data Access Security

### SQL Injection Prevention
- Spring Data JPA with parameterized queries (query derivation)
- No raw SQL queries or string concatenation in queries
- All database access through repository abstraction

### Database Credentials
- External configuration via environment variables: `${MYSQL_URL}`, `${MYSQL_USER}`, `${MYSQL_PASS}`
- PostgreSQL: `${POSTGRES_URL}`, `${POSTGRES_USER}`, `${POSTGRES_PASS}`
- H2: In-memory, no credentials (development only)

## Web Security

### CSRF Protection
- Spring Boot 4.1.0 with Spring MVC includes CSRF protection by default for form submissions
- Thymeleaf templates automatically include CSRF tokens

### Content Security
- Static resources served with cache control: `max-age=12h`
- No custom CORS configuration (not needed for server-rendered app)

## Actuator Security Concern

```properties
management.endpoints.web.exposure.include=*
```

All Actuator endpoints are exposed without restriction. In production, this should be limited to only necessary endpoints and protected by authentication.

**Exposed endpoints include**:
- `/actuator/env` - Shows environment variables (may contain secrets)
- `/actuator/configprops` - Shows configuration properties
- `/actuator/beans` - Shows all Spring beans
- `/actuator/heapdump` - Full heap dump
- `/actuator/threaddump` - Thread dump

## Kubernetes Security

### Secret Management (k8s/db.yml)
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: demo-db
type: servicebinding.io/postgresql
stringData:
  username: petclinic
  password: petclinic
```
- Uses Kubernetes Secrets for database credentials
- Service Binding specification for credential injection
- Note: `stringData` with plaintext values in YAML is only suitable for demo purposes

## Docker Compose Security Concerns

```yaml
environment:
  - MYSQL_ROOT_PASSWORD=
  - MYSQL_ALLOW_EMPTY_PASSWORD=true
```
- MySQL root password is empty (development only)
- Acceptable for local development, not for production

## Security Recommendations

| Priority | Recommendation |
|----------|---------------|
| High | Add Spring Security for authentication/authorization |
| High | Restrict Actuator endpoint exposure in production |
| Medium | Use encrypted Kubernetes Secrets (SealedSecrets or external secrets) |
| Low | Add rate limiting for form submissions |
| Low | Add Content-Security-Policy headers |

## Cross-References

- [Error Handling](../behavior/error-handling.md)
- [Patterns](../architecture/patterns.md)
- [Technical Debt Report](../technical-debt-report.md)
