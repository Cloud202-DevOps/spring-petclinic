# Architecture - Patterns

## Design Patterns Identified

### 1. Repository Pattern
- **Implementation**: Spring Data JPA repositories (`OwnerRepository`, `VetRepository`, `PetTypeRepository`)
- **Benefit**: Abstracts data access, enables declarative queries via method naming

### 2. Template Method (Entity Hierarchy)
- **Implementation**: `BaseEntity` → `NamedEntity` / `Person` → concrete entities
- **Benefit**: Shared ID management, common fields propagated through hierarchy

### 3. MVC (Model-View-Controller)
- **Implementation**: `@Controller` classes + Thymeleaf templates + JPA entities
- **Benefit**: Separation of presentation, control flow, and data

### 4. Formatter/Converter Pattern
- **Implementation**: `PetTypeFormatter` implements `Formatter<PetType>`
- **Benefit**: Type-safe form field binding for complex types

### 5. Strategy Pattern (Validation)
- **Implementation**: `PetValidator` implements `Validator` (custom validation strategy)
- **Benefit**: Decouples validation logic from controller

### 6. Cache-Aside Pattern
- **Implementation**: `@Cacheable("vets")` on `VetRepository.findAll()`
- **Benefit**: Reduces database load for frequently-accessed, rarely-changed data

### 7. Profile-Based Configuration
- **Implementation**: `application-{mysql,postgres}.properties` profiles
- **Benefit**: Environment-specific configuration without code changes

### 8. Builder Pattern (String Representation)
- **Implementation**: `ToStringCreator` in `Owner.toString()`
- **Benefit**: Readable, structured toString output

## Architectural Patterns

### Layered Architecture
```
Presentation → Controller → Repository → Database
```
No explicit service layer — controllers interact directly with repositories.

### Convention Over Configuration
- Spring Boot auto-configuration handles most infrastructure
- JPA entity mapping via annotations (no XML)
- Repository queries derived from method names

### Embedded Server Deployment
- Self-contained JAR with embedded Tomcat
- No external application server required

## Anti-Patterns Identified

### 1. Entity as View Model
- **Where**: Entities used directly in Thymeleaf views
- **Risk**: Tight coupling between persistence and presentation
- **Impact**: Low (acceptable for simple CRUD applications)

### 2. Eager Fetch on Collections
- **Where**: `Owner.pets` (EAGER), `Pet.visits` (EAGER), `Vet.specialties` (EAGER)
- **Risk**: N+1 queries, unnecessary data loading
- **Impact**: Medium (acceptable at current data volumes)

### 3. No Security Layer
- **Where**: All endpoints publicly accessible
- **Risk**: No authentication or authorization
- **Impact**: High for production, acceptable for demo application

### 4. Actuator Fully Exposed
- **Where**: `management.endpoints.web.exposure.include=*`
- **Risk**: Sensitive operational data exposed without authentication
- **Impact**: High for production deployment

## Related Documentation

- [System Overview](system-overview.md)
- [Components](components.md)
- [Technical Debt Report](../technical-debt-report.md)
