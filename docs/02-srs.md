# Software Requirements Specification (SRS)
**Project:** University Learning Management System (LMS)  
**Version:** 1.0  
**Date:** 2026-12-20  
**Standard Alignment:** IEEE Std 830  
**Target Scale:** 75 Functional Requirements (FR-01..FR-75), 55 Non-Functional Requirements (NFR-01..NFR-55)

---

## 1. Purpose and Scope
This document defines the functional and non-functional requirements for the University LMS. All requirements trace directly to the problem statement (`01-problem-statement.md`), the Rational Rose model (`models/LMS_Project.mdl`), the C++17 core (`src/`), and the MySQL 8.x schema (`database/`).

---

## 2. Functional Requirements (FR-01 to FR-75)

### 2.1 Authentication & RBAC (FR-01 to FR-10)
- **FR-01 (High):** Authenticate users via credentials and `AuthService`.
- **FR-02 (High):** Issue and validate session tokens with expiration.
- **FR-03 (High):** Support password hashing and secure reset flow.
- **FR-04 (High):** Enforce RBAC for `Student`, `Professor`, and `Admin`.
- **FR-05 (Medium):** Lock accounts after repeated failed login attempts.
- **FR-06 (Medium):** Allow users to view and update profile metadata.
- **FR-07 (Medium):** Log login/logout events for auditing.
- **FR-08 (Low):** Support concurrent session limits per user.
- **FR-09 (High):** Revoke active sessions upon role change or deactivation.
- **FR-10 (Medium):** Return structured authorization error codes (`401`/`403` equivalents).

### 2.2 User & Semester Management (FR-11 to FR-20)
- **FR-11 (High):** Create, read, update, and deactivate `Student` and `Professor` accounts.
- **FR-12 (High):** Assign unique student numbers and professor department codes.
- **FR-13 (High):** Define academic semesters with start/end dates.
- **FR-14 (High):** Open and close course enrollment windows.
- **FR-15 (High):** Open and close grade appeal submission windows.
- **FR-16 (Medium):** Import/export roster summaries per semester.
- **FR-17 (Medium):** Search users by ID, name, role, or email.
- **FR-18 (Medium):** Prevent deletion of users linked to historical records.
- **FR-19 (Low):** Archive completed semester records.
- **FR-20 (Medium):** Generate semester-level administrative summary counts.

### 2.3 Course Definition & Scheduling (FR-21 to FR-32)
- **FR-21 (High):** Create courses with unique code, title, credits, and capacity.
- **FR-22 (High):** Assign one or more `Professor` records to a course.
- **FR-23 (High):** Define prerequisite relationships between courses.
- **FR-24 (High):** Define weekly meeting slots (day, start time, end time, room).
- **FR-25 (Medium):** Update course capacity before enrollment closes.
- **FR-26 (High):** Prevent reducing capacity below `enrolled_count`.
- **FR-27 (Medium):** Publish or unpublish course offerings.
- **FR-28 (Medium):** List courses filtered by department, credits, or availability.
- **FR-29 (Medium):** Detect schedule conflicts during slot assignment.
- **FR-30 (Low):** Clone course metadata from a previous semester.
- **FR-31 (High):** Validate credit limits per course.
- **FR-32 (Medium):** Maintain audit trail for course edits.

### 2.4 Enrollment & Rule Validation (FR-33 to FR-44)
- **FR-33 (High):** Allow students to request enrollment in open courses.
- **FR-34 (High):** Execute `ValidateEnrollmentRules` (`<<include>>` in `EnrollCourse`).
- **FR-35 (High):** Verify all prerequisite courses are passed.
- **FR-36 (High):** Detect timetable overlaps with already enrolled courses.
- **FR-37 (High):** Enforce course capacity atomically using DB transactions.
- **FR-38 (High):** Transition `Enrollment` across `Draft`, `Pending`, `Enrolled`, `Rejected`, `Dropped`.
- **FR-39 (High):** Increment `enrolled_count` only upon `Enrolled` confirmation.
- **FR-40 (Medium):** Support course drop within allowed add/drop deadline.
- **FR-41 (High):** Decrement `enrolled_count` upon valid drop.
- **FR-42 (High):** Prevent duplicate active enrollments for the same student and course.
- **FR-43 (Medium):** Display clear rejection reasons (`CourseCapacityException`, prerequisites, conflict).
- **FR-44 (Medium):** Allow students to inspect their weekly schedule.

