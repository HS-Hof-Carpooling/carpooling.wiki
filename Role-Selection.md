# Feature: Role Selection

## 1. Context

* **User Story:** As a user, I want to be able to choose between being a driver or a passenger so that I have flexibility.
* **Target Role:**
  - [ ] **Admin**
  - [x] **User**
  - [ ] **Driver**
  - [ ] **Passenger**
* **Author:** @antoniomelero 
* **Date:** 04/06/2026

---

## 2. Architecture

* **`RoleSelection`: This component handles the primary role-switching UI (Passenger vs. Driver) for the carpooling search. It manages shared state for route information (from, to) and role-specific state for passenger/seat counts.** 
* **`getInitialDate()`: A utility function that generates the current system date in YYYY-MM-DD format to provide a default value for the date picker.** 
* **`getInitialTime()`: A utility function that generates the current system time in HH:mm format to provide a default value for the time picker.** 
* **`handleSwap()`: Logic function that swaps the strings stored in the from and to state variables, allowing users to reverse their trip direction with one click.** 
* **`handleSubmit()`: Handles form submission by preventing default browser behavior and capturing the current UI state into a JSON payload for the backend API.**

---

## 3. QA & Test Coverage

> **Rule:** Min. 3 Unit tests per function (covering real edge cases). Min. 3 UI tests per ViewController (via Expo app on device).

### Unit Tests

| Function | Real-Case Scenario Tested | Expected Result | Pass (Y/N) |
|----------|---------------------------|-----------------|:----------:|
| `HandleSwap()` | User swaps with only "Paris" in from | from becomes "", to becomes "Paris" | [x] |
| `HandleSubmit()`  | Submitting in **Driver** mode. | Payload correctly captures active: "driver" and seat counts | [x] |
| `Counter logic` | Clicking increment until 10 or decrement until 1. | Input stops at limits, and the respective button becomes disabled. | [x] |
| `getInitialTime()`  | Function runs at 9:05 AM | Returns "09:05" (padded zeros) | [x] |

### Pipeline Coverage Snippet

> **Note:** Flag empty placeholder files showing a false "100%" due to lack of logic.

* **Overall Statement Coverage:** 100% 

```text
File               | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s 
-------------------|---------|----------|---------|---------|-------------------
RoleSelection.tsx  |     100 |      100 |     100 |     100 |                   
```

---

## 4. MR Compliance Checklist

_To be completed by the developer before assigning a reviewer._

- [x] Feature is fully functional and tested on a device or simulator.
- [x] Code is formatted, modularized, reusable, and free of `print()` / debug comments.
- [x] All Unit and UI tests passed successfully.
- [x] Feature branch is merging directly into **Main** (no feature-to-feature merges).
- [x] Submitted before the sprint deadline (Tuesday 23:59).