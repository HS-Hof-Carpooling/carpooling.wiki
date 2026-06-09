---
title: User Notifications
---
# Feature: User Notification Toast & Notifications Page

**Status:** In Progress
**Current Scope:** Notification toast component and notification history page
**Author:** @tructrinh869
**Date:** 26/05/2026
**Last Updated:** 09/06/2026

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

### 3.1 Unit Tests

| Function / Logic Area                | Real-Case Scenario Tested                                | Expected Result                                                 | Pass (Y/N) |
| ------------------------------------ | -------------------------------------------------------- | --------------------------------------------------------------- | ---------- |
| Toast notification filtering         | Notification older than the configured new window exists | Old notification is filtered out and not shown as a toast       | Y          |
| Toast notification rotation          | Multiple unread notifications exist                      | Notifications are displayed one by one after the toast duration | Y          |
| Toast manual dismissal               | User clicks the close button                             | Current toast is dismissed and the next toast can be shown      | Y          |
| Time formatting - NOW                | Newest notification is displayed                         | Time is shown as `NOW`                                          | Y          |
| Time formatting - minutes            | Older notification exists within minute range            | Minute-based time format is displayed correctly                 | Y          |
| Time formatting - datetime attribute | Time element is rendered                                 | Valid `datetime` attribute is added to the time element         | Y          |
| Notification page sorting            | Multiple notifications exist                             | Notifications are ordered by newest first                       | Y          |
| Notification page fallback - actor   | Actor data is missing or unknown                         | Fallback actor name is displayed correctly                      | Y          |
| Notification page fallback - ride    | Ride data is missing or unknown                          | Fallback ride/destination text is displayed correctly           | Y          |
| Notification count mapping           | Notification data is rendered on the page                | Displayed notification count matches source data                | Y          |

---

### 3.2 UI Tests

| Component / Page    | Real-Case Scenario Tested                                   | Expected Result                                                         | Pass (Y/N) |
| ------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------- | ---------- |
| `Notification`      | User opens a page where the toast component is mounted      | Newest unread notification can be shown immediately                     | Y          |
| `Notification`      | Toast duration passes                                       | Component cycles to the next notification                               | Y          |
| `Notification`      | User clicks close button                                    | Current toast is dismissed immediately                                  | Y          |
| `Notification`      | Old notification exists outside the new notification window | Old notification is not displayed                                       | Y          |
| `Notification`      | Success notification is rendered                            | Toast uses `role="status"` and polite `aria-live`                       | Y          |
| `Notification`      | Error notification is rendered                              | Toast uses `role="alert"` and assertive `aria-live`                     | Y          |
| `Notification`      | Success notification is displayed                           | Success icon is rendered                                                | Y          |
| `Notification`      | Error notification is displayed                             | Error icon is rendered                                                  | Y          |
| `NotificationsPage` | User opens the notifications page                           | Page and notification list container are rendered                       | Y          |
| `NotificationsPage` | Multiple notification categories exist                      | Each category is rendered with correct content and icons                | Y          |
| `NotificationsPage` | Notifications have different creation times                 | Newest notification appears first                                       | Y          |
| `NotificationsPage` | Notification time is rendered                               | Visible and screen-reader time text are displayed                       | Y          |
| `NotificationsPage` | Notification is already read                                | Screen reader text includes `Read` status                               | Y          |
| `NotificationsPage` | Notification time is displayed in days                      | Singular and plural day formats are displayed correctly                 | Y          |
| `NotificationsPage` | Multiple notification types exist                           | All supported notification types are rendered correctly                 | Y          |
| `NotificationsPage` | Actor and ride data exist                                   | Actor and ride information are mapped correctly to notification content | Y          |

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


