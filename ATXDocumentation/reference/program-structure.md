# Reference - Program Structure

## Package Hierarchy

```
org.springframework.samples.petclinic
├── PetClinicApplication.java          [Main entry point]
├── PetClinicRuntimeHints.java         [GraalVM AOT hints]
├── model/
│   ├── BaseEntity.java                [@MappedSuperclass - id field]
│   ├── NamedEntity.java               [@MappedSuperclass - name field]
│   ├── Person.java                    [@MappedSuperclass - firstName, lastName]
│   └── package-info.java
├── owner/
│   ├── Owner.java                     [@Entity - pet owner]
│   ├── OwnerController.java           [@Controller - owner CRUD]
│   ├── OwnerRepository.java           [JpaRepository interface]
│   ├── Pet.java                       [@Entity - pet]
│   ├── PetController.java             [@Controller - pet CRUD]
│   ├── PetType.java                   [@Entity - pet type lookup]
│   ├── PetTypeFormatter.java          [Spring Formatter]
│   ├── PetTypeRepository.java         [JpaRepository interface]
│   ├── PetValidator.java              [Spring Validator]
│   ├── Visit.java                     [@Entity - vet visit]
│   ├── VisitController.java           [@Controller - visit creation]
│   └── package-info.java
├── system/
│   ├── CacheConfiguration.java        [@Configuration - JCache setup]
│   ├── CrashController.java           [@Controller - error demo]
│   ├── WebConfiguration.java          [@Configuration - i18n]
│   ├── WelcomeController.java         [@Controller - home page]
│   └── package-info.java
├── vet/
│   ├── Specialty.java                 [@Entity - vet specialty]
│   ├── Vet.java                       [@Entity - veterinarian]
│   ├── VetController.java             [@Controller - vet listing]
│   ├── VetRepository.java             [Repository interface]
│   ├── Vets.java                      [XML wrapper for vet list]
│   └── package-info.java
└── package-info.java
```

## Source File Statistics

| Package | Files | Classes | Interfaces |
|---------|-------|---------|------------|
| root | 2 | 2 | 0 |
| model | 3 | 3 | 0 |
| owner | 10 | 10 | 2 (repositories) |
| system | 4 | 4 | 0 |
| vet | 5 | 5 | 1 (repository) |
| **Total** | **24** | **24** | **3** |

## Class Hierarchy

```
java.io.Serializable
└── BaseEntity (@MappedSuperclass)
    ├── NamedEntity (@MappedSuperclass)
    │   ├── PetType (@Entity)
    │   ├── Specialty (@Entity)
    │   └── Pet (@Entity)
    └── Person (@MappedSuperclass)
        ├── Owner (@Entity)
        └── Vet (@Entity)

BaseEntity (standalone)
└── Visit (@Entity)
```

## Related Documentation

- [Interfaces](interfaces.md)
- [Data Models](data-models.md)
- [Modules](modules.md)
