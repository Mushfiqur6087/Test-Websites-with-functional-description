# PHPTravels Functional Traceability Matrix

## Scope
- Functional descriptions analyzed:
  - `/Users/romel/Documents/GitHub/Test-Websites-with-functional-description/TravelBookingWebsite/PHPTravels.md`
  - `/Users/romel/Documents/GitHub/Test-Websites-with-functional-description/TravelBookingWebsite/PHPTravels.json`
- Test suite mapped:
  - `/Users/romel/Documents/GitHub/Test-Websites-with-functional-description/TravelBookingWebsite/test-cases/test-cases.md` (142 test cases)
  - Baseline capability mapping in this matrix targets the 21 documented functional capabilities; `PHT-CPLX-*` and `PHT-OBS-*` cases provide advanced and regression-focused coverage beyond baseline.

## Coverage Rules
- `Full`: Direct test coverage exists and checks expected behavior.
- `Partial`: Indirect/shallow checks exist, but core capability behavior is not fully verified.
- `Gap`: No meaningful test coverage exists.
- Weighted score formula: `Full = 1`, `Partial = 0.5`, `Gap = 0`.

## Capability Matrix

| ID | Functional Capability | Role(s) | Mapped Test Cases | Status | Notes |
|---|---|---|---|---|---|
| F01 | Home page navigation and search-tab framework | Guest | PHT-NAV-001, PHT-HOME-001, PHT-HOME-002, PHT-HOME-003, PHT-HOME-004, PHT-HOME-005, PHT-HOME-006 | Full | Top-level entry experience and search-tab surface are directly covered. |
| F02 | User registration (required fields, validation, onboarding) | Guest | PHT-REG-001, PHT-REG-002, PHT-REG-003, PHT-REG-004, PHT-REG-005, PHT-REG-006, PHT-REG-007, PHT-REG-008 | Full | Signup flow and validations are comprehensively covered. |
| F03 | User login and session behavior | Guest, Customer | PHT-AUTH-001, PHT-AUTH-002, PHT-AUTH-003, PHT-AUTH-004, PHT-AUTH-008, PHT-DASH-006 | Full | Login, session persistence, and logout protection are covered. |
| F04 | Forgot password and recovery entry points | Guest | PHT-AUTH-005, PHT-AUTH-006 | Full | Recovery path and validation are covered. |
| F05 | Hotels/stays search and listing | Guest, Customer | PHT-STAY-001, PHT-STAY-002, PHT-STAY-003, PHT-STAY-004, PHT-STAY-005, PHT-STAY-006, PHT-STAY-007 | Full | Search, sort/filter, and list behavior are covered. |
| F06 | Hotel/stay detail and booking handoff | Guest, Customer | PHT-STAYD-001, PHT-STAYD-002, PHT-STAYD-003, PHT-STAYD-004, PHT-STAYD-005, PHT-STAYD-006, PHT-STAYD-007, PHT-OBS-003 | Full | Detail rendering and booking transition are covered, including observed failure regression. |
| F07 | Flights search and listing | Guest, Customer | PHT-FLT-001, PHT-FLT-002, PHT-FLT-003, PHT-FLT-004, PHT-FLT-005, PHT-FLT-006, PHT-FLT-007 | Full | Flight search/result/filter states are covered. |
| F08 | Flight booking and traveler data capture | Customer | PHT-FLTB-001, PHT-FLTB-002, PHT-FLTB-003, PHT-FLTB-004, PHT-FLTB-005, PHT-FLTB-006 | Full | Traveler validation and booking continuation are covered. |
| F09 | Tours search and listing | Guest, Customer | PHT-TOUR-001, PHT-TOUR-002, PHT-TOUR-003, PHT-TOUR-004, PHT-TOUR-005, PHT-TOUR-006, PHT-TOUR-007 | Full | Tours search/filter/sort and result handling are covered. |
| F10 | Tour detail and booking handoff | Guest, Customer | PHT-TOURD-001, PHT-TOURD-002, PHT-TOURD-003, PHT-TOURD-004, PHT-TOURD-005, PHT-TOURD-006, PHT-TOURD-007, PHT-OBS-004 | Full | Detail page completeness and booking flow are covered. |
| F11 | Cars search, listing, and booking | Guest, Customer | PHT-CAR-001, PHT-CAR-002, PHT-CAR-003, PHT-CAR-004, PHT-CAR-005, PHT-CAR-006, PHT-OBS-001 | Full | Cars module behavior and current route-health regression are covered. |
| F12 | Visa services search/application/status | Guest, Customer | PHT-VISA-001, PHT-VISA-002, PHT-VISA-003, PHT-VISA-004, PHT-VISA-005, PHT-VISA-006, PHT-OBS-002 | Full | Visa module behavior and route-health regression are covered. |
| F13 | User dashboard and profile/settings | Customer | PHT-DASH-001, PHT-DASH-002, PHT-DASH-003, PHT-DASH-004, PHT-DASH-005, PHT-DASH-006 | Full | Dashboard, settings persistence, and session termination are covered. |
| F14 | Booking management (view/modify/cancel/refund context) | Customer | PHT-BOOK-001, PHT-BOOK-002, PHT-BOOK-003, PHT-BOOK-004, PHT-BOOK-005, PHT-BOOK-006 | Full | Booking lifecycle and authorization boundaries are covered. |
| F15 | Payment processing and confirmation | Customer | PHT-PAY-001, PHT-PAY-002, PHT-PAY-003, PHT-PAY-004, PHT-PAY-005, PHT-PAY-006 | Full | Payment validation, retry behavior, and idempotency are covered. |
| F16 | Currency and language selectors | Guest, Customer | PHT-NAV-003, PHT-NAV-004, PHT-CPLX-001, PHT-CPLX-010 | Full | Locale/currency controls and their booking-context impact are covered. |
| F17 | Search and filter framework across modules | Guest, Customer | PHT-STAY-004, PHT-STAY-005, PHT-FLT-005, PHT-TOUR-003, PHT-TOUR-004, PHT-PERF-003 | Full | Filter/sort mechanics are covered across major modules. |
| F18 | Reviews/ratings and content sections | Guest, Customer | PHT-CONT-003, PHT-CONT-004, PHT-CONT-005 | Full | Ratings display and review interaction paths are covered. |
| F19 | Offers/deals and blog informational content | Guest | PHT-CONT-001, PHT-CONT-002, PHT-OBS-006, PHT-OBS-007 | Full | Content-page integrity and known no-content regressions are covered. |
| F20 | Logout and protected route behavior | Customer | PHT-AUTH-008, PHT-DASH-006, PHT-SEC-001, PHT-CONC-004 | Full | Logout state invalidation is covered from multiple entry points. |
| F21 | Security/resilience/performance across booking system | Guest, Customer, Admin | PHT-SEC-001, PHT-SEC-002, PHT-SEC-003, PHT-SEC-004, PHT-SEC-005, PHT-SEC-006, PHT-CONC-001, PHT-CONC-002, PHT-CONC-003, PHT-CONC-005, PHT-PERF-001, PHT-PERF-002, PHT-PERF-004, PHT-PERF-005, PHT-CPLX-006, PHT-CPLX-007, PHT-CPLX-011, PHT-CPLX-012, PHT-CPLX-013, PHT-CPLX-014 | Full | Cross-cutting reliability, security, and resilience controls are covered. |

