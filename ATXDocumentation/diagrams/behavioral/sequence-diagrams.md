# Behavioral Diagrams

## Sequence Diagram: Owner Search Flow

```
User          Browser         OwnerController      OwnerRepository      Database
 │               │                  │                    │                  │
 │──search form──▶                  │                    │                  │
 │               │──GET /owners─────▶                    │                  │
 │               │  ?lastName=Smith  │                    │                  │
 │               │                  │──findByLastName────▶                  │
 │               │                  │   StartingWith     │──SELECT * FROM──▶│
 │               │                  │   ("Smith", page)  │  owners WHERE    │
 │               │                  │                    │  last_name LIKE  │
 │               │                  │                    │◀─── results ─────│
 │               │                  │◀── Page<Owner> ────│                  │
 │               │                  │                    │                  │
 │               │                  │── if 0 results ──▶ show error        │
 │               │                  │── if 1 result ───▶ redirect          │
 │               │                  │── if N results ──▶ paginated list    │
 │               │◀── HTML ─────────│                    │                  │
 │◀── render ────│                  │                    │                  │
```

## Sequence Diagram: Pet Creation Flow

```
User          Browser         PetController       OwnerRepository     PetTypeRepo
 │               │                  │                    │                │
 │──new pet──────▶                  │                    │                │
 │               │──GET /pets/new───▶                    │                │
 │               │                  │──findById(ownerId)─▶                │
 │               │                  │◀──── Owner ────────│                │
 │               │                  │──findPetTypes()────────────────────▶│
 │               │                  │◀──── List<PetType> ────────────────│
 │               │◀── form HTML ────│                    │                │
 │◀── render ────│                  │                    │                │
 │               │                  │                    │                │
 │──submit form──▶                  │                    │                │
 │               │──POST /pets/new──▶                    │                │
 │               │                  │── PetValidator.validate()           │
 │               │                  │── check duplicate name              │
 │               │                  │── check birthDate not future        │
 │               │                  │── if valid:                         │
 │               │                  │   owner.addPet(pet)                 │
 │               │                  │──save(owner)───────▶                │
 │               │                  │◀── saved ──────────│                │
 │               │◀── redirect ─────│                    │                │
 │◀── /owners/id─│                  │                    │                │
```

## Sequence Diagram: Visit Booking Flow

```
User          Browser        VisitController      OwnerRepository      Database
 │               │                  │                    │                  │
 │──book visit───▶                  │                    │                  │
 │               │──GET .../visits──▶                    │                  │
 │               │     /new         │──findById(ownerId)─▶──SELECT──────────▶│
 │               │                  │◀──── Owner ────────│◀─────────────────│
 │               │                  │── owner.getPet(petId)                 │
 │               │                  │── new Visit() [date=tomorrow]        │
 │               │                  │── pet.addVisit(visit)                 │
 │               │◀── form HTML ────│                    │                  │
 │◀── render ────│                  │                    │                  │
 │               │                  │                    │                  │
 │──submit───────▶                  │                    │                  │
 │               │──POST .../visits─▶                    │                  │
 │               │     /new         │── validate: date > today             │
 │               │                  │── validate: description not blank    │
 │               │                  │── if valid:                          │
 │               │                  │   owner.addVisit(petId, visit)       │
 │               │                  │──save(owner)───────▶──INSERT─────────▶│
 │               │                  │◀── saved ──────────│◀────────────────│
 │               │◀── redirect ─────│                    │                  │
 │◀── /owners/id─│                  │                    │                  │
```

## Activity Diagram: Owner CRUD Lifecycle

```
                    ┌───────────┐
                    │   Start   │
                    └─────┬─────┘
                          │
                          ▼
                ┌─────────────────────┐
                │ GET /owners/new     │
                │ Show empty form     │
                └─────────┬───────────┘
                          │
                          ▼
                ┌─────────────────────┐
                │ User fills form     │
                │ POST /owners/new    │
                └─────────┬───────────┘
                          │
                    ┌─────┴─────┐
                    │ Valid?    │
                    └──┬────┬──┘
                   No  │    │ Yes
                       ▼    ▼
              ┌────────┐  ┌──────────────┐
              │Re-show │  │ Save owner   │
              │form    │  │ Redirect to  │
              │w/errors│  │ /owners/{id} │
              └────────┘  └──────┬───────┘
                                 │
                                 ▼
                    ┌─────────────────────┐
                    │ Owner Detail View   │
                    │ Shows pets & visits  │
                    └─────────┬───────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
                    ▼                   ▼
          ┌─────────────┐    ┌──────────────┐
          │ Edit Owner  │    │ Add Pet      │
          │ GET ../edit │    │ GET ../new   │
          └─────────────┘    └──────────────┘
```

## State Diagram: Visit Entity Lifecycle

```
                    ┌──────────────┐
                    │  <<create>>  │
                    │ new Visit()  │
                    │ date=tomorrow│
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │   TRANSIENT  │
                    │ (in memory)  │
                    └──────┬───────┘
                           │ pet.addVisit(visit)
                           ▼
                    ┌──────────────┐
                    │   MANAGED    │
                    │ (in pet's    │
                    │  visit set)  │
                    └──────┬───────┘
                           │ owner.save() → CASCADE
                           ▼
                    ┌──────────────┐
                    │  PERSISTED   │
                    │ (in database)│
                    │ id assigned  │
                    └──────────────┘
```
