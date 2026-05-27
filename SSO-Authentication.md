# Feature: \[Authentication\]

## 1. Context

* **User Story:** \[user Story Title\]
* **Target Role:**
  - [x] **Admin**
  - [x] **User**
  - [x] **Driver**
  - [x] **Passenger**
* **Author:** @rathin
* **Date:** 27/05/2026

---

## 2. Architecture

_VPN required_

* **`ProtectedRoute.tsx`**: \[Auto redirects user based on their authentication status and roles\]
* **`Login.tsx`**: \[Redirects users to Keycloak for SSO authentication\]
* **`Recommended Port settings`**:

  We have access to limited configured ports which are set as allowed origins for Keycloak. Other ports might not be able to send auth requests to Keycloak.
  * 3000 -\> Backend Development server
  * 3030 -\> Backend Deployment server
  * 3001 -\> Frontend Development server
  * 5173 -\> Frontend Deployment server

  **Note**: These setting can be saved in .env files

---

## 3. QA & Test Coverage

> **Rule:** Min. 3 Unit tests per function (covering real edge cases). Min. 3 UI tests per ViewController (via Expo app on device).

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

- [x] Feature is fully functional and tested on a device or simulator.
- [x] Code is formatted, modularized, reusable, and free of `print()` / debug comments.
- [x] All Unit and UI tests passed successfully.
- [x] Feature branch is merging directly into **Main** (no feature-to-feature merges).
- [x] Submitted before the sprint deadline (Tuesday 23:59).