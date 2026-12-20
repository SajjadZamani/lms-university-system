# Use Case Specifications
**Project:** University Learning Management System (LMS)  
**Version:** 1.0  
**Related Artifacts:** `docs/01-problem-statement.md`, `docs/02-srs.md`, `models/LMS_Project.mdl`

---

## 1. UC-01: EnrollCourse (Course Registration)
- **Primary Actor:** `Student`
- **Supporting Actor:** `AuthService` (session validation), `MySQL` (transactional store)
- **Related FRs / BRs:** `FR-33..FR-44`, `BR-01`, `BR-02`, `BR-03`
- **Included Use Cases:** `ValidateEnrollmentRules` (`<<include>>`)
- **Preconditions:**
  1. Student is authenticated with an active session token.
  2. Semester enrollment window is open.
- **Postconditions:**
  1. On success: an `Enrollment` record exists with status `Enrolled`, and `Course.enrolled_count` is incremented atomically.
  2. On failure: `Enrollment` is `Rejected` (or not created) and `Course.enrolled_count` remains unchanged.
- **Main Flow:**
  1. Student selects a published course offering from the catalog.
  2. System invokes `ValidateEnrollmentRules` (`<<include>>`): checks credit limits (`BR-01`), prerequisites (`BR-02`), schedule overlaps, and available seats.
  3. System starts an ACID transaction and creates `Enrollment` in `Pending` state.
  4. System transitions `Enrollment` to `Enrolled` and increments `enrolled_count`.
  5. System commits the transaction and displays confirmation to the student.
- **Alternative Flows:**
  - **A1 (Drop within window):** Student executes `DropCourse` (`<<extend>>`), transitioning `Enrolled` -> `Dropped` and decrementing `enrolled_count`.
- **Exception Flows:**
  - **E1 (Prerequisites not met):** Validation fails; `Enrollment` becomes `Rejected` with missing course codes.
  - **E2 (Schedule conflict):** Overlapping meeting slot detected; enrollment is blocked.
  - **E3 (Capacity full / race condition):** Transaction detects `enrolled_count >= capacity`; rolls back and returns `CourseCapacityException`.

---

## 2. UC-02: SubmitExam (Exam Attempt & Submission)
- **Primary Actor:** `Student`
- **Related FRs / BRs:** `FR-53..FR-62`, `BR-04`
- **Included Use Cases:** `AutoGradeMCQ` (`<<include>>`)
- **Preconditions:**
  1. Student has status `Enrolled` for the exam's course.
  2. Exam is published and current UTC time is inside the exam window.
- **Postconditions:**
  1. Student answers are persisted.
  2. MCQ questions are auto-graded (`<= 0.3s` for 50 items); essay questions are queued for `Professor`.
- **Main Flow:**
  1. Student starts the exam and receives questions (without answer keys).
  2. System saves incremental answers during the attempt.
  3. Student submits the exam before the timer expires.
  4. System executes `AutoGradeMCQ` (`<<include>>`) and computes the MCQ score.
  5. If essay questions exist, system queues them for `GradeExam`; otherwise marks the attempt ready for composite calculation.
- **Exception Flows:**
  - **E1 (Timer expired):** System triggers idempotent auto-submit using the last saved answers.
  - **E2 (Client disconnect):** Incremental saves preserve progress; student can reconnect within the remaining window.

---

## 3. UC-03: ResolveAppeal (Grade Appeal Resolution)
- **Primary Actor:** `Professor` (secondary/escalation: `Admin`)
- **Related FRs / BRs:** `FR-66..FR-75`, `BR-04`, `BR-05`
- **Extended From:** `ViewFinalGrade` (`<<extend>>` via `SubmitAppeal`)
- **Preconditions:**
  1. Final grades are published.
  2. A `GradeAppeal` exists in `Pending` status within the appeal window.
- **Postconditions:**
  1. `GradeAppeal` status becomes `Accepted` or `Rejected` with decision note and timestamp.
  2. If `Accepted`, `Enrollment.final_score` is updated atomically and an immutable audit entry is recorded.
- **Main Flow:**
  1. Professor opens the list of `Pending` appeals for their course.
  2. Professor inspects the student's justification, exam/attendance records, and decision notes.
  3. Professor selects `Accepted` or `Rejected` and submits the resolution.
  4. System executes an ACID transaction: updates `GradeAppeal`, recalculates `final_score` (if accepted), and writes the audit log.
- **Exception Flows:**
  - **E1 (Appeal window closed):** Submission/resolution is rejected with a policy error.
  - **E2 (Concurrent decision):** Optimistic/DB lock prevents double-resolving the same appeal.
