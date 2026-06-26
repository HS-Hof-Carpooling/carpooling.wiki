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
- Does not fetch notifications when no authenticated user is available.
- Logs fetch failures and keeps the toast hidden.
- Rotates unread/new notifications one by one after the configured interval.
- Allows users to dismiss the current toast manually.
- Auto-dismisses the toast after the display duration expires.
- Marks the focused toast as read through mouse and keyboard interaction.
- Supports both Enter and Space keyboard activation.
- Handles failed mark-as-read requests gracefully by dismissing the toast locally.
- Ignores read notifications and notifications older than the configured freshness window.
- Supports fallback copy when notification date or ride details are missing.
- Supports supported ride/request categories and unknown category fallback.

Accessibility behaviours covered:

- Success notifications use `role="status"` with polite live announcement.
- Error notifications use `role="alert"` with assertive live announcement.
- Toast content includes accessible labels and semantic time information.
- Focused toast can be marked as read by keyboard without navigating away.

---

### 2.2 Notifications Page

The `NotificationsPage` displays the full notification history list.

Key behaviours covered:

- Displays notification history ordered by newest first.
- Does not fetch notifications when no authenticated user is available.
- Shows notification category, icon, actor name, ride/destination information and time information.
- Supports read/unread status for screen reader users.
- Handles all supported notification categories.
- Handles empty state and API failure gracefully.
- Provides fallback copy for missing actor, ride or destination information.
- Handles unknown categories gracefully.
- Keeps the page usable when fetch or mark-as-read requests fail.
- Uses `aria-live="polite"` and `aria-relevant="additions text"` for dynamic notification updates.
- Exposes notification details and relative timestamp through accessible names.

---

## 3. QA & Test Coverage

### Test Summary

| Test Type | File Location | Total Tests | Status |
|---|---|---:|---|
| Unit Tests | `frontend/src/lib/notifications.test.ts` | 10 | Passed |
| UI Component Tests | `frontend/src/components/Notification/Notification.test.tsx` | 21 | Passed |
| UI Page Tests | `frontend/src/pages/Notifications/NotificationsPage.test.tsx` | 14 | Passed |
| E2E Tests | `frontend/tests/notifications.spec.ts` | 18 | Passed |
| **Total** |  | **63** | **All Passing** |

---

## 4. Unit Test Coverage

**Test file:** `frontend/src/lib/notifications.test.ts`  
**Total:** 10 tests  
**Status:** All passing

| Function / Logic Area | Scenario Tested | Expected Result | Pass |
|---|---|---|---|
| `fetchNotifications` | Fetches notifications successfully with valid user ID | Returns notifications array with correct structure | Y |
| `fetchNotifications` | Missing related ride IDs | Maps missing related ride IDs to undefined fields | Y |
| `fetchNotifications` | Backend returns 401 unauthorized | Throws `Unauthorized - please log in again` error | Y |
| `fetchNotifications` | Backend request fails with non-401 status | Throws failed fetch error | Y |
| `markNotificationAsRead` | Successfully marks notification as read | Calls `/notifications/:id/read` API with correct headers | Y |
| `markNotificationAsRead` | Mark-as-read request fails | Throws failed mark-as-read error | Y |
| `markNotificationAsRead` | Network error occurs | Throws network error message | Y |
| Notification Categories | Handles Ride Request notification from `ride_requests` table | Returns notification with `info` type and correct category | Y |
| Notification Categories | Handles Ride Accepted notification from `ride_requests` table | Returns notification with `success` type | Y |
| Notification Categories | Handles Request Canceled notification from `ride_requests` table | Returns notification with `error` type | Y |

---

## 5. UI Component Test Coverage

**Test file:** `frontend/src/components/Notification/Notification.test.tsx`  
**Total:** 21 tests  
**Status:** All passing

| Component / Feature | Scenario Tested | Expected Result | Pass |
|---|---|---|---|
| `Notification` component | No notifications available | No toast is displayed | Y |
| `Notification` component | No authenticated user is available | Notifications are not fetched | Y |
| `Notification` component | Fetch request fails | Error is logged and toast remains hidden | Y |
| `Notification` component | Ride Request notification | Toast shows category, actor name, join request message and destination | Y |
| `Notification` component | Missing `createdAt` value | Uses fallback copy, NOW time and fallback datetime | Y |
| `Notification` component | User clicks close button | Toast is dismissed and mark-as-read API is called | Y |
| `Notification` component | Notification type controls ARIA role | Error uses `role="alert"` and success uses `role="status"` | Y |
| `Notification` component | Read flag changes after filtering | Read toast label is rendered correctly | Y |
| `Notification` component | Multiple unread notifications | Toast cycles to the next unread notification after dismissal | Y |
| `Notification` component | Auto-dismiss timer | Toast is dismissed after the configured display duration | Y |
| `Notification` component | Ride Created notification | Shows success icon and correct success message | Y |
| `Notification` component | Request Canceled notification | Shows error styling, alert role and actor name | Y |
| `Notification` component | Ride Accepted notification | Shows driver name and accepted request message from `ride_requests` table | Y |
| `Notification` component | Read or stale notifications | Read notifications and notifications older than 10 minutes are ignored | Y |
| `Notification` component | Passenger cancellation and ride cancellation | Shows cancellation copy and relative day-old time text | Y |
| `Notification` component | String `createdAt` values | Formats hour-old and plural-day relative time correctly | Y |
| `Notification` component | Ride canceled, request created and unknown category | Displays correct category copy or fallback copy | Y |
| `Notification` component | Keyboard interaction with Enter | Marks focused toast as read without navigating | Y |
| `Notification` component | Keyboard interaction with Space | Marks toast as read and falls back to an empty user ID where needed | Y |
| `Notification` component | Mark-as-read failure from toast body activation | Error is logged | Y |
| `Notification` component | Mark-as-read API failure | Toast is dismissed locally even when API request fails | Y |

