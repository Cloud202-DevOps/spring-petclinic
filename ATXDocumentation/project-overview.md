# Project Overview - Spring PetClinic

## Summary

Spring PetClinic is a sample Java web application built with **Spring Boot 4.1.0** on **Java 17**. It demonstrates a classic CRUD-based veterinary clinic management system using server-side rendering with Thymeleaf templates, JPA data access, and a layered MVC architecture.

## Key Facts

| Attribute | Value |
|-----------|-------|
| **Project Name** | spring-petclinic |
| **Group ID** | org.springframework.samples |
| **Version** | 4.0.0-SNAPSHOT |
| **Java Version** | 17 |
| **Spring Boot Version** | 4.1.0 |
| **Build Tools** | Maven (pom.xml) and Gradle (build.gradle) |
| **Template Engine** | Thymeleaf |
| **Database** | H2 (default), MySQL, PostgreSQL (via profiles) |
| **Caching** | JCache with Caffeine |
| **Lines of Code** | ~5,585 (source, templates, SQL, config) |

## Technology Stack

- **Runtime**: Java 17, Spring Boot 4.1.0
- **Web Layer**: Spring MVC with Thymeleaf server-side rendering
- **Data Layer**: Spring Data JPA with Hibernate
- **Database**: H2 (embedded, default), MySQL 9.7, PostgreSQL 18.4
- **Caching**: JCache API + Caffeine provider
- **Validation**: Jakarta Bean Validation + custom validators
- **Frontend**: Bootstrap 5.3.8, Font Awesome 4.7.0 (via WebJars)
- **Testing**: JUnit 5, Testcontainers, Spring Boot Test
- **Native**: GraalVM Native Image support
- **Deployment**: Docker Compose, Kubernetes (k8s manifests)

## Application Domain

The PetClinic manages:
- **Owners**: Pet owners with contact information
- **Pets**: Animals belonging to owners, categorized by type
- **Visits**: Veterinary appointments for pets
- **Veterinarians**: Clinic staff with specialties

## Source Structure

```
src/main/java/org/springframework/samples/petclinic/
├── PetClinicApplication.java       # Main entry point
├── PetClinicRuntimeHints.java      # GraalVM native hints
├── model/                          # Base entity hierarchy
├── owner/                          # Owner, Pet, Visit domain + controllers
├── system/                         # Cross-cutting (cache, i18n, error handling)
└── vet/                            # Veterinarian domain + controllers
```

## Related Documentation

- [Architecture Overview](architecture/system-overview.md)
- [Technical Debt Report](technical-debt-report.md)
- [Component Details](architecture/components.md)
- [Dependency Analysis](architecture/dependencies.md)
