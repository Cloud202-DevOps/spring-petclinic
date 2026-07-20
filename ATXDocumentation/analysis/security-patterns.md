# Analysis - Security Patterns

## Authentication and Authorization

**Status**: None implemented.

The application has no authentication or authorization mechanism. All endpoints are publicly accessible.

## Input Validation

### Bean Validation (Jakarta)
| Entity | Field | Constraint |
|--------|-------|-----------|
| Person | firstName | `@NotBlank`, `@Size(max=30)` |
| Person | lastName | `@NotBlank`, `@Size(max=30)` |
| Owner | address | `@NotBlank` |
| Owner | city | `@NotBlank` |
| Owner | telephone | `@NotBlank`, `@Pattern("\\d{10}")` |
| NamedEntity | name | `@NotBlank` |
| Visit | description | `@NotBlank` |

### Custom Validation
| Validator | Checks |
|-----------|--------|
| PetValidator | name required, type required (new), birthDate required |
| PetController | Duplicate name check, future birthDate check |
| VisitController | Visit date must be in future |

### Data Binder Security
All controllers configure `WebDataBinder.setDisallowedFields("id", "*.id")` to prevent mass-assignment attacks on entity IDs.

## SQL Injection Protection

- **Spring Data JPA**: All repository queries use parameterized JPQL or derived query methods — no string concatenation in queries
- **Custom Query**: `@Query("SELECT ptype FROM PetType ptype ORDER BY ptype.name")` — no user input interpolation
- **SQL Init Scripts**: Static DDL/DML files, not user-influenced

## Cross-Site Scripting (XSS) Protection

- **Thymeleaf**: Uses `th:text` (which HTML-escapes output by default) throughout templates
- **No raw HTML injection**: No use of `th:utext` (unescaped) detected in templates

## Cross-Site Request Forgery (CSRF)

- **Status**: No Spring Security configured, so no CSRF protection
- **Risk**: Form submissions (POST) could be forged from external sites

## Session Management

- **Locale**: `SessionLocaleResolver` stores locale preference in HTTP session
- **No authentication session**: No login/logout mechanism

## Sensitive Data Exposure

### Actuator Endpoints
```properties
management.endpoints.web.exposure.include=*
```
All actuator endpoints exposed without authentication:
- `/actuator/env` — exposes environment variables (could contain secrets)
- `/actuator/configprops` — exposes configuration (could contain credentials)
- `/actuator/heapdump` — memory dump (contains runtime data)
- `/actuator/beans` — internal application structure

### Database Credentials
- MySQL/PostgreSQL credentials configured via environment variables (`MYSQL_USER`, `MYSQL_PASS`, etc.)
- Default credentials in properties files: `petclinic/petclinic`
- Docker Compose exposes MySQL with empty root password

## Cryptographic Patterns

No cryptographic operations detected in the application code.

## Security Recommendations

1. **Add Spring Security** — configure at minimum basic authentication for actuator
2. **Restrict actuator endpoints** — expose only `health`, `info`, `metrics` publicly
3. **Enable CSRF protection** — Spring Security provides this by default
4. **Add Content-Security-Policy headers** — prevent XSS in modern browsers
5. **Remove empty root password** — Docker Compose MySQL configuration

## Related Documentation

- [Code Metrics](code-metrics.md)
- [Technical Debt Report](../technical-debt-report.md)
- [Patterns](../architecture/patterns.md)
