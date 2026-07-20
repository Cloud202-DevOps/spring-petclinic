# Analysis - Code Metrics

## Source Code Statistics

| Metric | Value |
|--------|-------|
| Total source lines (Java, HTML, SQL, SCSS, properties) | ~5,585 |
| Java source files (main) | 24 |
| Java test files | 18 |
| Thymeleaf templates | 11 |
| SQL script files | 7 |
| Configuration files | 3 |

## Java Class Metrics

| Class | Lines (approx) | Methods | Fields |
|-------|-------|---------|--------|
| Owner | 75 | 12 | 4 |
| OwnerController | 85 | 8 | 2 |
| PetController | 90 | 9 | 3 |
| VisitController | 50 | 5 | 1 |
| VetController | 40 | 4 | 1 |
| Vet | 35 | 4 | 1 |
| Pet | 30 | 7 | 3 |
| Visit | 20 | 5 | 2 |
| PetValidator | 25 | 2 | 1 |
| PetTypeFormatter | 30 | 3 | 1 |
| CacheConfiguration | 15 | 2 | 0 |
| WebConfiguration | 25 | 3 | 0 |
| BaseEntity | 20 | 3 | 1 |
| Person | 25 | 4 | 2 |
| NamedEntity | 20 | 3 | 1 |

## Package Metrics

| Package | Classes | Interfaces | Total Files |
|---------|---------|------------|-------------|
| root | 2 | 0 | 2 |
| model | 3 | 0 | 3 (+1 package-info) |
| owner | 8 | 2 | 10 (+1 package-info) |
| system | 4 | 0 | 4 (+1 package-info) |
| vet | 4 | 1 | 5 (+1 package-info) |

## Annotation Usage

| Annotation | Count | Purpose |
|-----------|-------|---------|
| `@Entity` | 7 | JPA entities |
| `@Controller` | 5 | MVC controllers |
| `@MappedSuperclass` | 3 | Abstract entities |
| `@Configuration` | 2 | Spring config classes |
| `@GetMapping` | 10 | HTTP GET handlers |
| `@PostMapping` | 5 | HTTP POST handlers |
| `@Valid` | 5 | Bean Validation triggers |
| `@NotBlank` | 6 | Required string fields |
| `@Cacheable` | 2 | Cache annotations |
| `@InitBinder` | 4 | Data binder configs |
| `@ModelAttribute` | 6 | Model population |

## Test Coverage Indicators

| Test Class | Tests (estimated) | Type |
|-----------|-------------------|------|
| OwnerControllerTests | Unit (MockMvc) | Web slice |
| PetControllerTests | Unit (MockMvc) | Web slice |
| VisitControllerTests | Unit (MockMvc) | Web slice |
| VetControllerTests | Unit (MockMvc) | Web slice |
| PetTypeFormatterTests | Unit | Component |
| PetValidatorTests | Unit | Component |
| ValidatorTests | Unit | Model |
| ClinicServiceTests | Integration | Repository |
| PetClinicIntegrationTests | Integration | Full app |
| MySqlIntegrationTests | Integration | MySQL container |
| PostgresIntegrationTests | Integration | PostgreSQL |
| CrashControllerTests | Unit | Web |
| WelcomeControllerTests | Unit | Web |

## Related Documentation

- [Complexity Analysis](complexity-analysis.md)
- [Dependency Analysis](dependency-analysis.md)
- [Security Patterns](security-patterns.md)
