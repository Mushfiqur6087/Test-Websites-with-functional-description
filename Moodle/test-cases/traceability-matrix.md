# Moodle Functional Traceability Matrix

## Scope
- Functional descriptions analyzed:
  - `/Users/romel/Documents/GitHub/Test-Websites-with-functional-description/Moodle/STUDENT_FUNCTIONAL_DESCRIPTION.md`
  - `/Users/romel/Documents/GitHub/Test-Websites-with-functional-description/Moodle/TEACHER_FUNCTIONAL_DESCRIPTION.md`
- Test suite mapped:
  - `/Users/romel/Documents/GitHub/Test-Websites-with-functional-description/Moodle/test-cases/test-cases.md` (139 test cases)
  - Baseline capability mapping in this matrix targets the 40 documented functional capabilities; `MDL-CPLX-*` cases are advanced system-level scenarios beyond baseline capability scope.

## Coverage Rules
- `Full`: Direct test coverage exists and checks expected behavior.
- `Partial`: Indirect or shallow coverage exists, but core details are not fully verified.
- `Gap`: No meaningful test coverage exists.
- Weighted score formula: `Full = 1`, `Partial = 0.5`, `Gap = 0`.

## Capability Matrix

| ID | Functional Capability | Role(s) | Mapped Test Cases | Status | Notes |
|---|---|---|---|---|---|
| F01 | Login success + invalid + empty-field handling | Both | MDL-AUTH-001, MDL-AUTH-005, MDL-AUTH-006, MDL-AUTH-007 | Full | Core authentication flows covered. |
| F02 | Login auxiliaries: Lost password state + Cookies notice behavior | Both | MDL-AUTH-009, MDL-AUTH-010 | Full | Auxiliary login controls are now explicitly validated. |
| F03 | Guest access from login page | Both | MDL-AUTH-011 | Full | Guest entry and privilege boundaries are covered. |
| F04 | Session continuity + logout/deep-link protection + back navigation after logout | Both | MDL-AUTH-002, MDL-AUTH-003, MDL-AUTH-004, MDL-CONC-004 | Full | Session security lifecycle covered. |
| F05 | Dashboard Timeline filter/sort/search behavior | Both | MDL-DASH-003 | Full | Timeline behavior validated. |
| F06 | Dashboard Calendar filtering and month navigation consistency | Both | MDL-DASH-004, MDL-CAL-001, MDL-DASH-007 | Full | Calendar month navigation and course-filter specificity are now directly covered. |
| F07 | Notifications and messaging drawer availability | Both | MDL-DASH-005 | Full | Drawer open/close stability covered. |
| F08 | Dashboard personalization (edit mode/add block/reorder/reset/persistence) | Both | MDL-DASH-001, MDL-DASH-002, MDL-DASH-006 | Full | Core customization lifecycle covered. |
| F09 | My Courses card rendering and open-course navigation | Both | MDL-MYC-005 | Full | Card-to-course navigation and return-state behavior are directly covered. |
| F10 | My Courses filter/search/sort/view-switch controls | Both | MDL-MYC-001, MDL-MYC-002, MDL-MYC-003, MDL-MYC-004 | Full | My Courses control surface is now fully covered. |
| F11 | My Courses card actions (Star/Remove from view) | Both | MDL-MYC-006, MDL-MYC-007 | Full | Star/remove workflows and persistence are directly validated. |
| F12 | Student course restrictions (no Settings tab, no edit mode) | Student | MDL-RBAC-001, MDL-RBAC-003, MDL-RBAC-006 | Full | Student restrictions are strongly covered. |
| F13 | Teacher course management tabs/access (Settings, management surface) | Teacher | MDL-RBAC-004, MDL-RBAC-005 | Full | Teacher management access covered. |
| F14 | Course index deep-link synchronization with back/forward | Both | MDL-COURSE-001 | Full | Course Index sync behavior covered. |
| F15 | Course section collapse/expand behavior | Both | MDL-COURSE-002 | Full | Collapse/expand logic covered. |
| F16 | Activity/resource rendering integrity (icons, links, destinations) | Both | MDL-COURSE-003 | Full | Rendering checks across resource types covered. |
| F17 | Teacher edit-mode control visibility on course page | Teacher | MDL-COURSE-004 | Full | View vs edit-mode controls covered. |
| F18 | Activity chooser workflow (categories/search/favorites/Add) | Teacher | MDL-AUTHOR-001, MDL-AUTHOR-002, MDL-AUTHOR-003 | Full | Edit-mode gating and chooser behavior are now directly tested. |
| F19 | Assignment creation form details and save-action branching | Teacher | MDL-AUTHOR-004, MDL-AUTHOR-005, MDL-AUTHOR-006, MDL-AUTHOR-007 | Full | Assignment creation path, validation, and save branching are covered. |
| F20 | Assignment availability/cutoff/date-window validation | Teacher | MDL-ASGN-006, MDL-ASGN-007 | Full | Date boundary validation covered. |
| F21 | Course settings field-level behavior and persistence | Teacher | MDL-RBAC-005, MDL-AUTHOR-008 | Full | Course settings persistence and rollback safety are now covered. |
| F22 | Participants filtering system (conditions/clear/apply/alphabetic) | Both | MDL-PART-001, MDL-PART-002, MDL-PART-003 | Full | Filter behavior well covered. |
| F23 | Participants table content and profile link behavior | Both | MDL-PART-001, MDL-PART-002, MDL-PART-006 | Full | Table semantics and profile drilldown behavior are now directly asserted. |
| F24 | Teacher participant management (enrol users, role edits, row/bulk actions) | Teacher | MDL-PART-005, MDL-PART-007 | Full | Enrollment and role-management lifecycle is directly covered with rollback safety. |
| F25 | Student participants read-only enforcement | Student | MDL-RBAC-007, MDL-PART-004 | Full | Student privilege boundaries covered. |
| F26 | Student grades user report (visibility and ungraded states) | Student | MDL-GRADE-003, MDL-GRADE-004, MDL-GRADE-005 | Full | Student-grade visibility and boundaries covered. |
| F27 | Teacher grader report structure/search/filter/sort stability | Teacher | MDL-GRADE-001, MDL-GRADE-008 | Full | Grader report structure and interaction coverage present. |
| F28 | Grade update persistence/recalculation + teacher/student parity | Both | MDL-GRADE-002, MDL-GRADE-003 | Full | Recalculation + parity checks covered. |
| F29 | Grade validation and unsaved-edit handling | Teacher | MDL-GRADE-006, MDL-GRADE-007 | Full | Validation and state integrity covered. |
| F30 | Student assignment submission flow (add/edit/status transition) | Student | MDL-ASGN-002, MDL-ASGN-005 | Full | Submission lifecycle covered. |
| F31 | Teacher assignment management view (tabs + grading summary) | Teacher | MDL-ASGN-001 | Full | Primary teacher assignment surface covered. |
| F32 | Submissions queue controls + quick grading + advanced grading access | Teacher | MDL-ASGN-003, MDL-ASGN-004 | Full | Teacher grading queue coverage present. |
| F33 | Submission boundary/security (after cutoff + unauthorized grading URL) | Student | MDL-ASGN-007, MDL-ASGN-008 | Full | Boundary and authorization coverage present. |
| F34 | Feedback propagation to student-facing surfaces | Both | MDL-ASGN-010 | Full | Cross-view propagation covered. |
| F35 | Calendar event lifecycle + due-date consistency + timezone behavior | Both | MDL-CAL-001, MDL-CAL-002, MDL-CAL-003, MDL-CAL-004, MDL-CAL-005 | Full | Calendar/date behavior is broadly covered. |
| F36 | Profile page and profile edit form behavior | Both | MDL-PROF-001, MDL-PROF-002, MDL-PROF-003, MDL-PROF-004, MDL-PROF-005, MDL-PROF-006 | Full | Profile surfaces, edit flows, validation, and access control are covered. |
| F37 | Global navigation (top nav, user menu items, breadcrumbs) | Both | MDL-NAV-001, MDL-NAV-002, MDL-NAV-003, MDL-COURSE-003 | Full | Top-nav, user-menu, and breadcrumb journeys are now directly covered end-to-end. |
| F38 | File handling/input security (limits/types/extensions/XSS/file ACL) | Both | MDL-FILE-001, MDL-FILE-002, MDL-FILE-003, MDL-FILE-004, MDL-FILE-005, MDL-FILE-006 | Full | Strong file/security coverage. |
| F39 | Concurrency/recovery resilience (simultaneous edits, network loss, restart, multi-tab) | Both | MDL-CONC-001, MDL-CONC-002, MDL-CONC-003, MDL-CONC-004, MDL-CONC-005, MDL-CONC-006, MDL-CONC-007, MDL-AUTH-004 | Full | Concurrency/recovery areas strongly covered. |
| F40 | Performance baselines (dashboard/gradebook/assignment/edit-mode responsiveness) | Both | MDL-PERF-001, MDL-PERF-002, MDL-PERF-003, MDL-PERF-004 | Full | Performance smoke coverage exists. |

