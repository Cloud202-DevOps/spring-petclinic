> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Error Handling

## Exception Strategy

The application uses a combination of:
1. **Bean Validation** (`@Valid` + `BindingResult`) for form input validation
2. **IllegalArgumentException** for entity-not-found scenarios
3. **Spring Boot default error handling** via `/error` template
4. **CrashController** for demonstrating unhandled exception behavior

## Validation Error Handling

### Form Validation Pattern
All controllers follow the same pattern:
```java
public String processForm(@Valid Entity entity, BindingResult result, ...) {
    if (result.hasErrors()) {
        return "formViewName";  // Redisplay form with error messages
    }
    // Process valid input
}
```

### Flash Attributes for User Feedback
- Success: `redirectAttributes.addFlashAttribute("message", "Success text")`
- Error: `redirectAttributes.addFlashAttribute("error", "Error text")`

## Entity Not Found Handling

### Pattern Used
```java
Owner owner = this.owners.findById(ownerId)
    .orElseThrow(() -> new IllegalArgumentException(
        "Owner not found with id: " + ownerId + ". Please ensure the ID is correct"));
```

**Locations**:
- `OwnerController.findOwner()` (line 60)
- `OwnerController.showOwner()` (line 130)
- `PetController.findOwner()` (line 66)
- `PetController.findPet()` (line 76)
- `VisitController.loadPetWithVisit()` (line 57)

### Pet Not Found in VisitController
```java
Pet pet = owner.getPet(petId);
if (pet == null) {
    throw new IllegalArgumentException(
        "Pet with id " + petId + " not found for owner with id " + ownerId + ".");
}
```

## Assert-Based Validation (Internal)

Used for programming errors / invariant violations:
- `Owner.addVisit()`: `Assert.notNull(petId, "Pet identifier must not be null!")`
- `Owner.addVisit()`: `Assert.notNull(visit, "Visit must not be null!")`
- `Owner.addVisit()`: `Assert.notNull(pet, "Invalid Pet identifier!")`
- `PetController.updatePetDetails()`: `Assert.state(id != null, "'pet.getId()' must not be null")`

## Data Binding Security

All controllers use `@InitBinder` to prevent ID field manipulation:
```java
@InitBinder
public void setAllowedFields(WebDataBinder dataBinder) {
    dataBinder.setDisallowedFields("id", "*.id");
}
```

## CrashController (Demonstration)

**Location**: `system/CrashController.java`  
**URL**: `/oups`  
**Behavior**: Deliberately throws `RuntimeException("Expected: controller used to showcase what happens when an exception is thrown")`  
**Purpose**: Demonstrates Spring Boot's default error page handling

## Default Error Page

**Location**: `templates/error.html`  
**Behavior**: Spring Boot's default error handling renders this template for any unhandled exceptions, displaying a user-friendly error page.

## Cross-References

- [Decision Logic](decision-logic.md)
- [Security Patterns](../analysis/security-patterns.md)
- [Workflows](workflows.md)
