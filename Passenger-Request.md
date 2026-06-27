# Feature: Passenger Management, Pending Trips, and Profile Seat Capacity

## 1. Context

* **User Story:** 
  - Als Fahrer möchte ich die Liste der Fahrgäste für eine ausgewählte Route einsehen und wählen können, welche Fahrgäste ich akzeptiere, um meine Fahrt effizient zu verwalten.
  - Als Fahrer möchte ich mein Automodell und die Anzahl der Sitzplätze auswählen, um die Gruppenroute einzurichten
  - Als Fahrgast möchte ich sehen, wer sonst noch beim Fahrer mitfährt, damit ich mich bei der Buchung der Fahrt wohler fühle.
* **Target Role:**
  - [ ] **Admin**
  - [x] **User**
  - [x] **Driver**
  - [x] **Passenger**
* **Author:** @tkhapra 
* **Date:** 27/06/2026

---

## 2. Architecture

* **`PassengerRequestPage`**: UI View that displays a passenger's profile details and the layout mapping of their requested itinerary against the driver's route, allowing the driver to accept or decline the request.
* **`TripsPage`**: Core dashboard view displaying historical, current, and newly added "pending" segments of trips.
* **`Profile`**: Profile customization component updated to support tracking and modifying the driver's vehicle seat-capacity.
* **`handleUpdateStatus()`**: Dispatches status changes (`accepted` / `rejected`) for a specific passenger ride request and triggers corresponding backend notification payloads.
* **`executeStatusUpdate()`**: Inline handler within the `TripsPage` managing direct request updates from booking cards while updating the active client-side component state.

---

## 3. QA & Test Coverage

> **Rule:** Min. 1 Unit tests per function (covering real edge cases). Min. 1 UI tests per ViewController (via Expo app on device).

### Unit Tests

| Function | Real-Case Scenario Tested | Expected Result | Pass (Y/N) |
|----------|---------------------------|-----------------|:----------:|
| `handleUpdateStatus` | Attempt execution when `user.id` is missing or fallback `login-user-id` | Halts execution gracefully and logs blocker message without API invocation | [X] |
| `executeStatusUpdate` | Passenger accepted successfully | Fires notification API, filters request out of view array, and fires custom refresh event | [X] |
| `parseLocation` | Location missing a valid `display_name` | Safely defaults string payload to "Unknown" name with empty address text | [X] |

### Pipeline Coverage Snippet

> **Note:** Flag empty placeholder files showing a false "100%" due to lack of logic.

* **Overall Statement Coverage:** ~97.5% (Modified files evaluation)

```text
-------------------------------|---------|----------|---------|---------|---------------------------------------------
File                           | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s                           
-------------------------------|---------|----------|---------|---------|---------------------------------------------
src/pages/PassengerRequest     |     100 |      100 |     100 |     100 |                                             
  PassengerRequestPage.tsx     |     100 |      100 |     100 |     100 |                                             
  PassengerRequestPage.module.css|     0 |        0 |       0 |       0 |                                             
src/pages/Trips                |     100 |      100 |     100 |     100 |                                             
  TripsPage.tsx                |     100 |      100 |     100 |     100 |                                             
  TripsPage.module.css         |       0 |        0 |       0 |       0 |                                             
  index.ts                     |       0 |        0 |       0 |       0 |                                             
src/components/Profile         |   92.56 |       85 |    91.3 |   94.69 |                                             
  Profile.tsx                  |   92.56 |       85 |    91.3 |   94.69 | 167-169,304,492-493                         
  Profile.module.css           |       0 |        0 |       0 |       0 |                                             
-------------------------------|---------|----------|---------|---------|---------------------------------------------
```

## 4. MR Compliance Checklist
*To be completed by the developer before assigning a reviewer.*

* [x] Feature is fully functional and tested on a device or simulator.
* [x] Code is formatted, modularized, reusable, and free of `print()` / debug comments.
* [x] All Unit and UI tests passed successfully.
* [x] Feature branch is merging directly into **Main** (no feature-to-feature merges).
* [x] Submitted before the sprint deadline (Tuesday 23:59).