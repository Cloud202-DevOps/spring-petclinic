# Code Metrics

## Summary

| Metric | Value |
|--------|-------|
| Total Source Lines (Java + templates + SQL + properties) | ~5,585 |
| Java Source Files (main) | 24 |
| Java Test Files | 18 |
| Template Files (HTML) | 11 |
| Configuration Files | ~15 |
| Total Files | ~91 |

## Source Code Breakdown

### By Module

| Module | Files | Approx Lines | Percentage |
|--------|-------|-------------|------------|
| owner | 12 | ~780 | 45% |
| vet | 6 | ~235 | 14% |
| system | 5 | ~160 | 9% |
| model | 4 | ~155 | 9% |
| root | 2 | ~60 | 3% |
| **Total main** | **24** | **~1,390** | **100%** |

### By File Type

| Type | Files | Purpose |
|------|-------|---------|
| .java (main) | 24 | Application source |
| .java (test) | 18 | Test source |
| .html | 11 | Thymeleaf templates |
| .properties | 12 | Config + i18n |
| .sql | 6 | Database schemas/data |
| .scss | 1+ | CSS source |
| .xml/.gradle | 3 | Build configs |

## Complexity Indicators

### Lines Per File (Java Main - Top 5)

| File | Lines | Complexity |
|------|-------|------------|
| PetController.java | ~140 | Moderate |
| OwnerController.java | ~130 | Moderate |
| Owner.java | ~130 | Moderate |
| VisitController.java | ~80 | Low |
| Pet.java | ~68 | Low |

### Average File Size

- **Main Java files**: ~58 lines/file
- **Entity files**: ~65 lines/file
- **Controller files**: ~95 lines/file
- **Repository files**: ~40 lines/file

## Code Quality Indicators

| Indicator | Status | Notes |
|-----------|--------|-------|
| Consistent formatting | Yes | spring-javaformat enforced |
| Checkstyle compliance | Yes | nohttp + spring rules |
| Code coverage tooling | Yes | JaCoCo configured |
| SBOM generation | Yes | CycloneDX plugin |
| License headers | Yes | Apache 2.0 on all files |
| Package-info files | Yes | All packages documented |

## Test Metrics

| Category | Files | Description |
|----------|-------|-------------|
| Unit tests | 8 | Controller + Formatter + Validator tests |
| Integration tests | 5 | DB + application context tests |
| Utility | 1 | EntityUtils helper |
| Total test files | 18 | |

## Related Documents

- [Complexity Analysis](complexity-analysis.md)
- [Dependency Analysis](dependency-analysis.md)
- [Tech Debt](tech-debt.md)
