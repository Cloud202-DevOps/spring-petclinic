# Program Structure

## Directory Layout

```
spring-petclinic/
├── src/
│   ├── main/
│   │   ├── java/org/springframework/samples/petclinic/
│   │   │   ├── PetClinicApplication.java          # Entry point
│   │   │   ├── PetClinicRuntimeHints.java         # GraalVM hints
│   │   │   ├── model/                             # Base entities
│   │   │   │   ├── BaseEntity.java
│   │   │   │   ├── NamedEntity.java
│   │   │   │   └── Person.java
│   │   │   ├── owner/                             # Owner domain
│   │   │   │   ├── Owner.java
│   │   │   │   ├── OwnerController.java
│   │   │   │   ├── OwnerRepository.java
│   │   │   │   ├── Pet.java
│   │   │   │   ├── PetController.java
│   │   │   │   ├── PetType.java
│   │   │   │   ├── PetTypeFormatter.java
│   │   │   │   ├── PetTypeRepository.java
│   │   │   │   ├── PetValidator.java
│   │   │   │   ├── Visit.java
│   │   │   │   └── VisitController.java
│   │   │   ├── system/                            # Infrastructure
│   │   │   │   ├── CacheConfiguration.java
│   │   │   │   ├── CrashController.java
│   │   │   │   ├── WebConfiguration.java
│   │   │   │   └── WelcomeController.java
│   │   │   └── vet/                               # Vet domain
│   │   │       ├── Specialty.java
│   │   │       ├── Vet.java
│   │   │       ├── VetController.java
│   │   │       ├── VetRepository.java
│   │   │       └── Vets.java
│   │   ├── resources/
│   │   │   ├── application.properties
│   │   │   ├── application-mysql.properties
│   │   │   ├── application-postgres.properties
│   │   │   ├── banner.txt
│   │   │   ├── db/{h2,mysql,postgres}/            # SQL scripts
│   │   │   ├── messages/                          # i18n (9 locales)
│   │   │   ├── static/resources/                  # CSS, fonts, images
│   │   │   └── templates/                         # Thymeleaf HTML
│   │   └── scss/                                  # SCSS sources
│   ├── test/
│   │   ├── java/org/springframework/samples/petclinic/
│   │   │   ├── MySqlIntegrationTests.java
│   │   │   ├── MysqlTestApplication.java
│   │   │   ├── PetClinicIntegrationTests.java
│   │   │   ├── PostgresIntegrationTests.java
│   │   │   ├── model/ValidatorTests.java
│   │   │   ├── owner/                             # Controller tests
│   │   │   ├── service/                           # Service/repository tests
│   │   │   ├── system/                            # System tests
│   │   │   └── vet/                               # Vet tests
│   │   └── jmeter/petclinic_test_plan.jmx
│   └── checkstyle/                                # Checkstyle configs
├── k8s/                                           # Kubernetes manifests
├── pom.xml                                        # Maven build
├── build.gradle                                   # Gradle build
├── settings.gradle
├── docker-compose.yml                             # DB services
└── gradlew / mvnw                                 # Build wrappers
```

## Source File Count

| Category | Count |
|----------|-------|
| Main Java files | 23 (including package-info.java) |
| Test Java files | 14 |
| Thymeleaf templates | 10 |
| SQL scripts | 6 |
| Property/config files | 5 |
| SCSS files | 4 |
| **Total source lines** | ~15,200 |

## Class Hierarchy

```
Serializable
└── BaseEntity (@MappedSuperclass)
    ├── NamedEntity (@MappedSuperclass)
    │   ├── PetType (@Entity: types)
    │   ├── Pet (@Entity: pets)
    │   └── Specialty (@Entity: specialties)
    ├── Person (@MappedSuperclass)
    │   ├── Owner (@Entity: owners)
    │   └── Vet (@Entity: vets)
    └── Visit (@Entity: visits)
```

## Cross-References

- [Modules](modules.md)
- [Interfaces](interfaces.md)
- [Data Models](data-models.md)
- [Components](../architecture/components.md)
