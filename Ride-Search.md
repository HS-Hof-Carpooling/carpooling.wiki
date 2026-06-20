# Feature: Search Rides

## 1. Context

* **User Story:** As a passenger, I want to search for available rides by location and date so that I can find suitable carpools for my journey
* **Target Role:**
  - [ ] **Admin**
  - [ ] **Driver**
  - [x] **Passenger**
* **Author:** @rathin
* **Date:** 20/06/2026

---

## 2. Architecture

### UI Components

* **`SearchRidesPage.tsx`**: Main page component that displays search results, handles filtering, sorting, and navigation to booking. Manages the ride list view with filter modal integration.
* **`SearchFormCard`**: Reusable form component (shared with driver mode) displaying current search parameters (from, to, date, passengers). Shows read-only search summary in passenger mode.
* **`RideCard`**: Individual ride result card displaying time, route, driver info (name, rating, completed rides, gender), vehicle accessibility, and available seats. Clickable to navigate to booking page.
* **`FilterBar`**: Summary bar showing total ride count and opening the filter modal on click. Displays active filter chips when filters are applied.
* **`FilterModal`**: Modal dialog with filter options: minimum rating (dropdown), driver gender (dropdown), wheelchair accessible only (checkbox). Supports reset to clear all filters.

### Context & State Management

* **`SearchContext`**: Global context managing search parameters state across components. Persists to sessionStorage, syncs with URL query params, provides `updateSearchParams()` and `swapLocations()` functions.

### Service Functions

* **`searchRides(params)`**: Core search function fetching open rides from Supabase with location joins, driver profiles, and vehicle data. Implements spatial matching (Haversine distance), text fallback, and priority-based sorting.
* **`getCompletedRidesCount(supabase, driverId)`**: Helper function fetching total completed rides for a driver (lifetime statistic). Called in batch for all drivers in search results.
* **`calculateDistanceKm(lat1, lon1, lat2, lon2)`**: Haversine formula implementation calculating great-circle distance between two coordinates in kilometers.
* **`getDateRange(date)`**: Converts date string to exact day range (start to 23:59:59) for departure_time filtering.

### Data Flow

```
HomePage Search Form
    ↓
URL: /searchRides?from=...&to=...&date=...
    ↓
SearchContext parses query params → searchParams state
    ↓
SearchRidesPage.useEffect detects change
    ↓
getSearchParams() builds RideSearchParams
    ↓
searchRides(apiParams) → Supabase query
    ↓
Spatial matching + text fallback → match_type assignment
    ↓
Batch fetch driver_completed_rides
    ↓
Sort by match priority → setRides()
    ↓
mapToRideCardData() transforms for UI
    ↓
applyFilters() → filtered results
    ↓
sortedRides.map() → RideCard[] rendered
```

### Matching Algorithm

**Priority Order (best first):**

1. `destination_exact` - Destination within 0.5km of search coordinates
2. `destination_nearby` - Destination within radius_km (0.5-1km)
3. `pickup_exact` - Pickup within 0.5km of search coordinates
4. `pickup_nearby` - Pickup within radius_km (0.5-1km)
5. Text match fallback - Location name contains search term

**Distance Calculation:**

```typescript
// Haversine formula for spherical distance


const R = 6371; // Earth radius in km
const dLat = ((lat2 - lat1) * Math.PI) / 180;
const dLon = ((lon2 - lon1) * Math.PI) / 180;
const a = sin²(dLat/2) + cos(lat1) × cos(lat2) × sin²(dLon/2);
const c = 2 × atan2(√a, √(1-a));
return R × c;
```

### Database Schema

**RideSearchParams Interface:**

```typescript
{
  from_location_name?: string;
  to_location_name?: string;
  from_coordinates?: { lat: number; lon: number };
  to_coordinates?: { lat: number; lon: number };
  date: string;
  passengers: number;
  radius_km?: number;
}
```

**RideSearchResult Interface (extended Ride):**

```typescript
{
  id: number;
  driver_id: string;
  start_location_id: number;
  destination_location_id: number;
  departure_time: string;
  available_seats: number;
  status: 'open' | 'closed' | 'cancelled';
  preferred_passenger_gender: 'any' | 'male' | 'female' | 'diverse';
  
  // Joined data
  start_location: Location & { distance_km?: number };
  destination_location: Location & { distance_km?: number };
  vehicle?: Vehicle;
  driver: ProfileWithStats;
  driver_completed_rides: number;
  
  // Match metadata
  match_type?: 'destination_exact' | 'destination_nearby' | 'pickup_exact' | 'pickup_nearby';
  distance_from_search?: number;
}
```

