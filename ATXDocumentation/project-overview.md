# Project Overview

## Spring PetClinic Sample Application

The Spring PetClinic is a sample application demonstrating the use of Spring Boot with a traditional server-side rendered web architecture. It implements a veterinary clinic management system for tracking pet owners, their pets, and veterinary visits.

## Key Facts

| Property | Value |
|----------|-------|
| Application | Spring PetClinic |
| Version | 4.0.0-SNAPSHOT |
| Framework | Spring Boot 4.1.0 |
| Language | Java 17 |
| Architecture | Layered MVC (Controller → Repository → Database) |
| UI | Server-side Thymeleaf templates |
| Database | H2 (default), MySQL, PostgreSQL |
| Build | Maven + Gradle (dual support) |
| License | Apache 2.0 |

## Business Domain

The application manages:
- **Owners**: Pet owners with contact information
- **Pets**: Animals belonging to owners, categorized by type
- **Visits**: Veterinary appointments for pets
- **Veterinarians**: Clinic staff with specialties

## Functional Capabilities

1. Owner registration and management (CRUD)
2. Owner search by last name with pagination
3. Pet registration and management per owner
4. Visit scheduling with future-date enforcement
5. Veterinarian listing (paginated HTML + REST API)
6. Multi-language support (9 locales)
7. Caching for veterinarian data
8. Health monitoring via Actuator

## Non-Functional Characteristics

- **Performance**: In-memory caching (Caffeine), batch fetch size 16
- **Scalability**: Stateless controllers, database-backed sessions possible
- **Observability**: Full Actuator endpoints, build info, git info, SBOM
- **Containerization**: OCI image build, Kubernetes deployment ready
- **Native Image**: GraalVM support with runtime hints

## Cross-References

- [Architecture Overview](architecture/system-overview.md)
- [Technical Debt Report](technical-debt-report.md)
- [API Reference](reference/api-reference.md)
- [Workflows](behavior/workflows.md)