### 2.5 Attendance Management (FR-45 to FR-52)
- **FR-45 (High):** Create attendance sessions linked to a course and date.
- **FR-46 (High):** Record status (`Present`, `Absent`, `Late`) per enrolled student.
- **FR-47 (Medium):** Bulk-mark default attendance for a session.
- **FR-48 (Medium):** Edit attendance records within permitted window.
- **FR-49 (High):** Compute attendance percentage per student per course.
- **FR-50 (Medium):** Flag students exceeding absence thresholds.
- **FR-51 (Low):** Export session attendance sheets.
- **FR-52 (Medium):** Allow students to view their attendance history.

### 2.6 Exams & Grading (FR-53 to FR-65)
- **FR-53 (High):** Create exams linked to a course with duration and schedule.
- **FR-54 (High):** Add `MCQQuestion` and `EssayQuestion` items with weights.
- **FR-55 (High):** Enforce `Exam` composition over `Question` entities.
- **FR-56 (High):** Start exam attempts only for `Enrolled` students within window.
- **FR-57 (High):** Save student answers incrementally during an attempt.
- **FR-58 (High):** Auto-submit saved answers when timer expires.
- **FR-59 (High):** Auto-grade `MCQQuestion` answers upon submission.
- **FR-60 (High):** Route `EssayQuestion` answers to professor grading queue.
- **FR-61 (High):** Allow professors to enter essay scores and feedback.
- **FR-62 (High):** Compute composite exam score from MCQ and essay parts.
- **FR-63 (High):** Publish final course grades to students.
- **FR-64 (Medium):** Lock grade edits after official publication unless appealed.
- **FR-65 (Medium):** Generate grade distribution statistics per course.

### 2.7 Grade Appeals & Reporting (FR-66 to FR-75)
- **FR-66 (High):** Allow students to submit a `GradeAppeal` with justification.
- **FR-67 (High):** Enforce appeal submission only during open appeal window.
- **FR-68 (High):** Prevent duplicate open appeals for the same enrollment.
- **FR-69 (High):** List pending appeals for professors and admins.
- **FR-70 (High):** Resolve appeals as `Accepted` or `Rejected` with notes.
- **FR-71 (High):** Recalculate and update `final_score` atomically on `Accepted` appeal.
- **FR-72 (Medium):** Notify student when appeal status changes.
- **FR-73 (Medium):** Provide transcript view with GPA calculation.
- **FR-74 (Medium):** Generate enrollment and pass-rate reports for admins.
- **FR-75 (Low):** Maintain immutable history of grade revisions.

---

## 3. Non-Functional Requirements (NFR-01 to NFR-55)

### 3.1 Performance & Latency (NFR-01 to NFR-12)
- **NFR-01:** Client-side UI interaction delay MUST NOT exceed `Delay-C-Max = 0.1s`.
- **NFR-02:** Server-side standard API/service delay MUST NOT exceed `Delay-S-Max = 0.3s`.
- **NFR-03:** Enrollment validation queries MUST use indexed lookups.
- **NFR-04:** Support peak concurrent enrollment bursts without deadlock starvation.
- **NFR-05:** Auto-grading for a 50-question MCQ exam MUST complete within `0.3s`.
- **NFR-06:** Paginate large rosters and audit logs.
- **NFR-07:** Cache read-heavy course catalogs where safe.
- **NFR-08:** Connection pooling MUST be enabled for MySQL clients.
- **NFR-09:** Avoid N+1 query patterns in repository layers.
- **NFR-10:** Measure p95 and p99 response times in test runs.
- **NFR-11:** Timeout hung external auth checks gracefully.
- **NFR-12:** Keep C++ memory footprint predictable under load.

