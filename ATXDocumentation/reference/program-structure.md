# Program Structure

## Project Root

```
spring-petclinic/
├── pom.xml                          # Maven build configuration
├── build.gradle                     # Gradle build configuration
├── settings.gradle                  # Gradle settings
├── docker-compose.yml               # MySQL 9.7 + PostgreSQL 18.4
├── gradlew / gradlew.bat            # Gradle wrapper
├── mvnw / mvnw.cmd                  # Maven wrapper
├── .gitpod.yml                      # Gitpod IDE configuration
├── .editorconfig                    # Editor settings
├── k8s/                             # Kubernetes manifests
├── src/
│   ├── main/
│   │   ├── java/                    # Application source (24 files)
│   │   ├── resources/               # Config, templates, SQL, static assets
│   │   └── scss/                    # SASS source for CSS
│   ├── test/
│   │   ├── java/                    # Test source (18 files)
│   │   └── jmeter/                  # JMeter load test plan
│   └── checkstyle/                  # Checkstyle configuration
└── ATXDocumentation/                # This documentation
```

## Source Code Hierarchy

### Main Source (`src/main/java`)

```
org.springframework.samples.petclinic (root package)
│
├── PetClinicApplication.java         [30 lines] @SpringBootApplication
├── PetClinicRuntimeHints.java        [28 lines] RuntimeHintsRegistrar
├── package-info.java
│
├── model/                            [Base domain abstractions]
│   ├── BaseEntity.java              [41 lines] @MappedSuperclass, Serializable
│   ├── NamedEntity.java             [42 lines] @MappedSuperclass
│   ├── Person.java                  [46 lines] @MappedSuperclass
│   └── package-info.java
│
├── owner/                            [Owner/Pet/Visit domain]
│   ├── Owner.java                   [130 lines] @Entity
│   ├── OwnerController.java         [130 lines] @Controller
│   ├── OwnerRepository.java         [48 lines] JpaRepository interface
│   ├── Pet.java                     [68 lines] @Entity
│   ├── PetController.java          [140 lines] @Controller
│   ├── PetType.java                 [24 lines] @Entity
│   ├── PetTypeFormatter.java        [46 lines] @Component Formatter
│   ├── PetTypeRepository.java       [30 lines] JpaRepository interface
│   ├── PetValidator.java            [48 lines] Validator
│   ├── Visit.java                   [50 lines] @Entity
│   ├── VisitController.java         [80 lines] @Controller
│   └── package-info.java
│
├── system/                           [Infrastructure/Configuration]
│   ├── CacheConfiguration.java      [36 lines] @Configuration
│   ├── CrashController.java        [28 lines] @Controller
│   ├── WebConfiguration.java        [46 lines] @Configuration WebMvcConfigurer
│   ├── WelcomeController.java       [24 lines] @Controller
│   └── package-info.java
│
└── vet/                              [Veterinarian domain]
    ├── Specialty.java               [24 lines] @Entity
    ├── Vet.java                     [55 lines] @Entity
    ├── VetController.java           [60 lines] @Controller
    ├── VetRepository.java           [42 lines] Repository interface
    ├── Vets.java                    [30 lines] XML wrapper
    └── package-info.java
```

### Test Source (`src/test/java`)

```
org.springframework.samples.petclinic
├── MySqlIntegrationTests.java        # MySQL Testcontainers integration
├── MysqlTestApplication.java         # MySQL test application config
├── PetClinicIntegrationTests.java    # Full application integration tests
├── PostgresIntegrationTests.java     # PostgreSQL Testcontainers integration
├── model/
│   └── ValidatorTests.java           # Bean validation tests
├── owner/
│   ├── OwnerControllerTests.java     # Owner controller unit tests
│   ├── PetControllerTests.java       # Pet controller unit tests
│   ├── PetTypeFormatterTests.java    # Formatter unit tests
│   ├── PetValidatorTests.java        # Validator unit tests
│   └── VisitControllerTests.java     # Visit controller unit tests
├── service/
│   ├── ClinicServiceTests.java       # Service/repository integration tests
│   └── EntityUtils.java             # Test utility
├── system/
│   ├── CrashControllerIntegrationTests.java
│   ├── CrashControllerTests.java
│   ├── I18nPropertiesSyncTest.java   # i18n property sync validation
│   └── WelcomeControllerTests.java
└── vet/
    ├── VetControllerTests.java
    └── VetTests.java
```

## Resources Structure

```
src/main/resources/
├── application.properties            # Default (H2) configuration
├── application-mysql.properties      # MySQL profile
├── application-postgres.properties   # PostgreSQL profile
├── banner.txt                        # Custom startup banner
├── db/
│   ├── h2/
│   │   ├── schema.sql               # H2 DDL
│   │   └── data.sql                 # H2 seed data
│   ├── mysql/
│   │   ├── schema.sql               # MySQL DDL
│   │   ├── data.sql                 # MySQL seed data
│   │   ├── user.sql                 # MySQL user setup
│   │   └── petclinic_db_setup_mysql.txt
│   └── postgres/
│       ├── schema.sql               # PostgreSQL DDL
│       ├── data.sql                 # PostgreSQL seed data
│       └── petclinic_db_setup_postgres.txt
├── messages/
│   ├── messages.properties          # Default messages
│   ├── messages_de.properties       # German
│   ├── messages_en.properties       # English
│   ├── messages_es.properties       # Spanish
│   ├── messages_fa.properties       # Persian
│   ├── messages_ko.properties       # Korean
│   ├── messages_pt.properties       # Portuguese
│   ├── messages_ru.properties       # Russian
│   └── messages_tr.properties       # Turkish
├── static/resources/
│   ├── css/petclinic.css            # Compiled CSS
│   ├── fonts/                       # Web fonts
│   └── images/                      # Logos, icons
└── templates/
    ├── error.html                   # Error page
    ├── welcome.html                 # Home page
    ├── fragments/
    │   ├── layout.html              # Page layout fragment
    │   ├── inputField.html          # Form input fragment
    │   └── selectField.html         # Form select fragment
    ├── owners/
    │   ├── createOrUpdateOwnerForm.html
    │   ├── findOwners.html
    │   ├── ownerDetails.html
    │   └── ownersList.html
    ├── pets/
    │   ├── createOrUpdatePetForm.html
    │   └── createOrUpdateVisitForm.html
    └── vets/
        └── vetList.html
```

## Related Documents

- [Modules](modules.md)
- [Components](../architecture/components.md)
- [System Overview](../architecture/system-overview.md)
