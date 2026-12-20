# University Learning Management System (LMS)

This repository contains object-oriented analysis and design artifacts (aligned with **IEEE Std 830** and **UML 2.x**), the **IBM Rational Rose (`.mdl`)** model file, forward-engineered **C++17** core classes, and **MySQL 8.x** database scripts.

## Repository Structure
- `docs/`: Analytical documents (problem statement, SRS, use case specifications, traceability matrix) and exported diagram images (`diagrams-export/`).
- `models/`: Reference Rational Rose project file (`LMS_Project.mdl`).
- `src/`: C++17 implementation across `domain`, `application`, and `infrastructure` layers.
- `database/`: MySQL DDL (`01_schema.sql`) and seed scripts (`02_seed_data.sql`).
- `tests/`: Unit tests for business rules and domain logic.

## 13-Item Deliverable Checklist
1. Problem statement document (`docs/01-problem-statement.md`)
2. Software Requirements Specification — SRS (`docs/02-srs.md`)
3. Use Case Diagram
4. Use Case documentation and scenarios (`docs/03-use-case-specifications.md`)
5. Activity Diagram
6. Sequence Diagram
7. Collaboration Diagram
8. Statechart Diagram
9. Class Diagram
10. Package Diagram
11. Component Diagram
12. Deployment Diagram
13. Rational Rose project file (`models/LMS_Project.mdl`)

## Prerequisites
- **Modeling:** IBM Rational Rose
- **Compiler:** C++17-capable compiler (GCC, Clang, or MSVC)
- **Database:** MySQL Server 8.x

## Progress
- [x] Initialize Git repository structure and `.gitignore`
- [x] Draft problem statement (`01-problem-statement.md`)
- [x] Complete SRS (`02-srs.md`)
- [ ] Build full UML model in Rational Rose (`LMS_Project.mdl`)
- [ ] Generate and refine C++17 classes and MySQL DDL scripts

## License
This project is licensed under the **MIT License**. See the `LICENSE` file for details.