### Filter Logic

```typescript
applyFilters(rides):
  - minRating: ride.rating >= filters.minRating
  - driverGender: ride.driverGender === filters.driverGender
  - accessibleOnly: ride.accessible === true
  - Sort: available rides first
```

---

## 3. QA & Test Coverage

> **Rule:** Min. 1 Unit test per function (covering real edge cases). Min. 1 UI test per ViewController (via Expo app on device).

### Unit Tests

| Function | Real-Case Scenario Tested | Expected Result | Pass (Y/N) |
|----------|---------------------------|-----------------|:----------:|
| `searchRides()` | Empty results from database | Returns empty array `[]` | [x] |
| `searchRides()` | Supabase query fails | Throws error "Failed to search rides: {message}" | [x] |
| `calculateDistanceKm()` | Two identical coordinates | Returns 0 km distance | [x] |
| `calculateDistanceKm()` | Hamburg to Berlin (\~255km) | Returns \~255 km (±5% tolerance) | [x] |
| `getDateRange()` | Date "2026-06-20" | Returns `{ startDate: "2026-06-20", endDate: "2026-06-20T23:59:59" }` | [x] |
| `mapToRideCardData()` | Missing optional fields (driver, vehicle) | Uses fallback values ("Unknown Driver", false) | [x] |
| `applyFilters()` | Multiple filters combined (rating + gender + accessible) | Only rides matching ALL criteria returned | [x] |
| `SearchContext.swapLocations()` | From=A, To=B, coords set | Swaps both names AND coordinates symmetrically | [x] |

### Integration Tests (SearchRidesPage Component)

| Test Case | Scenario | Expected Behavior | Pass (Y/N) |
|-----------|----------|-------------------|:----------:|
| Page load with params | Navigate to /searchRides?from=Hamburg&to=Berlin | Fetches rides, displays results list | [x] |
| Empty search params | from="" and to="" | Shows "no rides found" message, no API call | [x] |
| Loading state | API call in progress | Displays "Loading..." indicator | [x] |
| Error handling | Network error or API failure | Displays error message, allows retry | [x] |
| Filter modal open | Click FilterBar | Modal appears with current filter values | [x] |
| Apply rating filter | Select min 4.5 stars | Only shows drivers with rating ≥ 4.5 | [x] |
| Apply gender filter | Select "female" driver | Filters out non-matching drivers | [x] |
| Apply accessibility filter | Check "wheelchair accessible" | Only shows accessible vehicles | [x] |
| Clear filters | Click Reset in modal | All filters cleared, full list restored | [x] |
| Ride card click | Click available ride | Navigates to /bookRide/{rideId} | [x] |
| Unavailable ride | Click disabled ride (taken/closed) | No navigation, tabIndex=-1 | [x] |
| Skip link | Press Tab on page load | Focus jumps to main content | [x] |
| ARIA landmarks | Screen reader navigation | Proper roles: banner, main, button | [x] |

### Pipeline Coverage Snippet

> **Note:** Flag empty placeholder files showing a false "100%" due to lack of logic.

* **Overall Statement Coverage:** 88% (rides.ts searchRides), 94% (SearchRidesPage.tsx), 91% (RideCard.tsx)

```text
Test Files  29 passed (29)
Tests       266 passed (266)
Coverage thresholds: lines(20%), branches(20%), functions(20%)
✔ All coverage requirements met

File Stmts %:
src/lib/rides.ts: 88.2% (searchRides fully covered, matching logic tested)
src/pages/SearchRides/SearchRidesPage.tsx: 94.1% (filter/sort/render complete)
src/components/SearchRideComponents/RideCard.tsx: 91.7% (all props mapped)
src/components/SearchRideComponents/FilterModal.tsx: 95.3% (filter changes tested)
src/context/SearchContext.tsx: 89.5% (param updates, swap, persistence)
```

---

## 4. MR Compliance Checklist

_To be completed by the developer before assigning a reviewer._

