# Moodle Advanced Test Cases

**Website URL:** http://localhost:8080  
**Application Type:** Moodle LMS (Teacher + Student flows)  
**Test Suite Version:** 2.4 (Advanced & Challenging + Complex System-Level Suite)  
**Execution Context:** Local Docker environment with seeded test data

---

## Table of Contents
1. [Authentication & Session Security](#1-authentication--session-security)
2. [Role-Based Access Control (RBAC)](#2-role-based-access-control-rbac)
3. [Dashboard & Personalization](#3-dashboard--personalization)
4. [Course Navigation & Content Integrity](#4-course-navigation--content-integrity)
5. [Assignment Lifecycle (Teacher to Student to Teacher)](#5-assignment-lifecycle-teacher-to-student-to-teacher)
6. [Gradebook & Scoring Integrity](#6-gradebook--scoring-integrity)
7. [Participants & Filters](#7-participants--filters)
8. [Calendar, Deadlines & Time-Zone Behavior](#8-calendar-deadlines--time-zone-behavior)
9. [File Handling & Input Security](#9-file-handling--input-security)
10. [Concurrency, Recovery & Resilience](#10-concurrency-recovery--resilience)
11. [Performance-Focused Scenarios](#11-performance-focused-scenarios)
12. [My Courses Control Surface & Card Actions](#12-my-courses-control-surface--card-actions)
13. [Teacher Authoring Workflows (Activity Chooser & Assignment Creation)](#13-teacher-authoring-workflows-activity-chooser--assignment-creation)
14. [Profile & Self-Service Account Management](#14-profile--self-service-account-management)
15. [Global Navigation & Menu Journeys](#15-global-navigation--menu-journeys)
16. [Complex System-Level Test Cases (High-Challenge Suite)](#16-complex-system-level-test-cases-high-challenge-suite)

---

## Test Accounts

| Role | Username | Password | Notes |
|------|----------|----------|-------|
| Site Admin | admin | Admin@123 | Full platform access |
| Teacher | testteacher | Test@1234 | Teaching BUS301, CS101, MATH201, PHY101 |
| Teacher | testteacher2 | Test@1234 | Teaching MATH201, ENG102, BUS301 |
| Student | teststudent | Test@1234 | Enrolled in BUS301, CS101, MATH201, ENG102 |
| Student | teststudent2 | Test@1234 | Enrolled in BUS301, CS101, ENG102, PHY101 |

### Seed Data References

| Entity | Value |
|-------|-------|
| Course | BUS301 – Business Management Fundamentals |
| BUS301 Course URL | `/course/view.php?id=6` |
| Sample Assignment | BUS301 - Case Study Analysis |
| Sample Assignment URL | `/mod/assign/view.php?id=25` |

---

## 1. Authentication & Session Security

### Advanced Functional Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-AUTH-001 | Multi-role successful login routing | Valid accounts exist | 1. Login as `admin`.<br>2. Logout.<br>3. Login as `testteacher`.<br>4. Logout.<br>5. Login as `teststudent`. | Each role authenticates successfully and lands on dashboard (`/my/`) with role-appropriate navigation. | High |
| MDL-AUTH-002 | Session continuity after hard refresh | User logged in (teacher) | 1. Open `/my/`.<br>2. Hard refresh browser (`Cmd/Ctrl+Shift+R`).<br>3. Navigate to `/course/view.php?id=6`. | Session remains valid; no forced re-login; context is preserved. | High |
| MDL-AUTH-003 | Logout invalidates deep links | User logged in (student), assignment page open | 1. Logout from user menu.<br>2. Directly open old assignment URL `/mod/assign/view.php?id=25`. | User is redirected to login and cannot view protected content. | High |
| MDL-AUTH-004 | Parallel session behavior (same account, two browsers) | Two separate browser contexts available | 1. Login as same user in Browser A and B.<br>2. Perform actions in both tabs (open course, open assignment). | Either both sessions stay valid (expected) or platform enforces single-session policy with clear messaging. No silent session corruption. | Medium |

### Negative & Security Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-AUTH-005 | Invalid password feedback | Existing username | 1. Enter valid username and wrong password.<br>2. Submit login. | Login fails with clear error (`Invalid login, please try again` or equivalent), no authentication granted. | High |
| MDL-AUTH-006 | Missing required fields | None | 1. Submit login with empty username/password.<br>2. Submit with username only.<br>3. Submit with password only. | Form validation and/or server response blocks login in all invalid combinations. | High |
| MDL-AUTH-007 | Username case sensitivity verification | Existing user `teststudent` | 1. Try `TESTSTUDENT` with correct password.<br>2. Try exact-case username. | System behavior is deterministic and documented (typically case-sensitive username handling). | Medium |
| MDL-AUTH-008 | Repeated failed login throttling/lockout | Login protection configured | 1. Submit wrong password repeatedly (> lockout threshold).<br>2. Attempt correct credentials immediately after. | Rate-limit or lockout policy activates, and messaging is explicit; no bypass through rapid retries. | High |
| MDL-AUTH-009 | Lost-password flow configuration integrity | Access to login page | 1. Click `Lost password?` from login page.<br>2. Inspect resulting behavior and controls.<br>3. Attempt reset request with known and unknown usernames/emails (if enabled). | Behavior matches active site policy (enabled reset flow or intentional disablement message) and does not leak account enumeration details. | High |
| MDL-AUTH-010 | Cookies notice visibility and persistence behavior | Access to login page | 1. Open `Cookies notice`.<br>2. Dismiss/acknowledge notice per UI controls.<br>3. Refresh and reopen login page in a new tab. | Notice content renders correctly and acknowledgment state follows configured persistence behavior without breaking login form state. | Medium |
| MDL-AUTH-011 | Guest access privilege boundary enforcement | Guest access button visible | 1. Click `Access as a guest`.<br>2. Browse public course surfaces.<br>3. Attempt restricted operations (submission, grading, profile-preferences pages, `/my/`). | Guest session can only perform intended read-only actions; privileged pages/actions redirect to login or show access denial. | High |

---

## 2. Role-Based Access Control (RBAC)

### Authorization & Permission Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-RBAC-001 | Student denied course settings via direct URL | Logged in as `teststudent` | 1. Open `/course/edit.php?id=6`. | Access denied with explicit permission error (`do not currently have permissions`). | High |
| MDL-RBAC-002 | Student denied grader report URL | Logged in as `teststudent` | 1. Open `/grade/report/grader/index.php?id=6`. | Access denied or redirected away; no grader table is exposed. | High |
| MDL-RBAC-003 | Student course tabs exclude teacher controls | Logged in as `teststudent`, BUS301 open | 1. Inspect course tabs. | `Settings` tab and edit controls are absent for student role. | High |
| MDL-RBAC-004 | Teacher assignment tabs include management controls | Logged in as `testteacher`, assignment open | 1. Open `/mod/assign/view.php?id=25`.<br>2. Inspect tab bar. | `Settings`, `Submissions`, and `Advanced grading` tabs are visible for teacher. | High |
| MDL-RBAC-005 | Teacher can access course settings form | Logged in as `testteacher` | 1. Open `/course/edit.php?id=6`. | Course settings form loads with editable sections (General, Description, Course format, etc.). | High |
| MDL-RBAC-006 | Student cannot enter edit mode on course page | Logged in as `teststudent`, BUS301 open | 1. Inspect header controls and section actions. | No edit-mode toggle and no add-activity controls are available. | High |
| MDL-RBAC-007 | Student participants page is read-only | Logged in as `teststudent` | 1. Open participants for BUS301.<br>2. Inspect for enrollment/action controls. | Student can view participants but cannot enroll users, modify roles, or run privileged bulk actions. | Medium |
| MDL-RBAC-008 | Privilege escalation attempt by URL/action tampering | Logged in as `teststudent` | 1. Attempt direct navigation to teacher/admin action URLs (grading, enrollment, settings).<br>2. Attempt action submission if endpoint reachable. | Server-side capability checks prevent execution; no unauthorized state changes. | High |

---

## 3. Dashboard & Personalization

### Complex Functional Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-DASH-001 | Dashboard block layout persistence | Logged in as teacher/student | 1. Enable dashboard edit mode.<br>2. Reorder blocks or add one block.<br>3. Logout and login again. | Modified layout persists for the same user. | Medium |
| MDL-DASH-002 | Reset dashboard rollback | User has customized dashboard | 1. Click `Reset page to default`.<br>2. Refresh page. | All custom placements/blocks revert to platform default state. | Medium |
| MDL-DASH-003 | Timeline filtering with mixed due dates | User enrolled in multiple courses | 1. Change timeline range and sort mode.<br>2. Search activity name/type. | Result set updates consistently, no stale/duplicate rows. | Medium |
| MDL-DASH-004 | Calendar widget drilldown integrity | Logged in user | 1. From dashboard calendar, navigate month arrows.<br>2. Open `Full calendar`.<br>3. Return to dashboard. | Month navigation and event state remain consistent between mini and full calendar views. | Medium |
| MDL-DASH-005 | Messaging/notification drawer availability | Logged in user | 1. Open notifications bell and message drawer.<br>2. Close and reopen quickly. | Drawers open reliably and do not break page interaction state. | Low |
| MDL-DASH-007 | Dashboard calendar course-filter specificity | User enrolled in multiple courses with distinct calendar events | 1. In dashboard `Calendar` block, switch `All courses` to one specific course.<br>2. Observe visible events/date badges.<br>3. Switch to another course and back to `All courses`. | Calendar entries reflect only the selected course scope and restore full set on `All courses` with no stale carryover. | Medium |

### Negative Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-DASH-006 | Dashboard customization under unstable network | Browser throttling enabled | 1. Enable slow network.<br>2. Reorder or add block.<br>3. Refresh. | UI shows recoverable error or eventual consistency; no silent layout corruption. | Medium |

---

## 4. Course Navigation & Content Integrity

### Advanced Functional Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-COURSE-001 | Course index deep-link synchronization | Logged in user, BUS301 open | 1. Click several activities from left Course Index.<br>2. Use browser back/forward.<br>3. Reopen Course tab. | Highlighted index item and main content stay in sync across navigation transitions. | High |
| MDL-COURSE-002 | Section collapse state behavior | Logged in user | 1. Collapse selected sections.<br>2. Use `Collapse all` and then expand specific section.<br>3. Reload page. | Section expand/collapse operations are deterministic; no section content loss. | Medium |
| MDL-COURSE-003 | Activity/resource rendering integrity | BUS301 contains assignment, forum, page resources | 1. Scan course content list.<br>2. Open one item per type.<br>3. Return using breadcrumbs. | Correct icons, titles, and destination pages appear for each activity type. | Medium |
| MDL-COURSE-004 | Teacher edit controls visibility by mode | Logged in as teacher | 1. Load course view in non-edit mode.<br>2. Enable edit mode.<br>3. Compare controls. | Edit-specific controls (inline edit actions/add item actions) appear only in edit mode. | High |

### Negative & Access Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-COURSE-005 | Broken/unauthorized activity deep link handling | Logged in user | 1. Open invalid module URL (wrong `id`).<br>2. Open module from course without enrollment (if available). | Graceful error page with no sensitive leakage, and consistent navigation fallback. | Medium |
| MDL-COURSE-006 | Student forbidden access to teacher-only course action URLs | Logged in as student | 1. Manually open course setting/management endpoints from address bar. | Permission denial is enforced server-side, regardless of hidden UI controls. | High |

---

## 5. Assignment Lifecycle (Teacher to Student to Teacher)

### Advanced Functional Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-ASGN-001 | Teacher assignment management surface validation | Logged in as teacher, assignment exists | 1. Open `/mod/assign/view.php?id=25`.<br>2. Inspect tabs and grading summary. | Tabs include `Assignment`, `Settings`, `Submissions`, `Advanced grading`; summary includes participants/submitted/needs grading/time remaining. | High |
| MDL-ASGN-002 | Student submission surface validation | Logged in as student, assignment open | 1. Open assignment.<br>2. Inspect submission status panel. | `Add submission` available (when open), with fields for submission/grading status and time remaining. | High |
| MDL-ASGN-003 | Teacher submission queue controls | Logged in as teacher | 1. Open `Submissions` tab.<br>2. Verify search/filter controls and quick grading options. | Submission list supports search/filtering and grading workflow controls without UI breakage. | High |
| MDL-ASGN-004 | Advanced grading setup path visibility | Logged in as teacher | 1. Open `Advanced grading` tab. | Advanced grading setup options are accessible and render correctly (method selection/template options). | Medium |
| MDL-ASGN-005 | Student submission update before deadline | Logged in as student, assignment open for submission | 1. Submit initial response.<br>2. Edit/update before due date.<br>3. Reopen status panel. | Submission state transitions correctly and `Last modified` reflects latest update. | High |

### Negative & Boundary Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-ASGN-006 | Assignment settings validation for invalid date window | Logged in as teacher | 1. Set due date earlier than allow-from date.<br>2. Save settings. | Validation blocks invalid date logic or stores with explicit warning behavior. | High |
| MDL-ASGN-007 | Submit after cutoff window | Assignment cutoff configured in past | 1. Login as student.<br>2. Open assignment.<br>3. Attempt submission. | Submission action is blocked with explicit reason; no hidden acceptance. | High |
| MDL-ASGN-008 | Student unauthorized grading URL access | Logged in as student | 1. Open teacher grading/submission management URLs for assignment. | Access denied, no grader data exposed. | High |
| MDL-ASGN-009 | Teacher grading save conflict on stale page | Two teacher sessions open same submission | 1. Change grade in Session A and save.<br>2. Save conflicting grade in Session B. | System resolves conflict safely (last-write with trace or warning); no silent partial save corruption. | High |
| MDL-ASGN-010 | Feedback visibility propagation | Grading completed by teacher | 1. Teacher adds grade + feedback.<br>2. Student reloads assignment and user report. | Student sees consistent grade/feedback across assignment page and grade report. | High |

---

## 6. Gradebook & Scoring Integrity

### Advanced Functional Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-GRADE-001 | Grader report structural integrity | Logged in as teacher, BUS301 gradebook | 1. Open grader report.<br>2. Verify key columns. | Columns include learner identity, assignment grade columns, and `Course total`. | High |
| MDL-GRADE-002 | Single-grade update recalculation | Existing graded items | 1. Update one assignment grade.<br>2. Save changes.<br>3. Reopen gradebook. | Updated grade persists and course total recalculates consistently. | High |
| MDL-GRADE-003 | User report parity check | Teacher and student accounts available | 1. Teacher records grade for student.<br>2. Student opens own user report.<br>3. Compare values. | Student-visible grade equals teacher-entered grade for same item and total. | High |
| MDL-GRADE-004 | Empty-grade handling | Ungraded assignment exists | 1. Open grader report and student user report before grading. | Empty/ungraded states are explicitly represented and do not corrupt totals. | Medium |

### Negative & Access Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-GRADE-005 | Student cannot enumerate peers’ grades by URL tampering | Logged in as student | 1. Modify query parameters/user IDs on grade report URLs. | Access remains restricted to own record only; no cross-student data exposure. | High |
| MDL-GRADE-006 | Invalid grade input rejection | Teacher editing grades | 1. Attempt out-of-range or invalid grade format (if editable).<br>2. Save. | Validation rejects invalid grade values and preserves prior valid data. | High |
| MDL-GRADE-007 | Unsaved quick-grading loss prevention | Teacher on grader report | 1. Modify multiple quick grades.<br>2. Navigate away without save.<br>3. Return. | Unsaved edits are not partially persisted; saved state remains authoritative. | Medium |
| MDL-GRADE-008 | Gradebook sorting/filtering stability under large lists | Seeded users present | 1. Sort by assignment column and name.<br>2. Apply name filter.<br>3. Clear filter. | Ordering/filter state behaves consistently without row duplication or misalignment. | Medium |

---

## 7. Participants & Filters

### Complex Functional Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-PART-001 | Multi-condition participant filtering | Logged in as teacher, participants page open | 1. Add filter conditions (e.g., role + name criteria).<br>2. Apply filters.<br>3. Inspect count and rows. | Result count and row set match applied criteria exactly. | High |
| MDL-PART-002 | Alphabet filter behavior (first/last name) | Participants page open | 1. Use alphabetical chips for first name and last name.<br>2. Toggle to `All`. | Filters apply correctly and reset to full roster on `All`. | Medium |
| MDL-PART-003 | Clear filters full reset | Filters already active | 1. Click `Clear filters`.<br>2. Reapply different filter. | All previous constraints are cleared; new filter operates from clean state. | Medium |
| MDL-PART-006 | Participants table schema + profile link drilldown integrity | Logged in teacher or student, participants page open | 1. Verify required table columns are present and sortable where expected.<br>2. Open a participant profile via name link.<br>3. Navigate back to participants list and re-check filter state. | Table semantics (columns/sorting affordances) are correct; profile drilldown works and return path preserves participant context. | Medium |

### Negative & Permission Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-PART-004 | Student cannot execute bulk participant actions | Logged in as student | 1. Open participants page.<br>2. Attempt to trigger selection-based actions via UI or URL tampering. | Privileged actions are absent or blocked with permission denial. | High |
| MDL-PART-005 | Teacher enrollment action visibility consistency | Logged in as teacher | 1. Check for enrollment management controls.<br>2. Verify behavior against role capabilities. | UI and backend capabilities are consistent; hidden controls cannot be invoked through direct endpoint access if not permitted. | Medium |
| MDL-PART-007 | Teacher enrollment + role-update lifecycle with rollback | Logged in as teacher with rights to manage enrollments | 1. Enroll a test user in course participants.<br>2. Change that user role (e.g., Student ↔ Non-editing teacher in test scope).<br>3. Verify reflected role/status in table.<br>4. Roll back by restoring original role or unenrolling test user. | Enrollment and role transitions persist correctly, are visible in participant rows, and rollback completes cleanly without orphaned state. | High |

---

## 8. Calendar, Deadlines & Time-Zone Behavior

### Advanced Functional Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CAL-001 | Personal event create/edit/delete lifecycle | Logged in user | 1. Create personal event from dashboard/full calendar.<br>2. Edit event details.<br>3. Delete event. | Event lifecycle is reflected immediately and consistently in all calendar views. | Medium |
| MDL-CAL-002 | Assignment due date visibility across dashboard and assignment page | Assignment has due date | 1. Note due date on assignment page.<br>2. Compare timeline/calendar entries. | Due date representation is consistent across modules. | High |
| MDL-CAL-003 | Time-zone change impact on due-date display | User can edit profile timezone | 1. Record due-date display in timezone A.<br>2. Change timezone in profile.<br>3. Recheck due date in timeline and assignment. | Time display adjusts by timezone rules without changing underlying deadline semantics. | High |

### Negative Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CAL-004 | Invalid event form submission | Calendar event modal open | 1. Submit event with missing required fields/invalid date range. | Validation blocks save and indicates exact fields requiring correction. | Medium |
| MDL-CAL-005 | Unauthorized calendar event manipulation | Logged in as another user role | 1. Attempt to edit/delete event not owned by current user (when applicable). | Unauthorized event actions are blocked server-side. | Medium |

---

## 9. File Handling & Input Security

### Advanced Functional Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-FILE-001 | Assignment upload at size boundary | Assignment allows file upload, known max size | 1. Upload file just below limit.<br>2. Upload file exactly at limit. | Accepted uploads complete without truncation or silent failure. | High |
| MDL-FILE-002 | Duplicate filename version behavior | Existing submission file present | 1. Upload file with same name again.<br>2. Inspect resulting submission files. | System handles naming/versioning deterministically without data loss. | Medium |
| MDL-FILE-003 | File type restriction enforcement | Assignment file type restrictions configured | 1. Attempt allowed type upload.<br>2. Attempt disallowed type upload. | Allowed file is accepted; disallowed file is rejected with clear message. | High |

### Security & Negative Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-FILE-004 | Dangerous extension upload (`.php`, double-extension) | Upload interface available | 1. Attempt upload of `payload.php` and `report.pdf.php`. | Execution-capable files are blocked or safely neutralized based on policy. | High |
| MDL-FILE-005 | Stored XSS attempt in rich-text fields | Forum/assignment text input available | 1. Submit payload with `<script>`/event-handler HTML.<br>2. Reopen content as another user. | Content is sanitized/escaped; no script execution in viewer context. | High |
| MDL-FILE-006 | Unauthorized direct file access by URL reuse | User A has file URL from User B context | 1. Login as User A.<br>2. Attempt to access User B restricted file URL directly. | Access control blocks unauthorized download/view. | High |

---

## 10. Concurrency, Recovery & Resilience

### Concurrency Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CONC-001 | Simultaneous course settings edits (two teacher sessions) | Two teacher sessions open same course settings | 1. Edit setting in Session A and save.<br>2. Edit conflicting setting in Session B and save. | No partial corruption; final state is deterministic and auditable (latest save or conflict handling). | High |
| MDL-CONC-002 | Student submission race (two student tabs) | Same student opens assignment in Tab A and B | 1. Submit different content from both tabs in short interval.<br>2. Reload submission state. | One coherent final submission state is stored; no mixed/partial payload. | High |
| MDL-CONC-003 | Teacher grading race (two graders same submission) | Two teacher accounts/sessions | 1. Grade same submission concurrently with different values.<br>2. Save both. | System keeps data integrity and avoids broken grade state. | High |

### Recovery & Failure Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CONC-004 | Browser back navigation after logout | User recently logged out | 1. Logout.<br>2. Use browser Back to revisit protected pages. | Protected content is not exposed from cache without re-authentication. | High |
| MDL-CONC-005 | Network interruption during save | DevTools/network conditioning available | 1. Start save action (submission/settings).<br>2. Drop network mid-request.<br>3. Restore network and reload. | Clear failure messaging; no false-success toast; persisted data reflects actual commit status. | High |
| MDL-CONC-006 | Service restart during active session | Dockerized environment | 1. Keep user active on course page.<br>2. Restart web/db container.<br>3. Refresh and continue flow. | User receives graceful recovery path (re-auth if needed) without data corruption. | Medium |
| MDL-CONC-007 | Large navigation fan-out in single session | Logged in user | 1. Open 15-20 protected URLs in new tabs quickly.<br>2. Perform action in one tab.<br>3. Refresh others. | Session remains coherent across tabs; no random privilege/session loss. | Medium |

---

## 11. Performance-Focused Scenarios

### Performance & Stability Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-PERF-001 | Dashboard load with seeded dataset | Logged in user, seeded data present | 1. Measure dashboard initial load and interactive readiness.<br>2. Repeat 5 runs. | Stable load profile across runs; no severe regressions or script crashes. | Medium |
| MDL-PERF-002 | Gradebook load under enrollment volume | Teacher in BUS301 | 1. Open grader report repeatedly.<br>2. Sort/filter while observing responsiveness. | Gradebook interactions remain usable without UI freeze. | Medium |
| MDL-PERF-003 | Assignment submission page responsiveness | Student on active assignment | 1. Open assignment and submission form repeatedly.<br>2. Toggle between tabs and back. | Submission UI stays responsive and stateful. | Medium |
| MDL-PERF-004 | Edit-mode course rendering overhead | Teacher on BUS301 | 1. Compare load/interaction in view mode vs edit mode.<br>2. Scroll through full course sections. | Edit mode adds overhead but remains operational without critical rendering errors. | Low |

---

## 12. My Courses Control Surface & Card Actions

### Advanced Functional Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-MYC-001 | Status filter integrity across all buckets | Logged in user with varied course states (`All`, `In progress`, `Future`, `Past`, `Starred`, `Removed from view`) | 1. Open `/my/courses.php`.<br>2. Cycle each status filter.<br>3. Verify row count and representative cards in each state. | Every filter returns only qualifying courses; no stale or cross-bucket leakage appears. | High |
| MDL-MYC-002 | Search and filter intersection behavior | Multiple courses available | 1. Apply a non-trivial status filter.<br>2. Search by partial course token in lowercase and uppercase.<br>3. Clear search. | Search is deterministic and combines correctly with active filter; clearing restores filtered baseline set. | High |
| MDL-MYC-003 | Sorting determinism across strategies | At least four courses with different names and access history | 1. Sort by `Course name`.<br>2. Sort by `Last accessed`.<br>3. Sort by `Start date`.<br>4. Toggle back to `Course name`. | Ordering changes according to chosen strategy and remains stable across repeated toggles. | Medium |
| MDL-MYC-004 | Card/List/Summary view switch state preservation | Filter and search already applied | 1. Set filter + search criteria.<br>2. Switch `Card` → `List` → `Summary`.<br>3. Return to `Card`. | Active filter/search/sort state is preserved while only presentation mode changes. | Medium |
| MDL-MYC-005 | Course card navigation and state restoration | User on `My courses` with non-default controls applied | 1. Open a course from course card title.<br>2. Navigate back to `My courses` using browser Back.<br>3. Reopen another course card. | Navigation works from cards and returns to prior `My courses` state (filter/search/sort/display retained). | High |

### Action & Negative Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-MYC-006 | Star/unstar persistence across sessions | User on `My courses` page | 1. Open card actions menu (`...`) on target course.<br>2. Toggle star state.<br>3. Refresh page and relogin.<br>4. Reopen `My courses`. | Star state persists correctly and is reflected in `Starred` filter results. | Medium |
| MDL-MYC-007 | Remove-from-view and restore workflow is non-destructive | User enrolled in target course | 1. Remove one course from view via card actions.<br>2. Confirm it appears only in `Removed from view` filter.<br>3. Restore it to view.<br>4. Directly open course URL before and after restore. | Remove-from-view affects dashboard visibility only; enrollment/access remain intact and restoration is lossless. | High |

---

## 13. Teacher Authoring Workflows (Activity Chooser & Assignment Creation)

### Activity Chooser Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-AUTHOR-001 | Edit mode gates activity authoring controls | Logged in as teacher on course page | 1. Inspect course page with edit mode OFF.<br>2. Turn edit mode ON.<br>3. Inspect section footers and action controls again. | Add-activity controls and section/action management UI appear only when edit mode is enabled. | High |
| MDL-AUTHOR-002 | Activity chooser category/search/favorite fidelity | Edit mode ON, course section selected | 1. Open `Add an activity or resource` chooser.<br>2. Filter by categories (Assessment/Resources/etc.).<br>3. Search for `Assignment`.<br>4. Toggle favorite state for an item and reopen chooser. | Category filters and search results are consistent; favorite state persists for the user. | High |
| MDL-AUTHOR-003 | Assignment chooser-to-form transition integrity | Activity chooser open | 1. Select `Assignment` in chooser.<br>2. Click `Add`.<br>3. Validate loaded form metadata. | `New assignment` form loads with expected collapsible sections (`General`, `Availability`, `Submission types`, etc.). | High |

### Assignment Creation Form & Branching Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-AUTHOR-004 | Assignment form required-field and invalid-date validation | Teacher on new assignment form | 1. Leave `Assignment name` empty and attempt save.<br>2. Configure invalid date window (e.g., due before allow-from).<br>3. Resubmit. | Save is blocked with explicit validation errors; invalid date logic cannot silently persist. | High |
| MDL-AUTHOR-005 | Assignment form persistence across major sections | Teacher on new assignment form | 1. Populate fields in `General`, `Availability`, `Submission types`, and one advanced section.<br>2. Save activity.<br>3. Reopen assignment settings. | Saved values persist across sections exactly as configured; no silent reversion to defaults. | High |
| MDL-AUTHOR-006 | Save branching: `Save and return` vs `Save and display` | Teacher creating two test assignments | 1. Create assignment A using `Save and return to course`.<br>2. Create assignment B using `Save and display`.<br>3. Compare post-save routes and created artifacts. | Assignment A returns to course index; assignment B opens assignment page directly; both activities are created. | Medium |
| MDL-AUTHOR-007 | Cancel action discards unsaved assignment draft | Teacher on partially completed new assignment form | 1. Populate multiple fields.<br>2. Click `Cancel`.<br>3. Reopen course section and assignment list. | No partially configured assignment is created; cancellation is clean and non-persistent. | High |
| MDL-AUTHOR-008 | Course settings field-level persistence and rollback safety | Teacher with course settings access | 1. Update one reversible course setting (e.g., summary suffix or visibility toggle in test env).<br>2. Save and display.<br>3. Reopen settings and validate persisted value.<br>4. Revert to baseline. | Setting persists correctly after save and can be safely rolled back without side effects. | Medium |

---

## 14. Profile & Self-Service Account Management

### Advanced Functional Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-PROF-001 | Profile card rendering and identity data integrity | Logged in teacher or student | 1. Open user profile from top-right menu.<br>2. Validate presence of major cards (`User details`, `Privacy and policies`, `Course details`, `Reports`, `Login activity`).<br>3. Compare displayed identity/email/timezone values with account settings. | Profile cards render fully and key identity data is accurate and internally consistent. | High |
| MDL-PROF-002 | Edit profile required-field validation | User on `Edit profile` form | 1. Clear required field(s) such as email/name.<br>2. Attempt `Update profile`.<br>3. Correct values and resubmit. | Invalid submission is blocked with field-specific errors; corrected data saves successfully. | High |
| MDL-PROF-003 | Timezone update propagation to date-bearing surfaces | User can edit timezone | 1. Record current timezone and one known due-date display.<br>2. Change timezone in profile and save.<br>3. Re-check dashboard/calendar/assignment due-date displays.<br>4. Restore original timezone. | Displayed times adjust to the new timezone while underlying deadline semantics remain unchanged. | Medium |
| MDL-PROF-004 | Profile picture valid upload lifecycle | User on `Edit profile` form with valid image file | 1. Upload valid supported image (`.png/.jpg`) under size cap.<br>2. Save profile.<br>3. Reload profile and verify avatar update. | Valid image uploads successfully, avatar updates, and persists across refresh/login. | Medium |

### Security & Negative Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-PROF-005 | Invalid profile picture type/size rejection | User on picture upload control | 1. Attempt unsupported file type and oversized file upload.<br>2. Save or submit form. | Unsupported/oversize files are rejected with clear validation feedback; previous avatar remains intact. | Medium |
| MDL-PROF-006 | Unauthorized profile edit attempt by direct URL tampering | Two users available (A and B) | 1. Login as User A.<br>2. Attempt to open/edit User B profile edit endpoint directly.<br>3. Attempt form submission if page loads. | Server-side checks prevent cross-user profile edits; no unauthorized account changes are possible. | High |

---

## 15. Global Navigation & Menu Journeys

### End-to-End Navigation Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-NAV-001 | Top-navigation route integrity (`Home`, `Dashboard`, `My courses`) | Logged in user | 1. Click `Home`, `Dashboard`, and `My courses` from top nav in varying order.<br>2. Use browser Back/Forward between these pages.<br>3. Reopen current target from top nav. | Each nav item resolves to correct destination consistently; history navigation preserves session and does not desynchronize active context. | High |
| MDL-NAV-002 | User-menu journey integrity across all primary entries | Logged in user | 1. Open user menu and navigate through `Profile`, `Grades`, `Calendar`, `Private files`, `Reports`, `Preferences`.<br>2. Return to prior page after each jump.<br>3. Confirm `Log out` ends session and protects authenticated URLs. | All user-menu entries route correctly, return navigation remains stable, and logout correctly terminates session access. | High |
| MDL-NAV-003 | Activity breadcrumb backtracking consistency | Logged in user with course activity access | 1. Open course activity (assignment/forum/page).<br>2. Use breadcrumb path back to section and course root.<br>3. Re-enter same activity from Course Index. | Breadcrumb hierarchy remains accurate and deterministic; returning via Course Index lands on identical activity context. | Medium |

---

## 16. Complex System-Level Test Cases (High-Challenge Suite)

### Resilience & Disaster Recovery Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CPLX-001 | Backup/restore parity for active course | Moodle backup/restore enabled; source course has assignments, submissions, grades, calendar events | 1. Run full course backup export.<br>2. Restore backup into a new course shell.<br>3. Compare activities, deadlines, gradebook categories, and role enrollments between source and restored course. | Restored course preserves structural and grading semantics with no broken links or missing dependent data. | High |
| MDL-CPLX-002 | Database restore and file-store consistency check | Disposable environment with DB snapshot + moodledata snapshot | 1. Create new submissions and grades after snapshot point.<br>2. Restore only DB snapshot and observe broken file references.<br>3. Restore matching moodledata snapshot and revalidate all affected records. | Platform fails safely while DB/files are inconsistent and returns to coherent state once snapshots are aligned. | High |
| MDL-CPLX-003 | In-flight writes during backup window | Backup operation available; two active user sessions | 1. Start course backup.<br>2. While backup runs, submit assignment work, edit grades, and change participant roles.<br>3. Restore produced artifact and compare against expected cut line. | Backup result follows a deterministic cut line (point-in-time or documented behavior) and never creates corrupted artifacts. | Medium |
| MDL-CPLX-004 | Service degradation under storage latency spikes | Ability to inject disk/network latency at container level | 1. Inject latency into DB or file storage path.<br>2. Execute submission upload, grade save, and calendar event create.<br>3. Remove latency and verify persisted records. | User operations degrade gracefully with explicit failures/retries; no silent partial writes or integrity drift. | High |

### TOCTOU and Mid-Workflow Mutation Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CPLX-005 | Permission revocation during grading action | Two admin/teacher sessions available | 1. Teacher A opens grading form.<br>2. Admin revokes Teacher A grading capability mid-session.<br>3. Teacher A submits stale grading form. | Save is denied server-side after privilege revocation; stale page state cannot bypass current authorization. | High |
| MDL-CPLX-006 | Deadline mutation while student submission form is open | Teacher + student sessions; assignment near due boundary | 1. Student opens submission form.<br>2. Teacher moves due/cutoff to past timestamp.<br>3. Student submits without refreshing page. | Backend evaluates current deadline policy at submit time and blocks stale-form bypasses. | High |
| MDL-CPLX-007 | Rubric schema change during active grading | Assignment with advanced rubric grading enabled | 1. Grader A opens rubric grading form.<br>2. Grader B edits rubric criteria/scale.<br>3. Grader A submits old rubric form. | System blocks incompatible save or performs deterministic migration with auditable result. | High |
| MDL-CPLX-008 | Enrollment churn during in-progress student attempt | Timed activity/assignment in progress; enrollment controls enabled | 1. Student starts attempt/submission workflow.<br>2. Teacher unenrolls then reenrolls student quickly.<br>3. Student attempts final submit. | Activity state remains consistent and auditable; no orphaned attempts or ghost grade records are created. | High |

### Scale & Soak Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CPLX-009 | Deadline storm load test | Synthetic dataset and load tool; 100+ concurrent students | 1. Trigger concurrent assignment submissions near deadline minute.<br>2. Track latency, error rates, and duplicate submissions.<br>3. Validate final persisted submission states. | Platform stays stable within error budget; retries do not create duplicates or fragmented records. | High |
| MDL-CPLX-010 | Gradebook scalability under large rosters | Course with 1k-5k enrollments and many grade items | 1. Open grader report, paginate, filter, and sort repeatedly.<br>2. Perform batched quick grading saves.<br>3. Observe latency and memory behavior. | Gradebook remains operable with bounded latency and no row/value misalignment at scale. | High |
| MDL-CPLX-011 | 24-hour mixed-operation soak | Long-running test harness with realistic traffic mix | 1. Execute continuous login, navigation, submission, grading, and calendar actions for 24h.<br>2. Monitor memory/session growth and queue lag.<br>3. Audit final data consistency. | No progressive degradation (memory/session leaks) and no cumulative integrity drift across long runs. | Medium |
| MDL-CPLX-012 | Participants and course-search performance at scale | Large course catalog + large participant sets | 1. Run repeated search/filter/sort operations in My Courses and Participants.<br>2. Capture p95/p99 latency.<br>3. Compare against baseline thresholds. | Search/filter operations remain responsive and deterministic under high-cardinality data. | Medium |

### Adversarial Security Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CPLX-013 | Archive extraction path traversal (`zip-slip`) probe | Upload area that processes archives | 1. Upload crafted zip containing `../` path entries.<br>2. Trigger extraction/preview pipeline.<br>3. Inspect extracted path boundaries and logs. | Extraction is sandboxed; traversal entries are rejected or neutralized with no filesystem escape. | High |
| MDL-CPLX-014 | Polyglot upload MIME confusion attack | File upload with type validation enabled | 1. Upload polyglot file (e.g., image header + script payload).<br>2. Validate server-side type checks and downstream render behavior. | Validation relies on trusted server checks; file is rejected or served inertly without executable path. | High |
| MDL-CPLX-015 | CSRF token invalidation across logout/login boundary | Multi-tab authenticated session | 1. Capture state-changing form in Tab A.<br>2. Logout/login in Tab B.<br>3. Submit stale form from Tab A. | Stale CSRF/session tokens are rejected and cannot mutate state after auth-context change. | High |
| MDL-CPLX-016 | Session fixation from guest-to-auth transition | Guest access enabled | 1. Start as guest and capture pre-auth session identifiers.<br>2. Authenticate in same browser context.<br>3. Validate session rotation and old-token invalidation. | Authentication rotates session identifiers and invalidates pre-auth tokens. | High |
| MDL-CPLX-017 | IDOR probing on service endpoints and exports | API/web-service endpoints enabled in test env | 1. Call endpoints with altered user/course IDs (reports, exports, files).<br>2. Compare owned vs unowned resource responses. | Access control consistently enforces ownership/role constraints across UI and API surfaces. | High |
| MDL-CPLX-018 | Stored payloads in rich media vectors | Rich text/media fields support SVG/Math/embedded content | 1. Inject payloads in SVG metadata, Math/HTML hybrids, and embedded attributes.<br>2. Render content as other roles.<br>3. Inspect for script execution and DOM mutation. | Sanitization blocks executable payloads across alternate rendering pipelines, not only plain HTML. | High |

### Temporal, Locale, and Reporting Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CPLX-019 | DST boundary submission acceptance semantics | Assignment due around DST shift; users in DST-observing timezone | 1. Set due/cutoff near DST transition timestamp.<br>2. Submit immediately before/after shift in affected timezone.<br>3. Compare acceptance and stored timestamps. | Acceptance logic uses canonical server-time rules while user-facing displays remain timezone-correct. | High |
| MDL-CPLX-020 | Leap-day and month-end rollover correctness | Due dates around Feb 29 and month-end edges | 1. Configure due/cutoff on leap day and month-end dates.<br>2. Traverse calendar and assignment views across timezone changes.<br>3. Validate grade timeline consistency. | Date handling is accurate across leap/day-rollover boundaries with no off-by-one behavior. | Medium |
| MDL-CPLX-021 | Locale-dependent grade export/import round-trip | Multiple locale settings available (decimal separators/date formats) | 1. Export gradebook in locale A.<br>2. Re-import in locale B.<br>3. Validate numeric/date fidelity and category totals. | Grade data round-trips without decimal/date misinterpretation or silent truncation. | High |
| MDL-CPLX-022 | Audit trail timestamp coherence across timezones | Users in at least two distant timezones | 1. Perform submissions/grades/comments from different timezones.<br>2. Compare event logs, grade history, and rendered timestamps.<br>3. Validate ordering consistency. | Event ordering and audit history remain coherent globally despite localized timestamp formatting. | Medium |

### Integration & Extensibility Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CPLX-023 | LTI tool outage and retry idempotency | Course with LTI activity configured | 1. Start LTI launch/grade-passback flow.<br>2. Introduce external tool outage/timeouts.<br>3. Retry after restoration. | Retries are idempotent; no duplicate grade events or broken launch state persists. | High |
| MDL-CPLX-024 | Outbound notification queue failure and replay | Email/notification queue enabled with controllable SMTP failure | 1. Trigger grading/deadline notification events.<br>2. Force mail transport failure.<br>3. Restore transport and replay queue. | Queue failure is visible/traceable; replay avoids duplicate-notification storms and preserves ordering. | High |
| MDL-CPLX-025 | Plugin upgrade/rollback compatibility on live data | Staging env with representative plugin data | 1. Upgrade key plugin version.<br>2. Execute core flows touching plugin data.<br>3. Roll back plugin and revalidate data readability. | Upgrade/rollback preserves data compatibility or fails with explicit migration safeguards. | Medium |
| MDL-CPLX-026 | SCORM resume-state integrity across browser/device changes | SCORM package with suspend/resume state enabled | 1. Start SCORM module in Browser A/device A.<br>2. Resume in Browser B/device B.<br>3. Complete module and sync to gradebook. | Resume state and completion tracking remain consistent across clients with no duplicate attempt artifacts. | Medium |

### Playwright-Verified Deep Workflow Tests

| TC ID | Test Case | Preconditions | Steps | Expected Result | Priority |
|------|-----------|---------------|-------|-----------------|----------|
| MDL-CPLX-027 | Backup settings matrix parity (`Include enrolled users` on/off) | Admin access to `/backup/backup.php?id=6`; source course includes users/grades/files/events | 1. Run backup A with `Include enrolled users` disabled and restore to Course A.<br>2. Run backup B with `Include enrolled users` enabled and restore to Course B.<br>3. Compare participant and grade-link outcomes between Course A/B. | Restore output reflects backup settings exactly; no hidden enrollment or grade artifacts appear when option is disabled. | High |
| MDL-CPLX-028 | Backup wizard fast-path (`Jump to final step`) consistency | Admin access to backup wizard | 1. Start backup wizard and configure a non-default option set.<br>2. Use `Jump to final step` and complete backup.<br>3. Run equivalent backup with normal step-by-step flow.<br>4. Compare resulting backup metadata. | Fast-path and full-path produce equivalent artifacts for the same option set; no skipped validation side effects. | High |
| MDL-CPLX-029 | Import source selection and stale-selection isolation | Admin access to `/backup/import.php?id=6`; multiple candidate source courses | 1. Use `Search courses`, select source course X, and continue to next step.<br>2. Cancel import and restart, then select source course Y.<br>3. Continue and verify only Y artifacts are queued. | Import pipeline uses only the latest explicit selection; prior canceled selections do not leak into new run. | High |
| MDL-CPLX-030 | Restore source switching integrity (upload vs stored backups) | Admin access to `/backup/restorefile.php?contextid=19`; one valid `.mbz` file available | 1. Open restore page and inspect `Course backup area`, `User private backup area`, and upload control.<br>2. Switch between sources repeatedly and select different backup artifacts.<br>3. Start preview and cancel; reopen restore page and re-check source state. | Source selection is isolated and deterministic; no cross-source file handle leakage or stale selection carryover. | High |
| MDL-CPLX-031 | Grade export format parity across item subsets | Admin/teacher access to `/grade/export/index.php?id=6`; graded items exist | 1. Export full gradebook in two formats (e.g., ODS and CSV/TXT where available).<br>2. Export a subset of grade items only.<br>3. Compare row counts, user identity mapping, and numeric totals. | Export outputs preserve user/item mapping and numeric fidelity across formats and subset selection modes. | High |
| MDL-CPLX-032 | Grade import mixed-validity batch with mapping safeguards | Admin/teacher access to `/grade/import/index.php?id=6`; crafted CSV with valid + invalid rows | 1. Upload mixed-validity CSV and complete mapping step.<br>2. Execute import and capture validation/errors.<br>3. Verify accepted rows updated expected grades; rejected rows remain unchanged. | Import enforces row-level validation, applies valid records deterministically, and reports all rejected rows clearly. | High |
| MDL-CPLX-033 | Participants role-edit and enrolment-action transactional safety | Admin/teacher access to `/user/index.php?id=6` | 1. Edit a user role from participant row and save.<br>2. Immediately open `Edit enrolment` and update enrollment metadata.<br>3. Reopen participant table and verify both changes persisted together; then roll back. | Role and enrollment updates remain transactionally consistent with no stale overwrite between adjacent actions. | High |
| MDL-CPLX-034 | Participants bulk-export scope correctness under filtered view | Admin/teacher access to participants page with filters and bulk action menu | 1. Apply role/status filter and alphabetic constraint.<br>2. Select a strict subset of visible users.<br>3. Export selected users in CSV and XLSX formats.<br>4. Compare exported users against selected subset. | Bulk export includes exactly selected users from active filtered context; no hidden or unselected records are emitted. | Medium |
| MDL-CPLX-035 | Participants action-scope guardrail (`With selected users...`) | Admin/teacher access to participants page | 1. Apply filters and verify `With selected users...` remains disabled until selection.<br>2. Select users across paginated/filtered states.<br>3. Execute a safe action (e.g., CSV export) and verify affected scope. | Bulk action control enforces explicit selection and applies action only to selected records, independent of visual filter changes. | Medium |
| MDL-CPLX-036 | Concurrent grade export/import conflict determinism | Two teacher/admin sessions on BUS301 gradebook | 1. Session A exports gradebook snapshot.<br>2. Session B edits and saves one grade.<br>3. Session A imports older snapshot for same user/item.<br>4. Verify final grade, history trail, and user-report visibility. | Conflict outcome is deterministic and auditable (clear final winner and trace), with no silent partial updates. | High |

---

## Notes for Execution

1. Several advanced tests intentionally require two browser sessions (or two separate users) to validate race/conflict handling.
2. Security-focused test cases should be run only in local/non-production environments.
3. When behavior is configuration-dependent (lockout policy, file limits, role capabilities), record the active config snapshot with test evidence.
