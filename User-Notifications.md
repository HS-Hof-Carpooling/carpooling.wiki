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

The `Notification` component displays temporary toast notifications for ride-related updates.

Key behaviours covered:

- Displays unread and recent notifications as toast messages.
- Rotates unread/new notifications one by one after the configured interval.
- Allows users to dismiss the current toast manually.
- Auto-dismisses the toast after the display duration expires.
- Marks the focused toast as read through mouse and keyboard interaction.
- Handles failed mark-as-read requests gracefully by dismissing the toast locally.

Accessibility behaviours covered:

- Success notifications use `role="status"` with polite live announcement.
- Error notifications use `role="alert"` with assertive live announcement.
- Toast content includes accessible labels and semantic time information.

---

### 2.2 Notifications Page

The `NotificationsPage` displays the full notification history list.

Key behaviours covered:

- Displays notification history ordered by newest first.
- Shows notification category, icon, actor name, ride/destination information and time information.
- Supports read/unread status for screen reader users.
- Handles all supported notification categories.
- Handles empty state and API failure gracefully.
- Provides fallback copy for missing actor, ride or destination information.
- Uses `aria-live="polite"` and `aria-relevant="additions text"` for dynamic notification updates.

---

## 3. QA & Test Coverage

### Test Summary

| Test Type | File Location | Total Tests | Status |
|---|---|---:|---|
| Unit Tests | `frontend/src/lib/notifications.test.ts` | 9 | Passed |
| UI Component Tests | `frontend/src/components/Notification/Notification.test.tsx` | 14 | Passed |
| UI Page Tests | `frontend/src/pages/Notifications/NotificationsPage.test.tsx` | 13 | Passed |
| E2E Tests | `frontend/tests/notifications.spec.ts` | 27 | Passed |
| **Total** |  | **63** | **All Passing** |

---

## 4. Unit Test Coverage

**Test file:** `frontend/src/lib/notifications.test.ts`  
**Total:** 9 tests  
**Status:** All passing

| Function / Logic Area | Scenario Tested | Expected Result | Pass |
|---|---|---|---|
| `fetchNotifications` | Fetches notifications successfully with valid user ID | Returns notifications array with correct structure | Y |
| `fetchNotifications` | Backend returns 401 unauthorized | Throws `Unauthorized - please log in again` error | Y |
| `fetchNotifications` | Backend request fails with non-401 status | Throws failed fetch error | Y |
| `markNotificationAsRead` | Successfully marks notification as read | Calls `/notifications/:id/read` API with correct headers | Y |
| `markNotificationAsRead` | Mark-as-read request fails | Throws failed mark-as-read error | Y |
| `markNotificationAsRead` | Network error occurs | Throws network error message | Y |
| Notification Categories | Handles Ride Request notification | Returns notification with `info` type and correct category | Y |
| Notification Categories | Handles Ride Accepted notification | Returns notification with `success` type | Y |
| Notification Categories | Handles Request Canceled notification | Returns notification with `error` type | Y |

---

## 5. UI Component Test Coverage

**Test file:** `frontend/src/components/Notification/Notification.test.tsx`  
**Total:** 14 tests  
**Status:** All passing

| Component / Feature | Scenario Tested | Expected Result | Pass |
|---|---|---|---|
| `Notification` component | No notifications available | No toast is displayed | Y |
| `Notification` component | Ride Request notification | Toast shows category, actor name, join request message and destination | Y |
| `Notification` component | User clicks close button | Toast is dismissed and mark-as-read API is called | Y |
| `Notification` component | Notification type controls ARIA role | Error uses `role="alert"` and success uses `role="status"` | Y |
| `Notification` component | Multiple unread notifications | Toast cycles to the next unread notification after dismissal | Y |
| `Notification` component | Ride Created notification | Shows success icon and correct success message | Y |
| `Notification` component | Request Canceled notification | Shows error styling, alert role and actor name | Y |
| `Notification` component | Ride Accepted notification | Shows driver name and accepted request message | Y |
| `Notification` component | Read or stale notifications | Read and notifications older than 10 minutes are ignored | Y |
| `Notification` component | Passenger cancellation | Shows cancellation message and relative time formatting | Y |
| `Notification` component | Multiple notification categories | Cycles through supported categories with correct copy | Y |
| `Notification` component | Keyboard interaction | Enter key marks focused toast as read | Y |
| `Notification` component | Mark-as-read API failure | Toast is dismissed locally and error is logged | Y |
| `Notification` component | Accessibility attributes | Correct `aria-live` and role attributes are applied | Y |

