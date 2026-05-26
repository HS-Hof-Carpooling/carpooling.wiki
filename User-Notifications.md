---
title: User Notifications
---
# Feature: User Notification Toast

**Status:** In Progress  
**Current Scope:** Notification toast component only  
**Planned Scope:** Notification page / notification history will be added later.

## 1. Context

- **User Story:** As a user, I want to receive temporary toast notifications about ride-related updates so that I can quickly notice important changes without leaving the current page.
- **Target Role:**
  - [ ] Admin
  - [x] User
  - [x] Driver
  - [x] Passenger
- **Author:** @tructrinh869 
- **Date:** 26/05/2026

---

## 2. Architecture

- `Notification`: Displays temporary toast notifications for ride-related updates.
- Toast timer logic: Shows notifications one by one after a configured interval.
- Close button: Allows the user to dismiss a toast manually.
- Auto-dismiss behavior: Removes a toast automatically after the display duration expires.

> Note: `NotificationViewController` / notification page is not implemented in this scope yet.

---

## 3. QA & Test Coverage

> **Rule:** Min. 3 Unit tests per function covering real edge cases. Min. 3 UI tests per ViewController.

### Unit Tests

| Function | Real-Case Scenario Tested | Expected Result | Pass (Y/N) |
|---|---|---|---|
| Pending | No standalone utility function has been extracted yet | Unit tests will be added when business logic is separated from the component | Pending |

### UI Tests

| Component | Real-Case Scenario Tested | Expected Result | Pass (Y/N) |
|---|---|---|---|
| `Notification` | User opens the app/page where toast component is mounted | No notification is shown immediately | Y |
| `Notification` | User waits for the first notification interval | First toast appears after 3 seconds | Y |
| `Notification` | Multiple intervals pass | Notifications appear one by one every 3 seconds | Y |
| `Notification` | Toast display duration expires | Toast disappears automatically after 5 seconds | Y |
| `Notification` | User clicks the close button | Toast is dismissed immediately | Y |

### Pipeline Coverage Snippet

test_frontend: passed

File                         | % Stmts | % Branch | % Funcs | % Lines
src/components/Notification.tsx | 87.8 | 62.5 | 100 | 85.2
## 4. MR Compliance Checklist

- [ ] Feature is fully functional and tested on a device or simulator.
- [ ] Code is formatted, modularized, reusable, and free of `print()` / debug comments.
- [ ] All Unit and UI tests passed successfully.
- [ ] Feature branch is merging directly into Main.
- [ ] Submitted before the sprint deadline.