# Coach & Track : UML Project

Gym coaching and booking app: coaches build training programs, members book group classes with a weekly quota included in their subscription, log their workouts, and the app adjusts their weights automatically.

## Team

- GUETARNI Lahouari
- NANOUX Augustin
- DELPORTE Roman
- DEVAUX-RIEVERE Aurélien

## Project status

| Deliverable | Status | File |
| --- | --- | --- |
| Use case diagram | Done (revised) | [`diagrams/use-cases/`](diagrams/use-cases/) |
| Sequence diagram: Book a group class | Done | [`diagrams/sequences/`](diagrams/sequences/) |
| Sequence diagrams: Cancel a booking, Subscribe to a plan | To do | |
| Class diagram | To do | |
| Optional: design patterns, other diagrams | To do | |

## Contents

| Path | What it is |
| --- | --- |
| [`docs/Coach_and_Track_UML_Project.md`](docs/Coach_and_Track_UML_Project.md) | Project brainstorm: actors, use cases, classes, states, sequences, drafts |
| [`diagrams/use-cases/coach-and-track-use-cases.drawio`](diagrams/use-cases/coach-and-track-use-cases.drawio) | Use case diagram (editable source) |
| [`diagrams/sequences/book-a-group-class.drawio`](diagrams/sequences/book-a-group-class.drawio) | Sequence diagram for *Book a group class* (editable source) |

To edit a `.drawio` file, open it on [app.diagrams.net](https://app.diagrams.net) (*File > Open from > Device*).

## Diagrams

### Use case diagram

![Use case diagram](diagrams/use-cases/coach-and-track-use-cases.png)

Actors: Member, Coach, Manager (all inherit from the abstract *Authenticated user*), plus the external actors Payment Gateway, Scheduler and Notification service.

### Sequence diagram: Book a group class

![Sequence diagram: Book a group class](diagrams/sequences/book-a-group-class.png)

The main flow checks, in this order, the active subscription, the weekly quota and the free spots, then creates the booking and confirms to the member. Three nested `alt` fragments cover the alternative flows: no active subscription, quota reached (the member can then use *Buy an extra class*) and class full (waiting list).

## Glossary

| Term | Meaning |
| --- | --- |
| Weekly quota | Number of group classes a member can book per week, defined by their plan. Reset every week by the Scheduler. |
| Capacity | Number of places of a group class. Not the same thing as the quota. |
| Waiting list | Members waiting for a place in a full class. The first one is promoted when a booking is cancelled. |

## Consistency between diagrams

Every message received by an object in a sequence diagram must be a method of its class. Methods required so far by *Book a group class*:

| Class | Methods |
| --- | --- |
| `Subscription` | `+ isActive() : boolean`, `+ hasQuotaLeft() : boolean`, `+ consumeQuota() : void` |
| `GroupClass` | `+ hasFreeSpot() : boolean`, `+ addToWaitingList(member : Member) : int` |
| `Booking` | `+ Booking(member : Member, class : GroupClass)` (constructor) |
| `BookingController` | `+ bookClass(classId : int) : String` |

## Team conventions

- **Language:** diagrams and names are written in English (class, method and use case names).
- **Same name everywhere:** a name used in a diagram (e.g. `Subscription`, `hasFreeSpot()`) must be identical in all the others.
- **One editor per diagram:** `.drawio` files are hard to merge. Tell the group before modifying a diagram, and pull before you push.
- **Exports:** after each change, re-export the PNG (*File > Export as > PNG*) next to the `.drawio` so the README preview stays up to date.
