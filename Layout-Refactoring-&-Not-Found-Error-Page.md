---
title: Layout Refactoring & Not Found Error Page
---
# Feature: Layout Refactoring & Not Found Error Page

## 1. Context

* **User Story:** Als Nutzer der Zufahrzentrale-Plattform wünsche ich mir eine konsistente Kopfzeilennavigation in allen Ansichten sowie einen sofortigen visuellen Überblick über meine aktuelle Fahrt auf der Startseite.
* **Target Role:**
  - [ ] **Admin**
  - [x] **User**
  - [x] **Driver**
  - [x] **Passenger**


* **Author:** @tkhapra 
* **Date:** 10/07/2026

---

## 2. Architecture

* **`AppContent`**: Restructured to wrap the application layout globally. Moved `<Navbar/>` to this top-level module to ensure a consistent, global navigation container across all sub-routes instead of manually placing it in separate views. Implemented an automatic scroll-to-top handler on route variations.
* **`HomePage`**: Refactored the dashboard area to parse, inject, and display a localized "Current Trip" card utility directly on the primary landing viewport.
* **`NotFoundPage`**: Refactored into a fully accessible error viewport meeting EN 301 549 guidelines. Leverages a keyboard focus-trap shift targeting the primary `<h1>` via an isolated React hook boundary to announce state changes safely to screen readers.
* **`NotificationsPage`**: Embedded a localized asynchronous layout loading screen template to manage pending visual states cleanly while background queries resolve.

---

## 3. QA & Test Coverage

### Unit Tests

| Function / Component | Real-Case Scenario Tested | Expected Result | Pass (Y/N) |
| --- | --- | --- | --- |
| `NotFoundPage (ref block)` | Component mounts but heading element resolving to `.current` is missing/null | Line 12 condition safely evaluates to `false` and bypasses `.focus()` call without throwing a runtime error | [x] |
| `AppContent (scroll reset)` | User changes their current active layout path | System captures the route mutation and triggers a window coordinate window reset back to $(0, 0)$ | [x] |
| `NotificationsPage` | Server query is unresolved or data fetching is actively pending | Renders the structural layout loading screen skeleton element instead of crashing or showing blank entries | [x] |

### Pipeline Coverage Snippet

* **Overall Statement Coverage:** 91.02%

```text
-------------------------------------|---------|----------|---------|---------|-----------------------------------------------------------------------------------------
File                                 | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s                                                                       
-------------------------------------|---------|----------|---------|---------|-----------------------------------------------------------------------------------------
All files                            |   91.02 |    88.41 |   93.27 |   92.01 |                                                                                          
  src                                |     100 |      100 |     100 |     100 |                                                                                         
  AppContent.tsx                     |     100 |      100 |     100 |     100 |                                                                                         
src/components/Navbar                |     100 |      100 |     100 |     100 |                                                                                         
  Navbar.tsx                         |     100 |      100 |     100 |     100 |                                                                                         
src/pages/Home                       |     100 |      100 |     100 |     100 |                                                                                         
  HomePage.tsx                       |     100 |      100 |     100 |     100 |                                                                                         
src/pages/NotFound                   |     100 |      100 |     100 |     100 |                                                                                         
  NotFoundPage.tsx                   |     100 |      100 |     100 |     100 |                                                                                          
src/pages/Notifications              |   99.16 |    96.81 |     100 |     100 |                                                                                         
  NotificationsPage.tsx              |   99.16 |    96.81 |     100 |     100 | 96,124,405,505                                                                          
-------------------------------------|---------|----------|---------|---------|-----------------------------------------------------------------------------------------

```

---

## 4. MR Compliance Checklist

* [x] Feature is fully functional and tested on a device or simulator.
* [x] Code is formatted, modularized, reusable, and free of `print()` / debug comments.
* [x] All Unit and UI tests passed successfully.
* [x] Feature branch is merging directly into **Main** (no feature-to-feature merges).
* [x] Submitted before the sprint deadline (Tuesday 23:59).