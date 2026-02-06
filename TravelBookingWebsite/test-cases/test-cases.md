# PHPTravels Advanced Test Cases

**Website URL:** https://phptravels.net/  
**Reference Functional Doc:** `/Users/romel/Documents/GitHub/Test-Websites-with-functional-description/TravelBookingWebsite/PHPTravels.md`  
**Application Type:** PHP-based travel booking platform (B2C/B2B style demo)  
**Test Suite Version:** 2.0 (Advanced & Challenging + Complex System-Level Suite)  
**Execution Context:** Public demo environment + Playwright-based surface verification

---

## Table of Contents
1. [Authentication, Login & Recovery](#1-authentication-login--recovery)
2. [Registration & Onboarding](#2-registration--onboarding)
3. [Global Navigation, Language & Currency](#3-global-navigation-language--currency)
4. [Home Search Tabs](#4-home-search-tabs)
5. [Stays Search & Listing](#5-stays-search--listing)
6. [Stay Details & Booking Surface](#6-stay-details--booking-surface)
7. [Flights Search & Results](#7-flights-search--results)
8. [Flight Booking Data Collection](#8-flight-booking-data-collection)
9. [Tours Search & Listing](#9-tours-search--listing)
10. [Tour Details & Booking Surface](#10-tour-details--booking-surface)
11. [Cars Module](#11-cars-module)
12. [Visa Module](#12-visa-module)
13. [User Dashboard & Profile Controls](#13-user-dashboard--profile-controls)
14. [Booking Management](#14-booking-management)
15. [Payment Processing](#15-payment-processing)
16. [Offers, Blog, Reviews & Content Pages](#16-offers-blog-reviews--content-pages)
17. [Security & Data Integrity](#17-security--data-integrity)
18. [Concurrency & Resilience](#18-concurrency--resilience)
19. [Performance & Reliability](#19-performance--reliability)
20. [Complex System-Level Test Cases](#20-complex-system-level-test-cases)
21. [Playwright-Observed Route Health Regressions](#21-playwright-observed-route-health-regressions)

---

## Test Data & Accounts

| Item | Value |
|------|-------|
| Customer test account | Create via `/signup` per test run (unique email alias). |
| Admin test account | Obtain from demo access process (`phptravels.com/demo`) when required. |
| Primary browser context | Clean session profile (no cached auth state). |
| Secondary browser context | Separate session for concurrency/role overlap checks. |
| Sample travel dates | +7 to +14 days from execution date to avoid past-date constraints. |

---

## 1. Authentication, Login & Recovery

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-AUTH-001 | Login page control integrity | None | 1. Open `/login`.<br>2. Verify Email, Password, Remember Me, Forgot Password, Sign In controls. | All expected controls are visible and interactive. | High |
| PHT-AUTH-002 | Invalid credential rejection | None | 1. Enter unregistered email + random password.<br>2. Submit Sign In. | Login is denied with visible error feedback; user remains unauthenticated. | High |
| PHT-AUTH-003 | Password visibility toggle behavior | None | 1. Enter password in login form.<br>2. Toggle visibility icon twice. | Password display toggles predictably between masked/unmasked state. | Medium |
| PHT-AUTH-004 | Remember Me state behavior | Valid account exists | 1. Login with Remember Me checked.<br>2. Close and reopen browser session.<br>3. Revisit protected route. | Session persistence follows configured policy without exposing other users' sessions. | Medium |
| PHT-AUTH-005 | Forgot-password page navigation | None | 1. From login page click Forgot Password.<br>2. Confirm reset page loads and back-navigation links work. | User reaches `/forgot-password`; can navigate back to login/signup safely. | High |
| PHT-AUTH-006 | Forgot-password email field validation | None | 1. Submit reset form with empty email.<br>2. Submit with invalid email syntax. | Validation prevents malformed reset requests and returns clear feedback. | High |
| PHT-AUTH-007 | Signup-to-login handoff | New unique email available | 1. Open `/signup`.<br>2. Use footer/login links to switch forms.<br>3. Return to signup and back again. | Auth form transitions preserve page stability and expected routing. | Medium |
| PHT-AUTH-008 | Protected route access after logout | Logged-in user session | 1. Logout from user menu.<br>2. Open dashboard/bookings URL directly. | User is redirected to login; protected data is not exposed post-logout. | High |

---

## 2. Registration & Onboarding

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-REG-001 | Signup form field completeness | None | 1. Open `/signup`.<br>2. Verify first/last name, email, password, confirm password, security check, terms checkbox. | Required registration controls are present with proper labels. | High |
| PHT-REG-002 | Required-field enforcement | None | 1. Submit empty signup form. | Field-level validation prevents submission. | High |
| PHT-REG-003 | Password mismatch validation | None | 1. Enter different password/confirm values.<br>2. Submit form. | Registration blocked with mismatch error. | High |
| PHT-REG-004 | Terms-and-conditions gating | None | 1. Fill all fields validly but leave terms unchecked.<br>2. Submit form. | Registration blocked until terms are accepted. | High |
| PHT-REG-005 | Security question validation | None | 1. Provide invalid security-answer value.<br>2. Submit form. | Security check rejects invalid value and prevents account creation. | High |
| PHT-REG-006 | Duplicate email registration guard | Existing account email available | 1. Attempt signup with existing email. | System rejects duplicate account creation attempt. | High |
| PHT-REG-007 | Successful account creation path | New unique email available | 1. Complete form with valid data and correct security check.<br>2. Submit Create Account. | Account is created and user is routed to expected post-signup path (login or dashboard). | High |
| PHT-REG-008 | Pre-populated validation artifact regression check | None | 1. Open `/signup` on fresh load.<br>2. Observe whether any validation errors appear before input. | No misleading validation errors should be shown before user interaction. | High |

---

## 3. Global Navigation, Language & Currency

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-NAV-001 | Top-nav route consistency | None | 1. Open home.<br>2. Navigate via Services/Company/Blogs/Login entries.<br>3. Use back/forward browser controls. | Route transitions are deterministic and navigation state remains stable. | High |
| PHT-NAV-002 | Services menu integrity | None | 1. Open Services dropdown.<br>2. Validate links for Visa/Tours/Cars/Flights/Stays. | All service links render and point to intended modules. | High |
| PHT-NAV-003 | Language dropdown availability | None | 1. Open language selector.<br>2. Verify multiple locale options are listed. | Language selector is interactive and options are visible. | Medium |
| PHT-NAV-004 | Currency switch propagation | None | 1. Switch currency from default (e.g., USD to GBP/EUR).<br>2. Revisit listing cards and headers. | Currency selection persists in header and pricing surfaces update accordingly. | High |
| PHT-NAV-005 | Login and signup entry points from all major pages | None | 1. Open home, listings, blog page.<br>2. Use header auth controls. | Auth entry links are consistently available across pages. | Medium |
| PHT-NAV-006 | Footer legal/support link health | None | 1. Open multiple footer links (privacy, terms, refund, contact). | Links resolve to valid informational pages without broken routing. | Medium |

---

## 4. Home Search Tabs

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-HOME-001 | Tab-switch rendering integrity | None | 1. On home, switch between Visa/Tours/Cars/Flights/Stays tabs. | Active tab changes content panel correctly without visual overlap. | High |
| PHT-HOME-002 | Visa tab control validation | None | 1. Open Visa tab.<br>2. Validate From Country, To Country, Date, Visa Type, Processing Speed, Travelers controls. | Visa search controls render fully and are selectable. | High |
| PHT-HOME-003 | Flights tab control validation | None | 1. Open Flights tab.<br>2. Validate departure/arrival, date, class, passenger controls. | Flight search controls render and accept input. | High |
| PHT-HOME-004 | Stays tab control validation | None | 1. Open Stays tab.<br>2. Validate destination, dates, guests/rooms controls. | Stay search controls render and accept input. | High |
| PHT-HOME-005 | Tours tab control validation | None | 1. Open Tours tab.<br>2. Validate destination, date, traveler controls. | Tour search controls render and accept input. | Medium |
| PHT-HOME-006 | Cars tab control validation | None | 1. Open Cars tab.<br>2. Validate pickup/dropoff/date/time or equivalent controls. | Car search controls render and can be populated. | Medium |

---

## 5. Stays Search & Listing

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-STAY-001 | Stays route availability | None | 1. Open `/stays`. | Stays page loads successfully with search/filter surface. | High |
| PHT-STAY-002 | Stays search form submit behavior | None | 1. Populate stay search criteria.<br>2. Execute search. | Search executes and route/query reflects selected criteria. | High |
| PHT-STAY-003 | Listing cards data integrity | Search results available | 1. Inspect hotel cards.<br>2. Validate name, location, price, rating, CTA presence. | Cards display consistent, non-null travel inventory metadata. | High |
| PHT-STAY-004 | Sort controls behavior | Results available | 1. Change sort order (price/rating/name).<br>2. Verify order changes. | Sort operation reorders list deterministically. | Medium |
| PHT-STAY-005 | Filter controls behavior | Results available | 1. Apply room-type or rating filter.<br>2. Clear filters. | Result count and set update according to selected filters. | Medium |
| PHT-STAY-006 | Empty-result presentation | Search with unlikely criteria | 1. Search intentionally rare combination.<br>2. Inspect UI state. | User-friendly empty-state message appears with recovery actions. | Medium |
| PHT-STAY-007 | Pagination/state continuity | Multi-page result set available | 1. Move to next page of results.<br>2. Return to previous page. | Pagination preserves filter/sort context and displays stable counts. | Medium |

---

## 6. Stay Details & Booking Surface

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-STAYD-001 | Stay details page load health | Valid stay details URL | 1. Open stay details route from listing/home card. | Details page loads with gallery, description, and booking pane. | High |
| PHT-STAYD-002 | Modify-search widget behavior on stay detail | Stay detail page loaded | 1. Change check-in/out and guests.<br>2. Click Update. | Availability refreshes with updated search context. | High |
| PHT-STAYD-003 | Room filter and sort controls | Rooms available | 1. Apply room type filter and sort.<br>2. Reset controls. | Room list updates correctly and reset restores default set. | Medium |
| PHT-STAYD-004 | Room selection and total calculation | Rooms available | 1. Select one or more rooms.<br>2. Validate total price computation. | Total reflects selected room rates and nights accurately. | High |
| PHT-STAYD-005 | Continue-booking transition | Rooms selected | 1. Click Continue Booking. | User is routed to booking/passenger/payment flow with preserved selection. | High |
| PHT-STAYD-006 | Policy and map content integrity | Detail page loaded | 1. Inspect cancellation/privacy sections and map block. | Policy/map content is present and non-broken. | Medium |
| PHT-STAYD-007 | Error-state fallback resilience | Trigger room-load failure scenario | 1. Simulate stale/invalid date context.<br>2. Observe error handling. | Error state is explicit, recoverable (e.g., back-to-search), and non-crashing. | High |

---

## 7. Flights Search & Results

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-FLT-001 | Flights route availability | None | 1. Open `/flights`. | Flights page loads with search controls and filter sidebar. | High |
| PHT-FLT-002 | Airport autocomplete behavior | None | 1. Type in departure/arrival fields.<br>2. Observe suggestion behavior. | Valid airport suggestions appear; no dead autocomplete state for valid inputs. | High |
| PHT-FLT-003 | Flight type and cabin-class selectors | None | 1. Toggle one-way/round-trip and cabin class options. | Selector state updates and influences search query. | Medium |
| PHT-FLT-004 | Passenger selector constraints | None | 1. Change adult/child/infant counts including boundaries. | Passenger constraints are enforced (no invalid negative/overflow states). | Medium |
| PHT-FLT-005 | Filter panel behavior (price/stops/airline/time) | Flight results available | 1. Apply filters one by one.<br>2. Clear filters. | Results adapt to each filter and return to baseline after clear. | High |
| PHT-FLT-006 | Sort behavior in results view | Results available | 1. Switch among price/duration/departure sort modes. | Result ordering changes consistently by selected sort criterion. | Medium |
| PHT-FLT-007 | No-flight-found state handling | No-match search criteria | 1. Search impossible route/date combination. | "No flights found" state is shown with guidance to adjust filters/search. | High |

---

## 8. Flight Booking Data Collection

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-FLTB-001 | Flight result to selection handoff | Results available | 1. Select a flight option from results. | Selected itinerary details persist into booking stage. | High |
| PHT-FLTB-002 | Passenger detail required validation | Flight booking form reached | 1. Submit without required traveler fields. | Missing traveler data blocks progression with specific errors. | High |
| PHT-FLTB-003 | Passport/date field format validation | Booking form reached | 1. Enter malformed passport/date values.<br>2. Submit. | Format validation catches invalid inputs before payment. | High |
| PHT-FLTB-004 | Multi-passenger data coherence | Booking for >1 traveler | 1. Enter mixed traveler data.<br>2. Validate each traveler block linkage. | Each traveler's data is isolated and retained correctly. | Medium |
| PHT-FLTB-005 | Fare breakdown consistency | Booking form reached | 1. Compare quoted fare from search vs booking breakdown. | Taxes/fees/total align with selected flight and passenger count. | High |
| PHT-FLTB-006 | Auth-gated booking continuation | Unauthenticated user | 1. Attempt to continue from booking step. | User is prompted to authenticate without losing chosen flight context. | High |

---

## 9. Tours Search & Listing

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-TOUR-001 | Tours route availability | None | 1. Open `/tours`. | Tours route loads successfully with search controls. | High |
| PHT-TOUR-002 | Tour search criteria submission | None | 1. Set destination/date/traveler values.<br>2. Execute search. | Search request executes and returns scoped tour list/empty state. | High |
| PHT-TOUR-003 | Duration filter behavior | Results available | 1. Apply duration filters (short/medium/long). | Results are constrained by duration selection. | Medium |
| PHT-TOUR-004 | Destination filter behavior | Results available | 1. Filter by destination.<br>2. Reset filter. | Destination filter updates results and resets cleanly. | Medium |
| PHT-TOUR-005 | Tour card integrity | Results available | 1. Inspect card metadata (title, location, pricing/status, CTA). | Tour cards render complete and non-corrupted metadata. | Medium |
| PHT-TOUR-006 | Sort controls on tours results | Results available | 1. Toggle sort options (price/popularity/rating as available). | Sort order changes consistently. | Medium |
| PHT-TOUR-007 | Empty-state behavior | Search no-match criteria | 1. Trigger no-match tour search. | Clear empty-state messaging with path to modify criteria. | Medium |

---

## 10. Tour Details & Booking Surface

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-TOURD-001 | Tour detail page load health | Valid tour details URL | 1. Open tour detail from listing/home. | Tour detail page loads with itinerary/details and booking controls. | High |
| PHT-TOURD-002 | Itinerary/content section completeness | Tour detail page loaded | 1. Validate key sections: overview/description/include-exclude/policy. | Essential tour content sections are present and readable. | High |
| PHT-TOURD-003 | Departure date selection behavior | Booking section available | 1. Select alternate departure date (if available). | Price/availability context updates for selected departure date. | Medium |
| PHT-TOURD-004 | Traveler count and pricing coherence | Booking section available | 1. Adjust adult/child counts.<br>2. Observe total changes. | Booking totals update correctly with traveler count changes. | High |
| PHT-TOURD-005 | Book-now handoff | Tour detail loaded | 1. Click Book Now. | User transitions to traveler/payment stage with preserved tour context. | High |
| PHT-TOURD-006 | Detail page resilience under JS/component failures | None | 1. Open detail route with browser console/network monitoring.<br>2. Observe render completeness. | UI degrades gracefully; critical booking controls are not silently missing. | High |
| PHT-TOURD-007 | Back-to-list state integrity | Tour detail loaded from filtered list | 1. Return to tours list using browser/back link. | Original list/search context is preserved where expected. | Medium |

---

## 11. Cars Module

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-CAR-001 | Cars service-link health from Services menu | None | 1. Open Services menu.<br>2. Click Cars Booking link. | Cars module route loads successfully. | High |
| PHT-CAR-002 | Cars route direct-access health | None | 1. Open `/cars` directly. | Route responds successfully (no 4xx/5xx hard failure). | High |
| PHT-CAR-003 | Cars search controls rendering | Cars module available | 1. Verify pickup/dropoff/date/time/driver-age fields. | Core car search controls are present and interactive. | High |
| PHT-CAR-004 | Cars listing card integrity | Car results available | 1. Inspect vehicle cards for model/features/pricing/CTA. | Card metadata is complete and actionable. | Medium |
| PHT-CAR-005 | Car filter/sort behavior | Car results available | 1. Apply type/transmission/fuel/price filters.<br>2. Sort by price. | Results respond correctly to filters/sort and remain consistent. | Medium |
| PHT-CAR-006 | Car booking transition | Car selected | 1. Click Book Now on a car result. | User enters car-booking flow with selected vehicle details retained. | High |

---

## 12. Visa Module

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-VISA-001 | Visa service-link health from Services menu | None | 1. Open Services menu.<br>2. Click Visa Booking link. | Visa module route loads successfully. | High |
| PHT-VISA-002 | Visa route direct-access health | None | 1. Open `/visa` directly. | Route responds successfully (no 4xx/5xx hard failure). | High |
| PHT-VISA-003 | Visa tab form completeness on home | None | 1. Open home Visa tab.<br>2. Validate all controls. | Form includes country pair, date, visa type, speed, traveler count, action button. | Medium |
| PHT-VISA-004 | Visa requirement query execution | Valid visa criteria available | 1. Fill visa criteria.<br>2. Execute Check Visa. | System returns requirement summary or informative no-result state. | High |
| PHT-VISA-005 | Visa document upload constraints | Visa application form available | 1. Upload invalid file type/oversized document. | Upload validation blocks unsupported file payloads. | Medium |
| PHT-VISA-006 | Visa status-tracking entry consistency | Authenticated visa applicant | 1. Open dashboard status area.<br>2. Locate visa request status. | Visa request appears with coherent status metadata and timestamps. | Medium |

---

## 13. User Dashboard & Profile Controls

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-DASH-001 | Dashboard route accessibility after login | Valid user credentials | 1. Login.<br>2. Open dashboard route. | Dashboard loads with user-specific context. | High |
| PHT-DASH-002 | My bookings overview card integrity | Logged-in user with booking data | 1. Inspect booking cards/table. | Reference IDs, dates, status, and action buttons are visible and coherent. | High |
| PHT-DASH-003 | Profile edit persistence | Logged-in user | 1. Edit profile details.<br>2. Save and reload page. | Profile changes persist and re-render correctly. | High |
| PHT-DASH-004 | Notification/settings update persistence | Logged-in user | 1. Change notification/language/currency prefs in settings.<br>2. Reload dashboard. | Settings persist according to account/session policy. | Medium |
| PHT-DASH-005 | Wishlist and review panel visibility | Logged-in user | 1. Open dashboard sections for wishlist/reviews. | Sections are accessible and tied to user account state. | Medium |
| PHT-DASH-006 | Logout control behavior from dashboard | Logged-in user | 1. Logout from dashboard/header.<br>2. Re-open dashboard URL directly. | Session is terminated and protected content is blocked. | High |

---

## 14. Booking Management

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-BOOK-001 | Booking detail drilldown integrity | Logged-in user with existing booking | 1. Open booking from dashboard list. | Full booking detail view loads with itinerary/traveler/payment metadata. | High |
| PHT-BOOK-002 | Booking status transition visibility | Existing booking with state transitions | 1. Observe status after lifecycle event (pending->confirmed/cancelled). | Status labels and timestamps update consistently across list and detail views. | High |
| PHT-BOOK-003 | Modify booking date/change request flow | Modifiable booking exists | 1. Initiate modify action.<br>2. Submit updated request. | Change request processed with explicit success/error outcome. | High |
| PHT-BOOK-004 | Cancel booking flow with policy disclosure | Cancellable booking exists | 1. Trigger cancel action.<br>2. Review refund/policy notice.<br>3. Confirm cancellation. | Cancellation requires explicit confirmation and displays refund rules clearly. | High |
| PHT-BOOK-005 | Booking document export behavior | Booking exists | 1. Download invoice/voucher/confirmation file. | Downloaded document matches selected booking and is readable. | Medium |
| PHT-BOOK-006 | Unauthorized booking ID access protection | Logged-in user A and booking of user B | 1. Tamper booking ID in URL/API call. | Access denied; user cannot view or mutate others' bookings. | High |

---

## 15. Payment Processing

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-PAY-001 | Payment summary integrity before charge | Booking checkout step reached | 1. Compare summary totals to prior quote (base/tax/fees/discount). | Final payable amount is mathematically and contextually correct. | High |
| PHT-PAY-002 | Card input validation | Payment form available | 1. Enter invalid card number/expiry/CVV formats.<br>2. Submit payment. | Invalid payment data is blocked with field-specific messages. | High |
| PHT-PAY-003 | Multi-method payment option visibility | Checkout available | 1. Inspect available payment methods (card/PayPal/bank/wallet if configured). | Enabled payment methods are visible and selectable. | Medium |
| PHT-PAY-004 | Failed payment retry behavior | Sandbox/negative payment condition available | 1. Trigger payment failure.<br>2. Retry with corrected method/details. | Failure is explicit; retry path works without duplicate order corruption. | High |
| PHT-PAY-005 | Successful payment confirmation artifacts | Successful payment scenario | 1. Complete payment.<br>2. Validate confirmation reference/email/invoice links. | Booking confirmation is generated once with stable reference ID. | High |
| PHT-PAY-006 | Idempotency under repeated submit click | Payment submit step reached | 1. Rapidly click pay/confirm button multiple times. | System prevents duplicate charges/duplicate booking records. | High |

---

## 16. Offers, Blog, Reviews & Content Pages

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-CONT-001 | Blog page content availability | None | 1. Open `/page/blog`. | Blog page renders structured content (not blank/no-content placeholder for active site). | Medium |
| PHT-CONT-002 | Offers/deals page content availability | None | 1. Open `/page/best-travel-deals` (or offers route). | Offers page renders usable promotional content and CTA links. | Medium |
| PHT-CONT-003 | Review/rating visibility on listing cards | Listing pages available | 1. Inspect ratings on stays/tours cards. | Aggregate ratings render consistently with score scale and count context. | Medium |
| PHT-CONT-004 | Detail-page review section rendering | Detail page available | 1. Open stay/tour detail.<br>2. Locate review list/filter controls. | Review module loads without JS/render errors. | Medium |
| PHT-CONT-005 | Auth-gated review submission behavior | Logged-in user with eligible booking | 1. Attempt review submission from dashboard/detail flow. | Only eligible users can submit reviews; form validation is enforced. | Medium |

---

## 17. Security & Data Integrity

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-SEC-001 | Session invalidation after logout | Logged-in session | 1. Logout.<br>2. Use cached protected URLs. | Protected routes reject stale session and redirect to login. | High |
| PHT-SEC-002 | CSRF protection on state-changing forms | Authenticated session | 1. Replay stale form submission token after re-auth/logout cycle. | Stale or missing CSRF token submissions are rejected. | High |
| PHT-SEC-003 | Input sanitization on profile/booking special-request fields | Editable text fields available | 1. Submit script-like payloads in text fields. | Payloads are sanitized/escaped and never execute in rendered pages. | High |
| PHT-SEC-004 | File upload type validation in visa flow | Visa upload endpoint available | 1. Upload prohibited mime/extensions. | Upload is rejected server-side with safe error response. | High |
| PHT-SEC-005 | Query parameter tampering on pricing-sensitive routes | Search/booking routes with query params | 1. Alter passenger/price parameters in URL.<br>2. Reload checkout. | Server recomputes authoritative pricing; tampering does not alter payable amount silently. | High |
| PHT-SEC-006 | Access control on dashboard/bookings endpoints | Two user accounts available | 1. Attempt cross-account resource access via URL tampering. | Access denied for unauthorized resources. | High |

---

## 18. Concurrency & Resilience

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-CONC-001 | Concurrent booking attempt for same inventory | Two sessions, same inventory item | 1. Start checkout in Session A and B.<br>2. Confirm both near-simultaneously. | Inventory and booking outcomes remain consistent; oversell prevented or clearly handled. | High |
| PHT-CONC-002 | Stale checkout resubmission after inventory change | Session A keeps stale checkout page | 1. Session B modifies or consumes inventory.<br>2. Session A submits stale checkout. | System revalidates inventory and blocks stale checkout if no longer valid. | High |
| PHT-CONC-003 | Mid-flow network interruption recovery | Browser throttling/offline simulation | 1. Drop network during checkout submit.<br>2. Restore connection and retry. | User sees recoverable error and can continue without data corruption. | Medium |
| PHT-CONC-004 | Multi-tab auth coherence | Logged-in user with two tabs | 1. Logout from tab A.<br>2. Attempt protected action in tab B. | Tab B receives auth invalidation and cannot mutate protected data. | High |
| PHT-CONC-005 | Long-running session timeout behavior | Idle session | 1. Keep session idle beyond timeout.<br>2. Resume checkout action. | Session timeout is handled safely with re-auth prompt and no partial commits. | Medium |

---

## 19. Performance & Reliability

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-PERF-001 | Home page interaction responsiveness | None | 1. Load home page.<br>2. Switch tabs and open menus repeatedly. | UI remains responsive; no blocking lag under normal demo load. | Medium |
| PHT-PERF-002 | Search route response baseline (stays/flights/tours) | None | 1. Trigger one search in each module.<br>2. Record response times. | Response times remain within agreed baseline for demo environment. | Medium |
| PHT-PERF-003 | Filter interaction latency on flight results | Flight results route available | 1. Expand/collapse and apply multiple filters rapidly. | Filter UI updates are smooth and do not freeze/duplicate state. | Medium |
| PHT-PERF-004 | Error page fallback stability | Trigger known failing routes | 1. Open failing routes (`/cars`, `/visa`) and recover to home. | App remains navigable after route errors; no persistent crash state. | High |
| PHT-PERF-005 | Repeated route transitions memory/state drift check | None | 1. Loop across home/login/stays/flights/tours/blog pages. | No progressive UI degradation or stuck interactive components. | Medium |

---

## 20. Complex System-Level Test Cases

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-CPLX-001 | End-to-end stay booking with currency switch mid-flow | Searchable stay inventory available | 1. Search stays.<br>2. Open detail and begin booking.<br>3. Change currency before payment.<br>4. Validate totals and complete checkout. | Currency conversion remains coherent across booking and payment without total mismatch. | High |
| PHT-CPLX-002 | End-to-end flight booking with failed then successful payment | Flight route with selectable itinerary | 1. Select flight and fill passengers.<br>2. Force payment failure.<br>3. Retry with valid method. | Exactly one successful booking is created with auditable failure trail. | High |
| PHT-CPLX-003 | Tour booking with traveler mix and policy validation | Tour inventory available | 1. Select tour/date.<br>2. Add mixed adult/child travelers.<br>3. Validate price and policy disclosures.<br>4. Continue to payment. | Traveler counts, pricing, and policy texts remain consistent end-to-end. | High |
| PHT-CPLX-004 | Booking cancellation and refund computation consistency | Completed paid booking available | 1. Cancel booking within policy window.<br>2. Inspect computed refund.<br>3. Verify booking status and payment ledger update. | Refund amount and final status are consistent across booking and financial records. | High |
| PHT-CPLX-005 | Modify booking after partial payment authorization | Booking with modifiable itinerary exists | 1. Start modification after initial auth/hold.<br>2. Change date/price-affecting options.<br>3. Confirm reprice and settlement. | Repricing delta is correct and prior authorization is handled safely. | High |
| PHT-CPLX-006 | Concurrent checkout race on same stay room | Two sessions on same room | 1. Both sessions pick same room and proceed.<br>2. Confirm both quickly. | System resolves race deterministically; only valid inventory commitments succeed. | High |
| PHT-CPLX-007 | Stale search context replay | Session keeps old search page | 1. Let rates change or simulate via refresh of source data.<br>2. Submit stale selection. | Backend revalidates price/inventory and blocks stale stale-context commits. | High |
| PHT-CPLX-008 | Multi-module cart-like continuity (stay then flight) | Multi-product flow enabled | 1. Start stay booking.<br>2. Add/select flight module flow.<br>3. Validate combined summary behavior. | Multi-product context remains coherent and totals are reproducible. | Medium |
| PHT-CPLX-009 | Dashboard consistency after multiple booking events | User with new bookings/cancellations | 1. Create/modify/cancel bookings.<br>2. Refresh dashboard/bookings list repeatedly. | Dashboard and detail views remain synchronized with latest lifecycle state. | High |
| PHT-CPLX-010 | Locale switch during authenticated booking management | Logged-in user | 1. Open booking detail.<br>2. Switch language.<br>3. Re-check critical booking values. | Locale change affects labels only; core booking values remain unchanged. | Medium |
| PHT-CPLX-011 | Route hard-failure containment | Known failing routes present | 1. Open `/cars` and `/visa`.<br>2. Navigate back to stable modules. | Hard failures are isolated; remaining app surfaces continue functioning. | High |
| PHT-CPLX-012 | Stay detail room-loader failure recovery | Stay detail with room-load error state | 1. Open problematic stay detail.<br>2. Attempt retry/back-to-search paths.<br>3. Re-run with changed criteria. | Recovery paths allow user to continue booking search without dead-end state. | High |
| PHT-CPLX-013 | Tour detail JS-error resilience | Tour detail route with component errors | 1. Open tour detail while collecting console/network errors.<br>2. Attempt booking CTA path. | Critical booking paths remain available or fail with explicit fallback messaging. | High |
| PHT-CPLX-014 | Security + performance combined stress | Authenticated user and filter-heavy route | 1. Apply rapid filter changes while reloading protected actions.<br>2. Attempt stale form submission. | Security guards remain enforced under interaction load without state leakage. | High |
| PHT-CPLX-015 | Post-payment evidence consistency | Completed booking and payment | 1. Capture confirmation page reference.<br>2. Match against dashboard booking and downloaded invoice. | Reference IDs and totals match across all artifacts exactly once. | High |

---

## 21. Playwright-Observed Route Health Regressions

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| PHT-OBS-001 | `/cars` route availability regression | None | 1. Navigate to `https://phptravels.net/cars`. | Route should return successful page response; no HTTP hard failure. | High |
| PHT-OBS-002 | `/visa` route availability regression | None | 1. Navigate to `https://phptravels.net/visa`. | Route should return successful page response; no HTTP hard failure. | High |
| PHT-OBS-003 | Stay detail room data render regression | None | 1. Open known stay detail route.<br>2. Verify rooms list populates (no persistent loading/error shell). | Room inventory loads and booking panel is usable. | High |
| PHT-OBS-004 | Tour detail content render regression | None | 1. Open known tour detail route.<br>2. Validate itinerary/content and booking controls. | Detail content and booking controls render completely. | High |
| PHT-OBS-005 | Signup default validation-state regression | None | 1. Open `/signup` fresh.<br>2. Observe pre-input validation state. | No error text (e.g., password mismatch) appears before user interaction. | High |
| PHT-OBS-006 | Blog content completeness regression | None | 1. Open `/page/blog`. | Page should include actual blog entries/content (not no-content placeholder when content is expected). | Medium |
| PHT-OBS-007 | Offers/deals content completeness regression | None | 1. Open `/page/best-travel-deals`. | Offers page should include active promotional content/cards and actionable CTAs. | Medium |

---

## Notes for Execution

1. This suite is intentionally challenging and includes route-health regressions observed through Playwright verification on February 6, 2026.
2. External demo behavior can vary by seeded data and supplier availability; always attach run evidence (URL, timestamp, screenshot, and console/network logs) to each failed case.
3. For payment, cancellation, and refund scenarios, execute in sandbox/test mode only.