## Coverage Summary

### Overall (All Functionalities)

| Metric | Value |
|---|---|
| Total capabilities | 21 |
| Full | 21 |
| Partial | 0 |
| Gap | 0 |
| Full-only coverage | 100.0% |
| Any coverage (Full + Partial) | 100.0% |
| Weighted coverage | 100.0% |

### Guest-Relevant Functionalities

| Metric | Value |
|---|---|
| Total capabilities | 15 |
| Full | 15 |
| Partial | 0 |
| Gap | 0 |
| Full-only coverage | 100.0% |
| Any coverage (Full + Partial) | 100.0% |
| Weighted coverage | 100.0% |

### Authenticated-Customer Functionalities

| Metric | Value |
|---|---|
| Total capabilities | 13 |
| Full | 13 |
| Partial | 0 |
| Gap | 0 |
| Full-only coverage | 100.0% |
| Any coverage (Full + Partial) | 100.0% |
| Weighted coverage | 100.0% |

### Domain Breakdown (Weighted)

| Domain | Capabilities | Full | Partial | Gap | Weighted Coverage |
|---|---:|---:|---:|---:|---:|
| Access, Auth & Recovery | 4 | 4 | 0 | 0 | 100.0% |
| Search & Booking Modules | 8 | 8 | 0 | 0 | 100.0% |
| Customer Post-Booking Lifecycle | 3 | 3 | 0 | 0 | 100.0% |
| Localization & Content Surfaces | 3 | 3 | 0 | 0 | 100.0% |
| Security, Resilience & Performance | 3 | 3 | 0 | 0 | 100.0% |

## Execution Notes

- Matrix coverage reflects test-design completeness, not execution pass rate.
- Live Playwright verification on February 6, 2026 observed hard failures and render regressions on selected routes (`/cars`, `/visa`, and some detail/content surfaces); those are tracked explicitly under `PHT-OBS-*` and related `PHT-CPLX-*` cases.