---

## 6. UI Page Test Coverage

**Test file:** `frontend/src/pages/Notifications/NotificationsPage.test.tsx`  
**Total:** 14 tests  
**Status:** All passing

| Page / Feature | Scenario Tested | Expected Result | Pass |
|---|---|---|---|
| `NotificationsPage` | Page renders with proper structure and accessibility | Navbar, heading and notification list are displayed | Y |
| `NotificationsPage` | Multiple notification categories | Categories and icons are rendered correctly | Y |
| `NotificationsPage` | Backend actor and ride data | Actor names and destinations are displayed correctly | Y |
| `NotificationsPage` | User clicks notification | Calls `/notifications/:id/read` and remains on `/notifications` | Y |
| `NotificationsPage` | Empty notification list | Shows `No notifications available` message | Y |
| `NotificationsPage` | No authenticated user is available | Notifications are not fetched | Y |
| `NotificationsPage` | Time rendering | Each notification has a semantic `<time>` element with ISO `dateTime` attribute | Y |
| `NotificationsPage` | All 8 supported categories | All categories render correctly | Y |
| `NotificationsPage` | Backend string date values | Sorts by created date and formats hour/day-old notifications correctly | Y |
| `NotificationsPage` | Singular hour and day labels | Accessible names use correct singular/plural time labels | Y |
| `NotificationsPage` | Missing schedule details | Ride canceled fallback copy and home link are displayed | Y |
| `NotificationsPage` | Missing ride details and unknown categories | Fallback copy is displayed and unknown category text is handled safely | Y |
| `NotificationsPage` | Fetch API failure | Error is logged and page remains usable | Y |
| `NotificationsPage` | Mark-as-read failure | Error is logged and notification remains clickable | Y |

---

## 7. E2E Test Coverage

**Test file:** `frontend/tests/notifications.spec.ts`  
**Browsers:** Chromium, Mobile Chrome  
**Total:** 9 scenarios x 2 browsers = 18 tests  
**Skipped:** 0  
**Status:** All passing

| Page / Feature | Scenario Tested | Expected Result | Pass |
|---|---|---|---|
| `NotificationsPage` | Renders request notification categories | Shows `Request Created`, `Ride Request` and `Ride Accepted` buttons | Y |
| `NotificationsPage` | Clicking notification marks it as read | Calls `/notifications/:id/read` API endpoint | Y |
| `NotificationsPage` | Empty state | Shows `No notifications available` message | Y |
| `NotificationsPage` | API returns 500 error | Shows empty state and page remains usable | Y |
| `NotificationsPage` | All notification categories | All categories are visible with correct messages | Y |
| `NotificationsPage` | Sorting by created date and read state | Most recent notification appears first and read state is exposed in accessible names | Y |
| `NotificationsPage` | WCAG 2.1 AA compliance | Axe scan returns zero accessibility violations | Y |
| `NotificationsPage` | Screen reader announcement | Accessible label includes notification details and relative timestamp | Y |
| `NotificationsPage` | Dynamic update live region | List uses `aria-live="polite"` and `aria-relevant="additions text"` | Y |

---

## 8. Pipeline Coverage

```text
test_frontend: passed
```

| File / Area | Statements | Branches | Functions | Lines | Uncovered Lines |
|---|---:|---:|---:|---:|---|
| `src/components/Notification/Notification.tsx` | 99.13% | 96.11% | 100% | 99.04% | 124 |
| `src/pages/Notifications/NotificationsPage.tsx` | 99.00% | 96.15% | 100% | 100% | 86, 114, 323, 394 |

**Note:** CSS module files are style-only files and are not considered part of the functional test coverage assessment.

---

## 6. MR Compliance Checklist

* [X] Feature is fully tested manually on the target browser/device.
* [X] Code is formatted, modularized, reusable, and free of debug comments.
* [X] Feature branch is ready to merge into Main.
* [X] Submitted before the sprint deadline.


