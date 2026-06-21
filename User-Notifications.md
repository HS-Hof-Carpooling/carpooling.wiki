---
title: User Notifications
---
# Feature: User Notification Toast & Notifications Page

**Status:** In Progress
**Current Scope:** Notification toast component and notification history page
**Author:** @tructrinh869
**Date:** 26/05/2026
**Last Updated:** 21/06/2026

---

## 1. Context

* **User Story:** As a user, I want to receive temporary toast notifications and view my notification history so that I can quickly notice important ride-related updates and review them later when needed.

* **Target Role:**

  * [ ] Admin
  * [x] User
  * [x] Driver
  * [x] Passenger

---

## 2. Architecture

### 2.1 Notification Toast

* `Notification`: Displays temporary toast notifications for ride-related updates.
* Toast rotation logic: Shows unread/new notifications one by one after a configured interval.
* Close button: Allows the user to dismiss the current toast manually.
* Auto-dismiss behavior: Removes the toast automatically after the display duration expires.
* Accessibility:

  * Success notifications use `role="status"` with polite live announcement.
  * Error notifications use `role="alert"` with assertive live announcement.
  * Toast content includes valid semantic time information.

### 2.2 Notifications Page

* `NotificationsPage`: Displays the full notification history/list.
* Notifications are ordered by newest first.
* Each notification includes:

  * Notification category
  * Notification icon
  * Actor name
  * Ride/destination information
  * Time information
  * Read/unread status for screen reader users
* Fallback handling is implemented for:

  * Unknown actor
  * Unknown ride/destination
  * Different notification categories/types

---

## 3. QA & Test Coverage

> **Rule:** Minimum 3 unit tests per function covering real edge cases. Minimum 3 UI tests per ViewController/page.

### 3.1 Unit Tests (9 tests - all passing)

| Function / Logic Area         | Real-Case Scenario Tested                            | Expected Result                                              | Pass (Y/N) |
| ----------------------------- | ---------------------------------------------------- | ------------------------------------------------------------ | ---------- |
| fetchNotifications            | Fetches notifications successfully                   | Returns notifications array with correct structure           | Y          |
| fetchNotifications            | Backend returns 401 unauthorized                     | Throws "Unauthorized - please log in again" error            | Y          |
| fetchNotifications            | Backend request fails with non-401 status            | Throws "Failed to fetch notifications" error                 | Y          |
| markNotificationAsRead        | Successfully marks notification as read              | Calls correct API endpoint with proper headers               | Y          |
| markNotificationAsRead        | Mark as read request fails                           | Throws "Failed to mark notification as read" error           | Y          |
| markNotificationAsRead        | Network error occurs                                 | Throws network error message                                 | Y          |
| Notification Categories       | Handles Ride Request notification                    | Returns notification with correct type and category          | Y          |
| Notification Categories       | Handles Ride Accepted notification                   | Returns notification with success type                       | Y          |
| Notification Categories       | Handles Request Canceled notification                | Returns notification with error type                         | Y          |

---

### 3.2 E2E Tests (27 tests - all passing, 0 skipped)

**Test file:** `frontend/tests/notifications.spec.ts` (9 tests × 3 browsers: Chromium, Firefox, WebKit)

| Component / Page          | Real-Case Scenario Tested                                 | Expected Result                                                               | Pass (Y/N) |
| ------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------- | ---------- |
| `NotificationsPage`       | Renders request notification categories                   | Shows "Request Created", "Ride Request", "Ride Accepted" buttons              | Y          |
| `NotificationsPage`       | Clicking notification marks it as read                    | Calls `/notifications/:id/read` API endpoint                                  | Y          |
| `NotificationsPage`       | Empty state when API returns no notifications             | Shows "No notifications available" message                                    | Y          |
| `NotificationsPage`       | Graceful handling when API fails (500 error)              | Shows empty state, remains usable                                             | Y          |
| `NotificationsPage`       | All 8 notification categories render                      | All categories visible with correct icons and messages                        | Y          |
| `NotificationsPage`       | Sorts by created date (newest first)                      | Most recent notification appears first                                        | Y          |
| `NotificationsPage`       | Exposes read/unread state in accessible names             | aria-label includes "Read" or "Unread" prefix                                 | Y          |
| `Notification` & Page     | WCAG 2.1 AA compliance (axe scan)                         | Zero accessibility violations (wcag2a, wcag2aa, wcag21aa)                     | Y          |
| `NotificationsPage`       | aria-live region for dynamic updates                      | List has `aria-live="polite"` and `aria-relevant="additions text"`            | Y          |
| `Notification`            | Screen reader announces notification details              | aria-label contains category, message text, and relative timestamp            | Y          |

---


## 5. Pipeline Coverage Snippet

```text
test_frontend: passed
```

| File / Area                                     | % Stmts | % Branch | % Funcs | % Lines |
| ----------------------------------------------- | ------: | -------: | ------: | ------: |
| `src/pages/Notifications/NotificationsPage.tsx` |   97.14 |    91.66 |     100 |   97.01 |
| `src/components/Notification/Notification.tsx`  |   84.09 |    69.64 |     100 |   84.41 |

---

## 6. MR Compliance Checklist

* [X] Feature is fully tested manually on the target browser/device.
* [X] Code is formatted, modularized, reusable, and free of debug comments.
* [X] Feature branch is ready to merge into Main.
* [ ] Submitted before the sprint deadline.