## Coverage Summary

### Overall (All Functionalities)

| Metric | Value |
|---|---|
| Total capabilities | 40 |
| Full | 40 |
| Partial | 0 |
| Gap | 0 |
| Full-only coverage | 100.0% |
| Any coverage (Full + Partial) | 100.0% |
| Weighted coverage | 100.0% |

### Student-Relevant Functionalities

| Metric | Value |
|---|---|
| Total capabilities | 29 |
| Full | 29 |
| Partial | 0 |
| Gap | 0 |
| Full-only coverage | 100.0% |
| Any coverage (Full + Partial) | 100.0% |
| Weighted coverage | 100.0% |

### Teacher-Relevant Functionalities

| Metric | Value |
|---|---|
| Total capabilities | 35 |
| Full | 35 |
| Partial | 0 |
| Gap | 0 |
| Full-only coverage | 100.0% |
| Any coverage (Full + Partial) | 100.0% |
| Weighted coverage | 100.0% |

### Domain Breakdown (Weighted)

| Domain | Capabilities | Full | Partial | Gap | Weighted Coverage |
|---|---:|---:|---:|---:|---:|
| Access & Session | 4 | 4 | 0 | 0 | 100.0% |
| Dashboard & My Courses | 7 | 7 | 0 | 0 | 100.0% |
| Course & Configuration | 10 | 10 | 0 | 0 | 100.0% |
| Participants + Grades + Assignments | 13 | 13 | 0 | 0 | 100.0% |
| Calendar + Profile + Navigation | 3 | 3 | 0 | 0 | 100.0% |
| Security + Resilience + Performance | 3 | 3 | 0 | 0 | 100.0% |

## Gap Closure Status
- All previously identified `Gap` capabilities (`F02`, `F03`, `F10`, `F11`, `F18`, `F19`, `F36`) are now covered.
- Current matrix has `0` gap rows.
- Remaining previously partial capabilities (`F06`, `F23`, `F24`, `F37`) are now also fully covered.

## Remaining Partial Coverage
- None.

## Next Enhancements (Optional)
1. Add explicit cross-browser execution notes (Chrome/Firefox/WebKit) for critical flows.
2. Add data-setup/teardown scripts for enrollment and profile mutation cases.
3. Add evidence templates (screenshots/log fields) for each high-priority case.
