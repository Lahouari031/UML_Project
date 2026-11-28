# Coach & Track — Documentation UML

Projet UML (EFREI) : modélisation du fonctionnement d'une salle de sport.

## 1. Contenu du dépôt

| Fichier | Contenu |
|---|---|
| `coach-and-track-use-cases.drawio` | Diagramme de cas d'utilisation (version améliorée) |
| `coach-and-track-class-diagram.drawio` | Diagramme de classes, 4 pages (voir §3) |
| `book-a-group-class.drawio` | Séquence « Book a group class » |
| `cancel-a-booking.drawio` | Séquence « Cancel a booking » (annulation tardive + liste d'attente) |

Pour chaque `.drawio`, exporte aussi un PNG (File > Export as > PNG) et mets-le dans le README du dépôt.

## 2. Ce que demande le sujet (Project_Specification.pdf)

Partie obligatoire : suivi du projet, **use case**, **class diagram**, **sequence diagram**, présentation orale. Partie optionnelle (3 points maximum) : design patterns, implémentation, autres diagrammes. Le code est facultatif : l'objectif est la conception.

## 3. Diagramme de classes

| Page | Classes principales |
|---|---|
| 1 – Users and subscriptions | `AuthenticatedUser` (abstraite) ← `Member`, `Coach`, `Manager` ; `Subscription`, `Plan`, `WeeklyQuota`, `SubscriptionState`, `CheckIn`, `CheckInMethod` |
| 2 – Group classes and booking | `BookingController`, `GroupClass`, `Booking`, `BookingStatus`, `WaitingList`, `NotificationService` (externe) |
| 3 – Payment | `Payment`, `PaymentMethod` (abstraite) ← `CardPayment`, `DirectDebit` ; `PaymentGateway` (externe), `PromoCode`, `SubscriptionController` |
| 4 – Training and progression | `TrainingProgram`, `ProgramExercise`, `Exercise`, `ProgramAssignment`, `WorkoutLog`, `LoggedSet`, `Progression` |

Les boîtes grises en pointillés sont des copies raccourcies d'une classe définie sur une autre page : seules les méthodes utilisées y figurent.

Choix de modélisation :

- Un membre a un **historique** d'abonnements, dont un seul est `ACTIVE`.
- Un abonnement possède un `WeeklyQuota` par semaine (composition). `/remaining` est un attribut **dérivé** : `allowed − used`.
- `PaymentMethod` est une classe abstraite : c'est le pattern **Strategy** (bonus).
- `WaitingList` est une file rattachée à `GroupClass` (composition).

## 4. Cohérence use case ↔ séquences ↔ classes

Chaque message reçu dans une séquence est une méthode de la classe cible (vérifié par script).

| Message | Classe cible | Séquence |
|---|---|---|
| `bookClass(classId)` | `BookingController` | Book a group class |
| `isActive()` | `Subscription` | Book a group class |
| `canBook()` / `consume()` | `WeeklyQuota` | Book a group class |
| `hasSpot()` / `addToWaitingList(member)` | `GroupClass` | Book a group class |
| `Create(member, class)` | constructeur de `Booking` | Book a group class |
| `cancelBooking(bookingId)` | `BookingController` | Cancel a booking |
| `isLateCancellation()` / `cancel()` | `Booking` | Cancel a booking |
| `restore()` | `WeeklyQuota` | Cancel a booking |
| `hasWaitingList()` / `promoteNext()` | `GroupClass` | Cancel a booking |
| `pollNext()` | `WaitingList` | Cancel a booking |
| `send(recipient, message)` | `NotificationService` | Cancel a booking |

Lien avec les `<<extend>>` du use case :

| Extension (use case) | Fragment (séquence) |
|---|---|
| Join waiting list `[class full]` | `alt` [else: class full] dans Book a group class |
| Buy an extra class `[quota reached]` | `alt` [else: quota reached] dans Book a group class |
| Apply late-cancellation penalty `[less than 2 h before]` | `alt` [late cancellation] dans Cancel a booking |
| Promote waiting list `[waiting list not empty]` | `opt` dans Cancel a booking |

## 5. Points à relire à la main avant de rendre

- Ouvre chaque `.drawio` dans app.diagrams.net : les positions ont été vérifiées par script (aucune relation ne traverse une autre classe), mais je n'ai pas pu les afficher dans draw.io. Les petits libellés (multiplicités, rôles) peuvent demander un léger décalage.
- Les statistiques (`Statistics`) citées dans `Manager.getStatistics()` ne sont pas détaillées : ajoute une classe si le prof le demande.
- Le use case ne montre pas les multiplicités des acteurs : à ajouter si le prof les attend.

## 6. Notes pour l'oral (≈ 5 min)

1. **Sujet** : une salle de sport avec cours collectifs à quota hebdomadaire, paiement et suivi d'entraînement.
2. **Use case** : 4 zones métier (Training, Group classes, Subscription & payment, Administration), acteur abstrait `Authenticated user`, acteurs externes (Payment Gateway, Notification service, Scheduler), `include` factorisés (Check active subscription), `extend` avec points d'extension et conditions.
3. **Séquence** : deux scénarios riches : réservation (3 `alt` imbriqués) et annulation (`alt` pénalité + `opt` liste d'attente avec création d'une nouvelle réservation).
4. **Classes** : on part des méthodes des séquences, puis on trouve les attributs. Montrer l'héritage (`AuthenticatedUser`, `PaymentMethod`), les compositions (`Subscription`→`WeeklyQuota`) et l'attribut dérivé `/remaining`.
5. **Bonus** : Strategy (moyens de paiement) ; Observer envisageable pour la liste d'attente (notification des membres).

Questions probables du prof : pourquoi `PaymentMethod` est abstraite ? Pourquoi une composition entre `Subscription` et `WeeklyQuota` ? Où est la règle « un seul abonnement actif » ?
