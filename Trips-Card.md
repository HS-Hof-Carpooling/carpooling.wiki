# Feature: Feature Cards

## 1. Context

* **User Story:** Als Fahrgast/Fahrer möchte ich eine strukturierte Übersicht und Filterung meiner aktuellen, gebuchten und früheren Fahrten einsehen können.
* **Target Role:**
  - [ ] **Admin**
  - [ ] **User**
  - [x] **Driver**
  - [x] **Passenger**

* **Author:** @tkhapra
* **Date:** 19/06/2026

---

## 2. Architecture

* **`TripsPage`**: Main entry dashboard view coordinating asynchronous data fetching from Supabase for both offered and booked passenger rides, partitioning trips by date/status, and managing the active list layout visibility.
* **`FilterBar`**: Specialized navigation UI component managing the active category selection state (`all`, `current`, `booked`, `past`) via tab buttons.
* **`SectionHeader`**: Contextual header component that maps active section IDs to localized titles ("Aktuelle Trips", "Gebuchte Trips", "Frühere Trips") and pairs them with appropriate Material-UI iconography.
* **`TripCard`**: Unified presentation component displaying driver identity info, vehicle specifications, total co-passengers, and a structured timeline of the route along with contextual action/status banners.
* **`TripCardVariants`**: Structural abstraction layer exporting pre-configured component layouts (`CurrentTripCard`, `StatusTripCard`, `BookingRequestCard`) optimized around the underlying master card block.
* **`createRide()`**: Asynchronously inserts a new trip entry into the remote Supabase data tables initializing its baseline status string to `"open"`.
* **`getDriverRides()`**: Queries the database for all rides posted by the current user identifier while aggregating confirmed or accepted passenger row assignments.
* **`getPassengerBookedRides()`**: Fetches all active, non-cancelled trip entries for which the user is registered as a passenger, summing up additional passenger commitments.
* **`mapRideToTripDetails()`**: Sanitizes and flattens relational database model responses (`RideWithDetails`) into a strongly-typed format (`TripDetails`) tailored for localized time and typography display.
* **`formatCleanGermanAddress()`**: Parses complex, nested address JSON records to extract and compose a clean, comma-delimited string layout detailing road networks, municipal boundaries, and regional descriptors.

---

## 3. QA & Test Coverage

> **Rule:** Min. 1 Unit tests per function (covering real edge cases). Min. 1 UI tests per ViewController (via Expo app on device).

### Unit Tests

| Function | Real-Case Scenario Tested | Expected Result | Pass (Y/N) |
| --- | --- | --- | --- |
| `getDriverRides()` | Query execution mapping a driver who has linked passenger records that are currently in a `pending` state. | The resulting `passengerCount` field evaluates to `0`, ensuring only explicitly `confirmed` or `accepted` seats are aggregated. | [X] |
| `getPassengerBookedRides()` | Processing a reservation array containing a record where the underlying `ride` object was deleted or returned as null from the database. | Safely filters out null rows via `.filter(Boolean)`, preventing application crashes due to unexpected missing references. | [X] |
| `mapRideToTripDetails()` | Ingestion of raw location payloads completely missing an explicitly defined `display_name` property. | Falling back to standard localization defaults, safely substituting `"Unbekannter Ort"` instead of breaking. | [X] |
| `formatCleanGermanAddress()` | Structural address payloads missing core fragments (e.g., providing a city name but leaving out street details). | Empty array items are scrubbed via functional `.filter(Boolean)`, preventing the rendering of trailing or double commas. | [X] |

### Pipeline Coverage Snippet

> **Note:** Flag empty placeholder files showing a false "100%" due to lack of logic.

* **Overall Statement Coverage:** 94.1%
* *Component Modifications Summary:* All newly modified views in `src/components/trips` and the database service layer in `src/lib/rides.ts` reached an absolute **100%** code path coverage across all metric definitions (statements, branches, functions, lines).

```text
-------------------------------|---------|----------|---------|---------|---------------------------------------------
File                           | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s                           
-------------------------------|---------|----------|---------|---------|---------------------------------------------
All files                      |    94.1 |     95.6 |   97.26 |   93.98 |                                             
src/components/trips          |     100 |      100 |     100 |     100 |                                             
  FilterBar.tsx                |     100 |      100 |     100 |     100 |                                             
  SectionHeader.tsx            |     100 |      100 |     100 |     100 |                                             
  TripCard.tsx                 |     100 |      100 |     100 |     100 |                                             
  TripCardVariants.tsx         |     100 |      100 |     100 |     100 |                                              
src/lib                        |    97.9 |    97.08 |   95.83 |   98.52 |                                             
  rides.ts                     |     100 |      100 |     100 |     100 |                                             
src/pages/Trips               |     100 |      100 |     100 |     100 |                                             
  TripsPage.tsx                |     100 |      100 |     100 |     100 |                                             
-------------------------------|---------|----------|---------|---------|---------------------------------------------

```

---

## 4. MR Compliance Checklist

*To be completed by the developer before assigning a reviewer.*

* [x] Feature is fully functional and tested on a device or simulator.
* [x] Code is formatted, modularized, reusable, and free of `print()` / debug comments.
* [x] All Unit and UI tests passed successfully.
* [x] Feature branch is merging directly into **Main** (no feature-to-feature merges).
* [x] Submitted before the sprint deadline (Tuesday 23:59).