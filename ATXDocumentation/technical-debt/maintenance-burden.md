# Maintenance Burden Assessment

## Overview

The Spring PetClinic has a relatively low maintenance burden due to its small size (~5,585 lines including templates and SQL) and use of framework conventions. However, several architectural decisions create ongoing maintenance overhead.

## High Maintenance Areas

### 1. Dual Build System (Maven + Gradle)

**Files**: `pom.xml`, `build.gradle`, `settings.gradle`, `gradlew`, `mvnw`

The project maintains both Maven and Gradle build configurations, requiring synchronized updates to:
- Dependency versions
- Plugin configurations
- Build profiles/tasks

**Impact**: Every dependency update must be applied twice. Configuration drift between the two build files is a persistent risk.

### 2. Multi-Database Schema Management

**Files**: `src/main/resources/db/h2/`, `src/main/resources/db/mysql/`, `src/main/resources/db/postgres/`

Three separate sets of DDL and DML scripts must be maintained in parallel:
- `schema.sql` (3 variants)
- `data.sql` (3 variants)

**Impact**: Schema changes require updating three separate SQL files with dialect-specific syntax.

### 3. Internationalization (i18n)

**Files**: `src/main/resources/messages/messages_*.properties` (9 locale files)

Nine language property files must be kept in sync:
- English, German, Spanish, Persian, Korean, Portuguese, Russian, Turkish, and default

**Impact**: Every new user-facing string requires updates across all locale files.

### 4. EAGER Fetch Strategy Maintenance

**Locations**: `Owner.java` (pets), `Pet.java` (visits), `Vet.java` (specialties)

All entity relationships use `FetchType.EAGER`, meaning:
- Performance implications must be continuously monitored
- Any new relationship additions automatically load eagerly
- No lazy-loading infrastructure exists if needed in the future

**Impact**: Performance degradation is silent and cumulative as data grows.

## Moderate Maintenance Areas

### 5. WebDataBinder Security Pattern

**Locations**: `OwnerController.java`, `PetController.java`, `VisitController.java`

Each controller manually configures `WebDataBinder.setDisallowedFields("id", "*.id")` to prevent mass assignment. This pattern:
- Must be remembered for every new controller
- Has no compile-time enforcement
- Requires understanding of the security implication

### 6. Custom Validation (PetValidator)

**Location**: `PetValidator.java`

A manual `Validator` implementation exists alongside Bean Validation annotations. This dual validation approach requires understanding which validation runs where.

### 7. Template Maintenance

**Files**: 11 Thymeleaf HTML templates in `src/main/resources/templates/`

Templates use fragments (`layout.html`, `inputField.html`, `selectField.html`) which is good for DRY but requires understanding the fragment composition model.

## Metrics

| Metric | Value |
|--------|-------|
| Source Files (Java) | 30 (main) + 18 (test) |
| Configuration Files | ~15 |
| Template Files | 11 |
| SQL Schema Files | 6 |
| i18n Files | 9 |
| Build Files | 2 (pom.xml + build.gradle) |
| Total Maintenance Surface | ~91 files |

## Complexity Hotspots

1. **OwnerController.java** (~130 lines): Most complex controller with CRUD, search, pagination
2. **PetController.java** (~130 lines): Pet CRUD with custom validation and owner association
3. **Owner.java** (~130 lines): Complex entity with pet management logic embedded

## Related Documents

- [Summary](summary.md)
- [Outdated Components](outdated-components.md)
- [Remediation Plan](remediation-plan.md)
- [Root Technical Debt Report](../technical-debt-report.md)
