# Maintenance Burden

## Areas Requiring Significant Maintenance Attention

### 1. EAGER Fetch Strategy (Low)

**Location**: All JPA entity relationships
- `Owner` → `Pet`: `@OneToMany(fetch = FetchType.EAGER)` (Owner.java:56)
- `Pet` → `Visit`: `@OneToMany(fetch = FetchType.EAGER)` (Pet.java:52)
- `Vet` → `Specialty`: `@ManyToMany(fetch = FetchType.EAGER)` (Vet.java:47)

**Impact**: Every query that loads an entity also loads all associated entities, leading to potential N+1 query patterns. For this sample application the dataset is small, but this pattern does not scale.

**Maintenance Cost**: Requires careful monitoring if the application is extended with larger datasets.

### 2. SQL Schema Management (Low)

**Location**: `src/main/resources/db/{h2,mysql,postgres}/`

**Description**: Schema is managed via SQL init scripts (`schema.sql`, `data.sql`) per database type. There are three separate sets of DDL/DML scripts for H2, MySQL, and PostgreSQL.

**Impact**: Any schema change must be replicated across all three database variants. There is no migration tool (e.g., Flyway, Liquibase) to manage schema evolution.

### 3. Internationalization Message Files (Low)

**Location**: `src/main/resources/messages/`

**Description**: 9 language property files (de, en, es, fa, ko, pt, ru, tr + default) must be kept in sync.

**Impact**: Adding new messages requires updating all locale files. The `I18nPropertiesSyncTest` test class validates synchronization, which is a good practice.

### 4. Dual Build System (Low)

**Location**: `pom.xml` + `build.gradle` + `settings.gradle`

**Description**: Project maintains both Maven and Gradle build configurations. Both must be kept in sync for dependency versions and plugin configurations.

**Impact**: Any dependency change must be made in both build files.

### 5. Legacy CSS Build (Low)

**Location**: `src/main/scss/`, Maven `css` profile with libsass plugin

**Description**: SCSS compilation uses `libsass-maven-plugin:0.3.4`. LibSass has been deprecated in favor of Dart Sass since 2020.

**Impact**: LibSass is no longer receiving new features and will eventually become incompatible with newer CSS specifications.

## Maintenance Complexity Matrix

| Area | Files Affected | Sync Required | Automated Tests |
|------|---------------|---------------|-----------------|
| EAGER fetching | 3 entities | No | No specific test |
| SQL schemas | 6 SQL files | Yes (3 DBs) | Integration tests |
| i18n messages | 9 property files | Yes | I18nPropertiesSyncTest |
| Dual build | pom.xml + build.gradle | Yes | No |
| SCSS build | scss/ directory | No | No |

## Cross-References

- [Summary](summary.md)
- [Outdated Components](outdated-components.md)
- [Remediation Plan](remediation-plan.md)
- [Architecture: Patterns](../architecture/patterns.md)