### 3.2 Security & Privacy (NFR-13 to NFR-24)
- **NFR-13:** Store passwords only as salted cryptographic hashes.
- **NFR-14:** Enforce TLS in transit between client, app, and DB tiers.
- **NFR-15:** Use parameterized queries/prepared statements to prevent SQL injection.
- **NFR-16:** Apply least-privilege MySQL accounts for the application.
- **NFR-17:** Validate all input boundaries in C++ service layer.
- **NFR-18:** Mask sensitive fields in application logs.
- **NFR-19:** Enforce CSRF/session protections on state-changing actions.
- **NFR-20:** Restrict exam answer keys from client payloads before grading.
- **NFR-21:** Audit all grade and appeal mutations with actor ID and timestamp.
- **NFR-22:** Support configurable token TTL and rotation.
- **NFR-23:** Reject expired or malformed authorization headers.
- **NFR-24:** Comply with institutional data retention policies.

### 3.3 Reliability, Availability & Recovery (NFR-25 to NFR-35)
- **NFR-25:** Guarantee ACID transactions for enrollment and seat reservation.
- **NFR-26:** Ensure idempotency for exam auto-submit retries.
- **NFR-27:** Perform automated daily MySQL backups.
- **NFR-28:** Target Recovery Point Objective (RPO) <= 15 minutes for critical DBs.
- **NFR-29:** Target Recovery Time Objective (RTO) <= 1 hour.
- **NFR-30:** Isolate database failures with clear retry/circuit handling.
- **NFR-31:** Preserve referential integrity via foreign keys.
- **NFR-32:** Recover gracefully from mid-exam client disconnects.
- **NFR-33:** Maintain consistent state transitions per `Enrollment` statechart.
- **NFR-34:** Verify schema migrations before production rollout.
- **NFR-35:** Provide health-check endpoints/probes for services.

### 3.4 Maintainability, Portability & Usability (NFR-36 to NFR-55)
- **NFR-36:** Compile C++17 code with zero warnings under `-Wall -Wextra`.
- **NFR-37:** Maintain strict separation across `Presentation`, `Application`, `Domain`, and `Infrastructure`.
- **NFR-38:** Keep UML class/method names synchronized with C++ headers.
- **NFR-39:** Use UTF-8 (`utf8mb4`) across MySQL tables for Persian/English text.
- **NFR-40:** Support Linux and Windows build environments.
- **NFR-41:** Provide clear, actionable Persian/English validation messages.
- **NFR-42:** Document all public C++ interfaces and error codes.
- **NFR-43:** Keep Git history clean with Conventional Commits.
- **NFR-44:** Store Rational Rose `.mdl` as the single source of truth for UML.
- **NFR-45:** Export reproducible PNG/PDF diagrams for grading.
- **NFR-46:** Cover core domain rules with automated unit tests.
- **NFR-47:** Avoid hardcoded credentials in source or config files.
- **NFR-48:** Support deterministic seed data for local testing.
- **NFR-49:** Ensure keyboard/screen-friendly navigation in client views.
- **NFR-50:** Keep consistent date/time zone handling (UTC storage, local display).
- **NFR-51:** Version SQL schema scripts sequentially.
- **NFR-52:** Limit function cyclomatic complexity where practical.
- **NFR-53:** Provide traceability from every FR to at least one test or diagram.
- **NFR-54:** Allow graceful shutdown draining in-flight DB operations.
- **NFR-55:** Review all appeal/grade overrides via peer or admin audit trail.

---

## 4. Document Control & Glossary

### 4.1 Revision History
| Version | Date | Author / Role | Description of Changes |
| :--- | :--- | :--- | :--- |
| 0.1 | 2026-12-18 | Software Engineering Team | Initial problem statement and scope definition |
| 0.5 | 2026-12-19 | Systems Analyst | Drafted FR-01..FR-75 and NFR-01..NFR-55 baseline |
| 1.0 | 2026-12-20 | Lead Architect | Added Glossary, Business Rules, Data Dictionary, and RTM |

### 4.2 Glossary & Acronyms
| Term / Acronym | Definition |
| :--- | :--- |
| **LMS** | Learning Management System — unified platform for courses, enrollment, exams, and grades. |
| **SRS** | Software Requirements Specification aligned with IEEE Std 830. |
| **FR / NFR** | Functional Requirement / Non-Functional Requirement. |
| **RBAC** | Role-Based Access Control (`Student`, `Professor`, `Admin`). |
| **ACID** | Atomicity, Consistency, Isolation, Durability database transaction properties. |
| **Delay-C-Max** | Maximum allowable client-side UI response latency (`<= 0.1s`). |
| **Delay-S-Max** | Maximum allowable server-side processing latency (`<= 0.3s`). |
| **RTM** | Requirements Traceability Matrix linking FRs to Use Cases, Classes, and DB Tables. |