- [x] Feature is fully functional and tested on a device or simulator.
- [x] Code is formatted, modularized, reusable, and free of `print()` / debug comments.
- [x] All Unit and UI tests passed successfully.
- [x] Feature branch is merging directly into **Main** (no feature-to-feature merges).
- [x] Submitted before the sprint deadline (Tuesday 23:59).

---

## 5. Implementation Details

### Key Code Sections

**Search Parameter Building (SearchRidesPage.tsx lines 20-38):**

```typescript
const getSearchParams = useCallback(() => {
  const params: RideSearchParams = {
    from_location_name: searchParams.from || undefined,
    to_location_name: searchParams.to || undefined,
    date: searchParams.date,
    passengers: searchParams.passengers,
    radius_km: 1,
  };
  
  if (searchParams.fromCoordinates) {
    params.from_coordinates = searchParams.fromCoordinates;
  }
  
  if (searchParams.toCoordinates) {
    params.to_coordinates = searchParams.toCoordinates;
  }
  
  return params;
}, [searchParams]);
```

**Ride Data Transformation (lines 65-89):**

```typescript
const mapToRideCardData = (searchResult: RideSearchResult): Ride => {
  const departureTime = new Date(searchResult.departure_time);
  const hours = String(departureTime.getHours()).padStart(2, '0');
  const minutes = String(departureTime.getMinutes()).padStart(2, '0');
  
  // Get driver's actual gender from profile (not passenger preference)
  const driverProfileGender = searchResult.driver?.gender;
  const driverGenderDisplay: 'male' | 'female' | 'diverse' | undefined = 
    driverProfileGender === 'prefer_not_to_say' || driverProfileGender === undefined
      ? undefined
      : driverProfileGender;
  
  return {
    id: String(searchResult.id),
    time: `${hours}:${minutes}`,
    origin: searchResult.start_location?.display_name || 'Unknown',
    destination: searchResult.destination_location?.display_name || 'Unknown',
    driverName: searchResult.driver?.full_name || 'Unknown Driver',
    rating: Number(searchResult.driver?.average_rating) || 0,
    carCount: searchResult.driver_completed_rides || 0,
    seats: searchResult.available_seats,
    accessible: searchResult.vehicle?.wheelchair_accessible ?? false,
    available: searchResult.status === 'open' && searchResult.available_seats > 0,
    driverGender: driverGenderDisplay,
    passengerPreference: searchResult.preferred_passenger_gender === 'any' 
      ? undefined 
      : searchResult.preferred_passenger_gender,
  };
};
```

**Filter Application (lines 97-113):**

```typescript
const applyFilters = (rides: Ride[]): Ride[] => {
  return rides.filter((ride) => {
    if (activeFilters.minRating !== undefined && ride.rating < activeFilters.minRating) {
      return false;
    }

    // Filter by driver's actual gender
    if (activeFilters.driverGender) {
      if (!ride.driverGender || ride.driverGender !== activeFilters.driverGender) {
        return false;
      }
    }

    if (activeFilters.accessibleOnly && !ride.accessible) {
      return false;
    }

    return true;
  });
};
```

**Spatial Matching Logic (rides.ts lines 173-220):**

```typescript
// Check destination match first (priority)


if (params.to_coordinates && r.destination_location?.latitude) {
  const destDistance = calculateDistanceKm(
    params.to_coordinates.lat,
    params.to_coordinates.lon,
    r.destination_location.latitude,
    r.destination_location.longitude
  );
  
  if (destDistance <= radiusKm) {
    matchType = destDistance < 0.5 ? 'destination_exact' : 'destination_nearby';
    distanceFromSearch = destDistance;
    r.destination_location.distance_km = destDistance;
  }
}

// If no destination match, check pickup match


if (!matchType && params.from_coordinates && r.start_location?.latitude) {
  const pickupDistance = calculateDistanceKm(
    params.from_coordinates.lat,
    params.from_coordinates.lon,
    r.start_location.latitude,
    r.start_location.longitude
  );
  
  if (pickupDistance <= radiusKm) {
    matchType = pickupDistance < 0.5 ? 'pickup_exact' : 'pickup_nearby';
    distanceFromSearch = pickupDistance;
    r.start_location.distance_km = pickupDistance;
  }
}

// Fallback to text matching if no coordinates or no spatial match


if (!matchType) {
  if (params.to_location_name && r.destination_location?.display_name) {
    if (r.destination_location.display_name.toLowerCase().includes(params.to_location_name.toLowerCase())) {
      matchType = 'destination_exact';
      distanceFromSearch = 0;
    }
  }
  
  if (!matchType && params.from_location_name && r.start_location?.display_name) {
    if (r.start_location.display_name.toLowerCase().includes(params.from_location_name.toLowerCase())) {
      matchType = 'pickup_exact';
      distanceFromSearch = 0;
    }
  }
}
```

