# Feature: Profile Management

## 1. Context

* **User Story:**
  - "Als Nutzer möchte ich ein Profil haben, um grundlegende und wesentliche Informationen über mich anzuzeigen."
  - "Als Admin möchte ich sicherstellen, dass der Fahrer einen gültigen Führerschein / die Versicherung hat, um die Sicherheit der Fahrt zu gewährleisten." (Document upload for verification)
* **Target Role:**
  - [x] **Admin**
  - [x] **User**
  - [ ] **Driver**
  - [ ] **Passenger**
* **Author:** @antoniomelero
* **Date:** 16/06/2026

---

## 2. Architecture

* **`ProfilePage`**: Main page container integrating Navbar, authentication context, and Profile component with Supabase vehicle data persistence
* **`Profile`**: Reusable UI component displaying user avatar, ride statistics, vehicle details editing, and document management
* **`handleSaveVehicle()`**: Saves or updates vehicle data (model, license plate, wheelchair accessibility) to Supabase vehicles table
* **`handleFileSelect()`**: Uploads driver documents (license, insurance) to Supabase storage with validation (file type + size \< 10MB)
* **`handleDeleteDocument()`**: Removes uploaded documents from storage bucket
* **`fetchVehicles()`**: Retrieves user's existing vehicle data on component mount

---

## 3. QA & Test Coverage

> **Rule:** Min. 1 Unit tests per function (covering real edge cases). Min. 1 UI tests per ViewController (via Expo app on device).

### Unit Tests

| Function | Real-Case Scenario Tested | Expected Result | Pass (Y/N) |
|----------|---------------------------|-----------------|:----------:|
| `handleSaveVehicle()` | Save new vehicle with empty database (no existing vehicle) | New vehicle inserted with default seat_capacity=4, service_animal_allowed=true | [x] |
| `handleSaveVehicle()` | Update existing vehicle when user already has vehicle record | Vehicle updated with new timestamp, no duplicate created | [x] |
| `handleSaveVehicle()` | Database error during save operation (constraint violation) | Error thrown and displayed to user in UI | [x] |
| `handleFileSelect()` | Upload file exceeding 10MB size limit | Rejected with error message "File size must be less than 10MB" | [x] |
| `handleFileSelect()` | Upload invalid file type (e.g., .exe instead of PDF/image) | Rejected with error "Only PDF and image files are allowed" | [x] |
| `handleFileSelect()` | Storage bucket returns error during upload | Error caught and displayed as "Failed to upload document" | [x] |
| `handleDeleteDocument()` | Delete fails due to network/storage error | Error caught and "Failed to delete document" shown | [x] |
| `fetchVehicles()` | User not logged in (null authUser) | Early return, no Supabase query executed | [x] |
| `fetchVehicles()` | Supabase query returns error | Error logged, empty vehicle list displayed | [x] |
| `fetchDocuments()` | Storage bucket inaccessible | Error caught, "Failed to load documents" displayed | [x] |

### Pipeline Coverage Snippet

> **Note:** Flag empty placeholder files showing a false "100%" due to lack of logic.

* **Overall Statement Coverage:** 93.25%

```text
All files          |   93.25 |     91.2 |   96.64 |   94.03 |                   
 Profile.tsx       |   94.38 |    84.37 |   94.73 |   98.73 | 200               
 ProfilePage.tsx   |   93.75 |    83.33 |     100 |     100 | 35,66-93          
```

---

## 4. MR Compliance Checklist

_To be completed by the developer before assigning a reviewer._

- [ ] Feature is fully functional and tested on a device or simulator.
- [ ] Code is formatted, modularized, reusable, and free of `print()` / debug comments.
- [ ] All Unit and UI tests passed successfully.
- [ ] Feature branch is merging directly into **Main** (no feature-to-feature merges).
- [ ] Submitted before the sprint deadline (Tuesday 23:59).