---

## 5. High-Level Architecture (Logical Layers)
The system follows a four-layer architecture matching the Rational Rose `Logical View` packages:

| Layer / Package | Responsibility | Key Technology |
| :--- | :--- | :--- |
| **Presentation** | Client UI interactions (`Delay-C-Max <= 0.1s`) and input formatting | Desktop / Web Client |
| **Application** | Use-case orchestration, RBAC checks, transaction boundaries | C++17 Services |
| **Domain** | Core entities and business rules (`User`, `Course`, `Enrollment`, `Exam`) | C++17 OO Classes |
| **Infrastructure** | Repositories, connection pooling, parameterized SQL queries | MySQL 8.x (`utf8mb4`) |

---

## 6. Core Business Rules (Academic Policy)
| Rule ID | Domain | Policy Statement |
| :--- | :--- | :--- |
| **BR-01** | Enrollment Limits | Regular students may enroll in 12–20 credits per semester; probationary students (`GPA < 12/20`) are capped at 14 credits. |
| **BR-02** | Prerequisites | A student cannot enroll in a course unless all prerequisite courses have a passing status. |
| **BR-03** | Seat Reservation | Course seat capacity is decremented atomically only when `Enrollment` transitions to `Enrolled`. |
| **BR-04** | Final Grade Formula | `Final Score = (0.30 * Midterm) + (0.50 * Final Exam) + (0.20 * Attendance/Assignments)`, scaled 0–20. |
| **BR-05** | Grade Appeals | A student may submit at most one open `GradeAppeal` per course within the published appeal window. |
| **BR-06** | Absence Threshold | Exceeding 3 unexcused absences flags the student for academic warning review. |

---

## 7. Data Dictionary (MySQL 8.x Summary)
| Table Name | Primary Key | Key Columns & Foreign Keys | Constraints / Indexes |
| :--- | :--- | :--- | :--- |
| `users` | `id` (INT) | `full_name`, `email`, `role ENUM('Student','Professor','Admin')` | `UNIQUE(email)` |
| `courses` | `id` (INT) | `code`, `title`, `credits`, `capacity`, `enrolled_count`, `professor_id -> users(id)` | `UNIQUE(code)`, `IDX(professor_id)` |
| `enrollments` | `id` (INT) | `student_id -> users(id)`, `course_id -> courses(id)`, `status`, `final_score` | `UNIQUE(student_id, course_id)`, `IDX(status)` |
| `attendance` | `id` (INT) | `enrollment_id -> enrollments(id)`, `session_date`, `status` | `UNIQUE(enrollment_id, session_date)` |
| `exams` | `id` (INT) | `course_id -> courses(id)`, `duration_min` | `IDX(course_id)` |
| `grade_appeals` | `id` (INT) | `enrollment_id -> enrollments(id)`, `reason`, `status` | `IDX(status)` |

---

## 8. Requirements Traceability Matrix (RTM)
| FR Range | Use Case(s) | UML Class(es) | MySQL Table(s) | Verification |
| :--- | :--- | :--- | :--- | :--- |
| `FR-01..FR-10` | `Login` | `User`, `AuthService` | `users` | Unit + Auth Test |
| `FR-11..FR-20` | `Admin Management` | `User`, `Student`, `Professor` | `users` | Admin CRUD Test |
| `FR-21..FR-32` | `DefineCourse` | `Course`, `Professor` | `courses` | Course Validation Test |
| `FR-33..FR-44` | `EnrollCourse`, `ValidateEnrollmentRules` | `Enrollment`, `Course` | `enrollments`, `courses` | Concurrency/ACID Test |
| `FR-45..FR-52` | `TakeAttendance` | `Attendance`, `Enrollment` | `attendance` | Attendance Report Test |
| `FR-53..FR-65` | `SubmitExam`, `GradeExam` | `Exam`, `Question`, `MCQQuestion`, `EssayQuestion` | `exams`, `enrollments` | Auto-Grade `<= 0.3s` Test |
| `FR-66..FR-75` | `SubmitAppeal`, `ResolveAppeal` | `GradeAppeal`, `Enrollment` | `grade_appeals` | Appeal Transaction Test |
