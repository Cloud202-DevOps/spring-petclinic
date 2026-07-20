# Project Overview

## Application Description

Spring PetClinic is a sample application demonstrating the use of Spring Boot with various Spring technologies. It implements a veterinary clinic management system where users can manage pet owners, their pets, and schedule veterinary visits.

## Purpose

This is a reference implementation and community sample maintained by the Spring team, demonstrating:
- Spring Boot auto-configuration
- Spring MVC web application development
- Spring Data JPA for data access
- Thymeleaf server-side templating
- Bean Validation
- JCache caching
- GraalVM native image compilation
- Testcontainers for integration testing
- Multi-database support via Spring profiles

## Key Features

1. **Owner Management**: CRUD operations with paginated search
2. **Pet Management**: Register pets under owners with type classification
3. **Visit Booking**: Schedule veterinary visits for pets
4. **Vet Directory**: View veterinarians and their specialties (HTML + JSON)
5. **Internationalization**: 9 language translations
6. **Caching**: Vet data cached for performance
7. **Multi-Database**: H2, MySQL, PostgreSQL support

## Technology Stack Summary

- **Runtime**: Java 17, Spring Boot 4.1.0
- **Web**: Spring MVC + Thymeleaf + Bootstrap 5.3.8
- **Data**: Spring Data JPA + Hibernate + H2/MySQL/PostgreSQL
- **Caching**: JCache API + Caffeine
- **Build**: Maven and Gradle (both supported)
- **Testing**: JUnit 5 + Testcontainers + Spring Test
- **Deployment**: JAR, Docker, Kubernetes, GraalVM Native

## Architecture Overview

The application follows a layered MVC architecture without an explicit service layer:

```
[Browser] → [Controller] → [Repository] → [Database]
                ↕                 ↕
           [Thymeleaf]      [JPA/Hibernate]
```

Four domain packages organize the code:
- `model` — Base entity abstractions
- `owner` — Owner, Pet, Visit domain + controllers + repositories
- `vet` — Vet, Specialty domain + controller + repository
- `system` — Infrastructure (cache, i18n, error demo)

## Related Documents

- [README / Navigation](README.md)
- [System Overview](architecture/system-overview.md)
- [Technical Debt Report](technical-debt-report.md)
