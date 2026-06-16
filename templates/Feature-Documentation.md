# Feature: \[Feature Name\]

## 1. Context

* **User Story:** \[user Story Title\]
* **Target Role:**
  - [ ] **Admin**
  - [ ] **User**
  - [ ] **Driver**
  - [ ] **Passenger**
* **Author:** @username
* **Date:** dd/mm/yyyy

---

## 2. Architecture

* **`componentOrViewName`**: \[Brief description of UI scope\]
* **`functionName()`**: \[Description of its single specific task\]

---

## 3. QA & Test Coverage

> **Rule:** Min. 1 Unit tests per function (covering real edge cases). Min. 1 UI tests per ViewController (via Expo app on device).

### Unit Tests

| Function | Real-Case Scenario Tested | Expected Result | Pass (Y/N) |
|----------|---------------------------|-----------------|:----------:|
| `func()` | \[Describe edge case, not ideal case\] | \[Expected output\] | [ ] |

### Pipeline Coverage Snippet

> **Note:** Flag empty placeholder files showing a false "100%" due to lack of logic.

* **Overall Statement Coverage:** \[X%\]

```text
[Paste your pipeline text snippet for the modified files here]
```

---

## 4. MR Compliance Checklist

_To be completed by the developer before assigning a reviewer._

- [ ] Feature is fully functional and tested on a device or simulator.
- [ ] Code is formatted, modularized, reusable, and free of `print()` / debug comments.
- [ ] All Unit and UI tests passed successfully.
- [ ] Feature branch is merging directly into **Main** (no feature-to-feature merges).
- [ ] Submitted before the sprint deadline (Tuesday 23:59).