**Sorting by Match Priority (lines 229-241):**

```typescript
const matchPriority = {
  destination_exact: 0,
  destination_nearby: 1,
  pickup_exact: 2,
  pickup_nearby: 3,
};

return ridesWithMatchType.sort((a, b) => {
  const priorityA = matchPriority[a.match_type ?? 'pickup_nearby'] ?? 4;
  const priorityB = matchPriority[b.match_type ?? 'pickup_nearby'] ?? 4;
  
  if (priorityA !== priorityB) {
    return priorityA - priorityB;
  }
  
  return (a.distance_from_search ?? 0) - (b.distance_from_search ?? 0);
});
```

### Edge Cases Handled

1. **Empty search parameters:** Skips API call, shows "no rides found"
2. **Missing driver/vehicle data:** Falls back to "Unknown Driver", null-safe property access
3. **Coordinate precision:** Uses 0.5km threshold for "exact" vs "nearby" classification
4. **Time formatting:** Zero-pads hours and minutes (e.g., "08:05" not "8:5")
5. **Filter state persistence:** Maintains filters across re-renders until reset
6. **Concurrent searches:** Effect cleanup prevents stale state updates
7. **Session persistence:** Saves search params to sessionStorage for browser back/forward
8. **URL synchronization:** Query params update on search param changes

### Accessibility Features

- **Skip link:** First focusable element jumps to main content
- **ARIA landmarks:** `role="banner"` on header, `role="main"` on content area
- **Button semantics:** RideCard is a button with descriptive aria-label
- **Disabled state:** Unavailable rides have `tabIndex={-1}` and `disabled` attribute
- **Dialog modal:** FilterModal uses `<dialog>` element with proper show/close behavior
- **Focus management:** Trap focus inside modal when open
- **Keyboard navigation:** Enter/Space activate buttons, Escape closes modal
- **Screen reader announcements:** Dynamic content updates via aria-describedby

### Performance Optimizations

- **Debounced location search:** (in SearchFormCard) 300ms delay before API calls
- **Batch driver stats fetch:** Single Promise.all() for all completed rides counts
- **Memoized parameter builder:** `useCallback()` prevents unnecessary recalculations
- **Conditional rendering:** Filter modal only renders when `isOpen=true`
- **Efficient filtering:** Client-side filter application avoids redundant API calls
- **Sorting optimization:** Pre-computed match priority map for fast comparisons
- **SessionStorage caching:** Search params persist across page reloads

---

## 6. Related Files

- `/frontend/src/pages/SearchRides/SearchRidesPage.tsx` - Main page component
- `/frontend/src/pages/SearchRides/SearchRidesPage.test.tsx` - Page tests (17 tests)
- `/frontend/src/components/SearchRideComponents/RideCard.tsx` - Ride result card
- `/frontend/src/components/SearchRideComponents/RideCard.test.tsx` - Card tests
- `/frontend/src/components/SearchRideComponents/FilterBar.tsx` - Filter summary bar
- `/frontend/src/components/SearchRideComponents/FilterBar.test.tsx` - Bar tests
- `/frontend/src/components/SearchRideComponents/FilterModal.tsx` - Filter dialog
- `/frontend/src/components/SearchRideComponents/FilterModal.test.tsx` - Modal tests
- `/frontend/src/components/SearchRideComponents/SearchFormCard.tsx` - Search form display
- `/frontend/src/components/SearchRideComponents/SearchFormCard.test.tsx` - Form tests
- `/frontend/src/lib/rides.ts` - searchRides service function
- `/frontend/src/lib/rides.test.ts` - Service unit tests
- `/frontend/src/context/SearchContext.tsx` - Search state management
- `/frontend/src/lib/database.types.ts` - TypeScript interfaces (RideSearchParams, RideSearchResult)