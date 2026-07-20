# Code Metrics

## Size Metrics

| Metric | Value |
|--------|-------|
| Total source LOC (all files) | ~15,282 |
| Main Java source files | 30 |
| Test Java source files | 18 |
| Total Java files | 48 |
| HTML templates | 11 |
| SQL schema/data files | 7 |
| Configuration files (properties/yml) | 6 |
| SCSS source files | 4 |

## Package Metrics

| Package | Classes | Lines (est.) | Responsibility |
|---------|---------|-------------|----------------|
| `model` | 3 (+1 package-info) | ~80 | Base entities |
| `owner` | 11 (+1 package-info) | ~450 | Owner domain |
| `system` | 4 (+1 package-info) | ~100 | Infrastructure |
| `vet` | 5 (+1 package-info) | ~120 | Vet domain |
| Root (app) | 2 (+1 package-info) | ~40 | Bootstrap |

## Complexity Indicators

| Component | Cyclomatic Complexity | Notes |
|-----------|----------------------|-------|
| `OwnerController` | Medium | 7 endpoints, search routing logic |
| `PetController` | Medium | Duplicate name check, validation |
| `VisitController` | Low | Single create workflow |
| `VetController` | Low | 2 endpoints, simple pagination |
| `WelcomeController` | Trivial | Single return statement |
| `CrashController` | Trivial | Single throw statement |
| `PetValidator` | Low | 3 field checks |
| `PetTypeFormatter` | Low | Print/parse operations |
| `Owner` | Low-Medium | Pet collection management methods |

## Test Coverage

| Test Type | Count | Coverage Area |
|-----------|-------|---------------|
| Unit tests (`@WebMvcTest`) | 6 classes | Controllers (MockMvc) |
| Integration tests (`@DataJpaTest`) | 1 class | Repository/JPA operations |
| Full integration (`@SpringBootTest`) | 3 classes | H2, MySQL (Testcontainers), PostgreSQL (Docker Compose) |
| Utility | 1 class | Test helpers |
| Validator tests | 2 classes | Bean Validation, PetValidator |
| Total test classes | 18 | |

## Quality Tooling

| Tool | Purpose | Configuration |
|------|---------|---------------|
| JaCoCo 0.8.15 | Code coverage reporting | prepare-agent + report goals |
| Checkstyle 12.3.1 | Code style enforcement | Custom config at `src/checkstyle/` |
| Spring Java Format 0.0.47 | Spring-specific formatting | Validate phase |
| nohttp-checkstyle 0.0.11 | HTTP link validation | Validate phase |
| CycloneDX | SBOM generation | Compile phase |
| Maven Enforcer | Java version enforcement | Validate phase |

## Cross-References

- [Complexity Analysis](complexity-analysis.md) - Detailed complexity
- [Dependency Analysis](dependency-analysis.md) - Dependency metrics
- [Program Structure](../reference/program-structure.md) - File layout
