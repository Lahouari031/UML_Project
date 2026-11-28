# Coach & Track : UML Project

Gym coaching and booking app: coaches build training programs, members book group classes with a weekly quota included in their subscription, log their workouts, and the app adjusts their weights automatically.

## Team

- GUETARNI Lahouari
- NANOUX Augustin
- DELPORTE Roman
- DEVAUX-RIEVERE Aurélien

## Project status

| Deliverable                              | Status         | File                                                                 |
| ---------------------------------------- | -------------- | -------------------------------------------------------------------- |
| Use case diagram                         | Done (revised) | [`diagrams/use-cases/`](diagrams/use-cases)                          |
| Sequence diagram: Book a group class     | Done           | [`diagrams/sequences/`](diagrams/sequences)                          |
| Sequence diagram: Cancel a booking       | Done           | [`diagrams/sequences/`](diagrams/sequences)                          |
| Sequence diagram: Subscribe to a plan    | To do          |                                                                      |
| Class diagram (4 pages)                  | Done           | [`diagrams/classes/`](diagrams/classes)                              |
| Optional: design patterns, other diagrams | Strategy pattern (payment methods) shown in the class diagram | [`diagrams/classes/`](diagrams/classes) |

## Contents

| Path                                                                | What it is                                                                |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [`docs/Coach_and_Track_UML_Project.md`](docs/Coach_and_Track_UML_Project.md) | Project brainstorm: actors, use cases, classes, states, sequences, drafts |
| [`docs/DOCUMENTATION.md`](docs/DOCUMENTATION.md)                    | Final documentation: modelling choices, consistency tables, oral notes    |
| [`diagrams/use-cases/coach-and-track-use-cases.drawio`](diagrams/use-cases/coach-and-track-use-cases.drawio) | Use case diagram (editable source) |
| [`diagrams/sequences/book-a-group-class.drawio`](diagrams/sequences/book-a-group-class.drawio) | Sequence diagram for *Book a group class* (editable source) |
| [`diagrams/sequences/cancel-a-booking.drawio`](diagrams/sequences/cancel-a-booking.drawio) | Sequence diagram for *Cancel a booking* (editable source) |
| [`diagrams/classes/coach-and-track-class-diagram.drawio`](diagrams/classes/coach-and-track-class-diagram.drawio) | Class diagram, 4 pages (editable source) |

To edit a `.drawio` file, open it on [app.diagrams.net](https://app.diagrams.net) (*File > Open from > Device*).

## Diagrams

### Use case diagram

![Use case diagram](diagrams/use-cases/coach-and-track-use-cases.drawio.png)

Actors: Member, Coach, Manager (all inherit from the abstract *Authenticated user*), plus the external actors Payment Gateway, Scheduler and Notification service.

### Sequence diagram: Book a group class

![Sequence diagram: Book a group class](diagrams/sequences/book-a-group-class.drawio.png)

The main flow checks, in this order, the active subscription, the weekly quota and the free spots, then creates the booking and confirms to the member. Three nested `alt` fragments cover the alternative flows: no active subscription, quota reached (the member can then use *Buy an extra class*) and class full (waiting list).

### Sequence diagram: Cancel a booking

![Sequence diagram: Cancel a booking](diagrams/sequences/cancel-a-booking.drawio.png)

The booking is cancelled, then an `alt` fragment separates a late cancellation (less than 2 hours before the class: the member is notified of the penalty) from an on-time cancellation (the weekly quota credit is restored). An `opt` fragment promotes the first member of the waiting list, creates their booking and notifies them.

### Class diagram

Page 1: users and subscriptions

![Class diagram, page 1](diagrams/classes/coach-and-track-class-diagram-1%20-%20Users%20and%20subscriptions.drawio.png)

Page 2: group classes and booking

![Class diagram, page 2](diagrams/classes/coach-and-track-class-diagram-2%20-%20Group%20classes%20and%20booking.drawio.png)

Page 3: payment (Strategy pattern on `PaymentMethod`)

![Class diagram, page 3](diagrams/classes/coach-and-track-class-diagram-3%20-%20Payment.drawio.png)

Page 4: training and progression

![Class diagram, page 4](diagrams/classes/coach-and-track-class-diagram-4%20-%20Training%20and%20progression.drawio.png)

## Glossary

| Term         | Meaning                                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------- |
| Weekly quota | Number of group classes a member can book per week, defined by their plan. Reset every week by the Scheduler. |
| Capacity     | Number of places of a group class. Not the same thing as the quota.                                           |
| Waiting list | Members waiting for a place in a full class. The first one is promoted when a booking is cancelled.           |

## Consistency between diagrams

Every message received by an object in a sequence diagram must be a method of its class. Methods required so far by the two sequence diagrams:

| Class                 | Methods                                                                                                          |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `Subscription`        | `+ isActive() : boolean`, `+ getCurrentQuota() : WeeklyQuota`                                                    |
| `WeeklyQuota`         | `+ canBook() : boolean`, `+ consume() : void`, `+ restore() : void`                                              |
| `GroupClass`          | `+ hasSpot() : boolean`, `+ addToWaitingList(member) : int`, `+ hasWaitingList() : boolean`, `+ promoteNext() : Booking` |
| `Booking`             | `+ Booking(member, groupClass)` (constructor), `+ isLateCancellation() : boolean`, `+ cancel() : void`           |
| `WaitingList`         | `+ pollNext() : Member`                                                                                          |
| `NotificationService` | `+ send(recipient, message) : void`                                                                              |
| `BookingController`   | `+ bookClass(classId)`, `+ cancelBooking(bookingId)`                                                             |

## Team conventions

- **Language:** diagrams and names are written in English (class, method and use case names).
- **Same name everywhere:** a name used in a diagram (e.g. `Subscription`, `hasSpot()`) must be identical in all the others.
- **One editor per diagram:** `.drawio` files are hard to merge. Tell the group before modifying a diagram, and pull before you push.
- **Exports:** after each change, re-export the PNG (*File > Export as > PNG*) next to the `.drawio` so the README preview stays up to date.