---

## 6. UI Page Test Coverage

**Test file:** `frontend/src/pages/Notifications/NotificationsPage.test.tsx`  
**Total:** 13 tests  
**Status:** All passing

| Page / Feature | Scenario Tested | Expected Result | Pass |
|---|---|---|---|
| `NotificationsPage` | Page renders with proper structure | Navbar, heading and notification list are displayed | Y |
| `NotificationsPage` | Multiple notification categories | Categories and icons are rendered correctly | Y |
| `NotificationsPage` | Backend actor and ride data | Actor names and destinations are displayed correctly | Y |
| `NotificationsPage` | User clicks notification | Calls `/notifications/:id/read` and remains on `/notifications` | Y |
| `NotificationsPage` | Empty notification list | Shows `No notifications available` message | Y |
| `NotificationsPage` | Time rendering | Each notification has a semantic `<time>` element with ISO dateTime | Y |
| `NotificationsPage` | All 8 supported categories | All categories render correctly | Y |
| `NotificationsPage` | Date sorting | Newest notification appears first | Y |
| `NotificationsPage` | Missing ride details | Fallback copy is displayed | Y |
| `NotificationsPage` | Fetch API failure | Error is logged and page remains usable | Y |
| `NotificationsPage` | Mark-as-read failure | Error is logged and notification remains clickable | Y |
| `NotificationsPage` | Read/unread accessibility | Accessible name includes read/unread state | Y |
| `NotificationsPage` | Unknown category | Unknown category is handled gracefully | Y |

---

## 7. E2E Test Coverage

**Test file:** `frontend/tests/notifications.spec.ts`  
**Browsers:** Chromium, Firefox, WebKit  
**Total:** 9 scenarios x 3 browsers = 27 tests  
**Skipped:** 0  
**Status:** All passing

| Page / Feature | Scenario Tested | Expected Result | Pass |
|---|---|---|---|
| `NotificationsPage` | Renders request notification categories | Shows `Request Created`, `Ride Request` and `Ride Accepted` buttons | Y |
| `NotificationsPage` | Clicking notification marks it as read | Calls `/notifications/:id/read` API endpoint | Y |
| `NotificationsPage` | Empty state | Shows `No notifications available` message | Y |
| `NotificationsPage` | API returns 500 error | Shows empty state and page remains usable | Y |
| `NotificationsPage` | All 8 notification categories | All categories are visible with correct messages | Y |
| `NotificationsPage` | Sorting by created date | Most recent notification appears first | Y |
| `NotificationsPage` | WCAG 2.1 AA compliance | Axe scan returns zero accessibility violations | Y |
| `NotificationsPage` | Screen reader announcement | Accessible label includes notification details and relative timestamp | Y |
| `NotificationsPage` | Dynamic update live region | List uses `aria-live="polite"` and `aria-relevant="additions text"` | Y |

---

## 8. Pipeline Coverage

```text
test_frontend: passed
```

| File / Area | Statements | Branches | Functions | Lines |
|---|---:|---:|---:|---:|
| `src/pages/Notifications/NotificationsPage.tsx` | 97.87% | 92.18% | 100% | 100% |
| `src/components/Notification/Notification.tsx` | 90.17% | 73.33% | 91.30% | 95.04% |

**Note:** CSS module files are style-only files and are not considered part of the functional test coverage assessment.

---

## 6. MR Compliance Checklist

* [X] Feature is fully tested manually on the target browser/device.
* [X] Code is formatted, modularized, reusable, and free of debug comments.
* [X] Feature branch is ready to merge into Main.
* [ ] Submitted before the sprint deadline.


