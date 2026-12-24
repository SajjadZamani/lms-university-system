# Activity Diagram Specifications
**Project:** University Learning Management System (LMS)  
**Deliverable:** Item 5 — Activity Diagrams  
**Reference Model:** `models/LMS_Project.mdl`  
**Exports:** `docs/diagrams-export/05-activity-diagram-ACT-ExamAndAppealFlow.jpg` , `docs/diagrams-export/05-activity-diagram-ACT-EnrollCourse.jpg`

---

## 1. ACT_EnrollCourse
- **Trigger:** Student submits an enrollment request for a published course.
- **Partitions (Swimlanes):** `Student`, `ApplicationService`, `MySQL`.
- **Critical Guards & ACID Boundary:**
  - Validates active session and open enrollment window (`FR-02`, `FR-14`).
  - Executes `ValidateEnrollmentRules` for credit limits (`BR-01`), prerequisites (`BR-02`), and schedule overlaps (`FR-34..FR-36`).
  - Uses **Fork/Join** inside an ACID transaction to check `capacity > enrolled_count` (`BR-03`) and create `Enrollment(Pending)`.
  - Rolls back seat changes and raises `CourseCapacityException` when no seat is available; otherwise increments `enrolled_count`, sets `Enrolled`, and commits.
- **Latency Target:** `Delay-S-Max <= 0.3s` (`NFR-02`).

---

## 2. ACT_ExamAndAppealFlow
- **Trigger:** Student starts/submits an exam; optional post-publication appeal flow.
- **Partitions (Swimlanes):** `Student`, `ApplicationService`, `Professor`, `MySQL`.
- **Critical Guards & Audit Boundary:**
  - Permits exam start only for `Enrolled` students within the active exam window (`FR-56`).
  - Persists incremental draft answers (`FR-57`) and supports idempotent auto-submit on timer expiration (`FR-58`).
  - Executes `AutoGradeMCQ` within the `NFR-05` budget (`<= 0.3s` for 50 items) and routes `EssayQuestion` items to the professor queue (`FR-60`, `FR-61`).
  - Computes the composite score (`BR-04`) and publishes the final grade (`FR-63`).
  - Optional appeal branch: `SubmitAppeal` creates `GradeAppeal(Pending)`; `Accepted` resolutions update `Enrollment.final_score` atomically and append an immutable audit log entry (`FR-71`, `FR-75`).
