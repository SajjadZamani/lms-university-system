# Project Problem Statement
**Project:** University Learning Management System (LMS)  
**Version:** 1.0  
**Date:** 2026-12-20  
**Reference Standards:** IEEE Std 830 / UML 2.x

---

## 1. Introduction and Problem Description
Universities manage recurring academic workflows each semester—including course definition, course registration/enrollment, attendance tracking, multiple-choice and essay exams, grade recording, and student grade appeals. When these workflows are split across disconnected tools or manual processes, they introduce human error in prerequisite and schedule validation, ambiguity in grade/appeal states, reporting friction, and slowdowns during peak enrollment windows.

This project analyzes, designs, and documents a unified LMS in **IBM Rational Rose** and prepares a forward-engineering baseline using **C++17** and **MySQL 8.x**.

---

## 2. Core Objectives
1. Consolidate student, instructor, and administrator workflows into a coherent object-oriented model.
2. Automate key business rules such as prerequisite checks, course capacity enforcement, and automatic multiple-choice grading.
3. Make lifecycle transitions explicit for `Enrollment` and `GradeAppeal`.
4. Maintain consistency across behavioral, structural, and dynamic UML diagrams with support for forward engineering to C++ and SQL.

---

## 3. Stakeholders and Actors
- **Student:** Enrolls in courses, views schedules and grades, takes exams, and submits grade appeals.
- **Professor:** Defines and updates courses, records attendance, creates and grades exams, and reviews/resolves appeals.
- **Admin:** Manages users, role-based access control (RBAC), semester settings, and system-wide reports.
- **AuthService:** Handles authentication verification and session tokens.

---

## 4. Scope

### 4.1 In-Scope
- User account management and role-based access control (RBAC).
- Course creation, capacity management, and scheduling.
- Enrollment workflow with prerequisite, schedule-conflict, and capacity checks.
- Online attendance tracking and reporting per session.
- Exams supporting multiple-choice (auto-graded) and essay (instructor-graded) questions.
- Final grade publication and end-to-end grade appeal submission/resolution.

### 4.2 Out-of-Scope
- Tuition payment gateways and university accounting/billing.
- Live video conferencing and real-time media streaming infrastructure.
- AI-generated exam questions.
- Biometric authentication.

---

## 5. Assumptions and Constraints
- **Naming Consistency:** Class, method, and attribute names remain aligned across the SRS, Rational Rose diagrams, C++ code, and MySQL tables.
- **Target Requirements Scale:** The SRS structure supports **70–120 Functional Requirements (FR)** and **50–70 Non-Functional Requirements (NFR)**.
- **Latency Targets:**
  - Server-side maximum delay: `Delay-S-Max <= 0.3s`
  - Client-side maximum delay: `Delay-C-Max <= 0.1s`
- **Technical Stack:** Object-oriented C++17 core logic backed by MySQL 8.x with ACID transactions.
