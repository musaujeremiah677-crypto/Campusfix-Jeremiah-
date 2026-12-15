# Week 4: CampusFix Use Case Model

This folder contains the **Use Case Model** artifacts for **CampusFix**, building on the project overview and requirements baseline to define user interactions, core workflows, and requirement traceability.

---

## Artifacts in `week4/`

* **`use-case-diagram.txt`** — PlantUML source code defining the `CampusFix` system boundary, 3 actors (`Student / Staff Reporter`, `Maintenance Technician`, `Facilities Administrator`), and 7 use cases (`UC1`–`UC7`).
* **`use-case-diagram.png`** — Rendered visual use case diagram generated from the PlantUML specification.
* **`use-case-description.md`** — Detailed specifications for three core use cases (`Submit Maintenance Report`, `Assign Repair Ticket`, and `Update Repair Progress`), including preconditions, alternating actor/system main flows, alternative/exception flows (including validation, duplicate/out-of-scope refusals, and blockers), and postconditions.
* **`traceability.md`** — Forward and reverse traceability mapping between functional requirements, actors, and use cases, plus a coverage check for orphan requirements and unmapped use cases.

---

## Key Modeling Highlights

* **Actors & Responsibilities:**
  * **Student / Staff Reporter:** Submits maintenance reports, attaches issue photos, tracks report status, and verifies completed repairs.
  * **Facilities Administrator:** Reviews incoming requests, sets priority, assigns available technicians (or rejects invalid/out-of-scope tickets), and filters requests.
  * **Maintenance Technician:** Updates repair progress (`In Progress`, `On Hold`, `Resolved`), logs work notes, and filters assigned requests.
* **Exception & Refusal Handling:** Core flows explicitly account for missing fields, duplicate active reports, unsupported attachments, unavailable technicians, out-of-scope tickets, missing parts/access holds, and trade reassignments.

---

## Reflection

Working through the diagram, detailed step-by-step descriptions, and traceability matrix helped surface edge cases early—such as preventing duplicate tickets for the same ongoing issue and handling tickets that need a different trade specialty or get rejected as out of scope. Mapping each use case back to requirements also made it clear how the system boundary separates reporter actions, administrator triage, and technician execution.
