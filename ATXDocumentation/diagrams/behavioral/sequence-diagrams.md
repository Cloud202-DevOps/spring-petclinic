# Behavioral Diagrams

## Sequence Diagram: Owner Creation

```
Browser          OwnerController      OwnerRepository       Database
   │                   │                    │                   │
   │  GET /owners/new  │                    │                   │
   │──────────────────>│                    │                   │
   │  return form HTML │                    │                   │
   │<──────────────────│                    │                   │
   │                   │                    │                   │
   │ POST /owners/new  │                    │                   │
   │ (form data)       │                    │                   │
   │──────────────────>│                    │                   │
   │                   │ validate(@Valid)    │                   │
   │                   │─────┐              │                   │
   │                   │     │              │                   │
   │                   │<────┘              │                   │
   │                   │                    │                   │
   │                   │  save(owner)       │                   │
   │                   │───────────────────>│  INSERT INTO      │
   │                   │                    │──────────────────>│
   │                   │                    │  id               │
   │                   │                    │<──────────────────│
   │                   │  owner with id     │                   │
   │                   │<───────────────────│                   │
   │                   │                    │                   │
   │  302 redirect     │                    │                   │
   │  /owners/{id}     │                    │                   │
   │<──────────────────│                    │                   │
```

## Sequence Diagram: Visit Scheduling

```
Browser        VisitController      OwnerRepository       Database
   │                 │                    │                   │
   │ GET visits/new  │                    │                   │
   │────────────────>│                    │                   │
   │                 │  findById(ownerId) │                   │
   │                 │───────────────────>│  SELECT owner     │
   │                 │                    │──────────────────>│
   │                 │  Owner (+ pets)    │                   │
   │                 │<───────────────────│<──────────────────│
   │                 │                    │                   │
   │                 │  pet = owner.getPet(petId)             │
   │                 │  visit = new Visit()                   │
   │                 │  pet.addVisit(visit)                   │
   │                 │                    │                   │
   │  form HTML      │                    │                   │
   │<────────────────│                    │                   │
   │                 │                    │                   │
   │ POST visits/new │                    │                   │
   │ (date, desc)    │                    │                   │
   │────────────────>│                    │                   │
   │                 │ validate date>today │                   │
   │                 │ owner.addVisit()   │                   │
   │                 │                    │                   │
   │                 │  save(owner)       │  INSERT visit     │
   │                 │───────────────────>│──────────────────>│
   │                 │                    │                   │
   │  302 redirect   │                    │                   │
   │<────────────────│                    │                   │
```

## Activity Diagram: Owner Search

```
START
  │
  ▼
[User enters last name]
  │
  ▼
[Query: findByLastNameStartingWith(name, page)]
  │
  ├──── results.isEmpty() ────→ [Show "not found" error] → END
  │
  ├──── results.size() == 1 ──→ [Redirect to /owners/{id}] → END
  │
  └──── results.size() > 1 ──→ [Show paginated list]
                                      │
                                      ▼
                               [User selects owner]
                                      │
                                      ▼
                               [Show owner details] → END
```

## State Diagram: Pet Entity Lifecycle

```
                 ┌─────────┐
                 │  NEW    │ (isNew() = true, id = null)
                 └────┬────┘
                      │ owner.addPet(pet)
                      │ owners.save(owner) [cascade]
                      ▼
                 ┌─────────┐
                 │PERSISTED│ (isNew() = false, id assigned)
                 └────┬────┘
                      │ PetController.processUpdateForm()
                      │ updatePetDetails() → owners.save(owner)
                      ▼
                 ┌─────────┐
                 │ UPDATED │ (same id, modified fields)
                 └─────────┘
```

## Data Flow: Request Processing

```
HTTP Request
    │
    ▼
┌─────────────────┐
│ DispatcherServlet│
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│  @ModelAttribute │────>│ WebDataBinder    │
│  (load entities) │     │ (disallow "id") │
└────────┬────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐
│ @InitBinder      │
│ (set validator)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Handler Method   │
│ (@Valid + check) │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
[errors]   [success]
    │         │
    ▼         ▼
[form view] [save + redirect]
```
