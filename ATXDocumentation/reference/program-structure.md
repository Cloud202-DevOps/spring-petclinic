# Program Structure

## Project Layout

```
spring-petclinic/
├── pom.xml                          # Maven build configuration
├── build.gradle                     # Gradle build configuration
├── settings.gradle                  # Gradle project settings
├── docker-compose.yml               # MySQL + PostgreSQL containers
├── k8s/                             # Kubernetes manifests
│   ├── db.yml                       # PostgreSQL deployment + secret
│   └── petclinic.yml                # Application deployment + service
├── src/
│   ├── main/
│   │   ├── java/org/springframework/samples/petclinic/
│   │   │   ├── PetClinicApplication.java
│   │   │   ├── PetClinicRuntimeHints.java
│   │   │   ├── model/              # 3 base entity classes
│   │   │   ├── owner/              # 11 classes (entities, controllers, repos)
│   │   │   ├── system/             # 4 configuration/controller classes
│   │   │   └── vet/                # 5 classes (entities, controller, repo)
│   │   ├── resources/
│   │   │   ├── application.properties
│   │   │   ├── application-mysql.properties
│   │   │   ├── application-postgres.properties
│   │   │   ├── db/                  # SQL schemas per database
│   │   │   │   ├── h2/             # schema.sql, data.sql
│   │   │   │   ├── mysql/          # schema.sql, data.sql, user.sql
│   │   │   │   └── postgres/       # schema.sql, data.sql
│   │   │   ├── messages/           # 9 i18n property files
│   │   │   ├── static/resources/css/
│   │   │   └── templates/          # 11 Thymeleaf HTML templates
│   │   └── scss/                   # 4 SCSS source files
│   └── test/
│       └── java/org/springframework/samples/petclinic/
│           ├── PetClinicIntegrationTests.java
│           ├── MySqlIntegrationTests.java
│           ├── PostgresIntegrationTests.java
│           ├── MysqlTestApplication.java
│           ├── model/              # 1 test class
│           ├── owner/              # 5 test classes
│           ├── service/            # 2 test classes
│           ├── system/             # 4 test classes
│           └── vet/                # 2 test classes
└── .mvn/, gradle/                  # Build tool wrappers
```

## Class Hierarchy

```
java.io.Serializable
└── BaseEntity (@MappedSuperclass)
    ├── NamedEntity (@MappedSuperclass)
    │   ├── PetType (@Entity, table=types)
    │   ├── Specialty (@Entity, table=specialties)
    │   └── Pet (@Entity, table=pets)
    └── Person (@MappedSuperclass)
        ├── Owner (@Entity, table=owners)
        └── Vet (@Entity, table=vets)

Visit (@Entity, table=visits) extends BaseEntity
```

## File Statistics

| Category | Count |
|----------|-------|
| Main Java files | 30 |
| Test Java files | 18 |
| HTML templates | 11 |
| SQL files | 7 |
| Properties files | 12 |
| SCSS files | 4 |
| Kubernetes manifests | 2 |
| Total source LOC | ~15,282 |

## Cross-References

- [Components](../architecture/components.md)
- [Modules](modules.md)
- [Interfaces](interfaces.md)
