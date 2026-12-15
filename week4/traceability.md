# CampusFix Week 4 Requirements Traceability

This document maps the Week 4 use case model (diagram, detailed descriptions, and actors) against the functional requirements for **CampusFix**, including coverage checks for orphan requirements and unmapped use cases.

---

## 1. Functional Requirements to Use Case Matrix

| SRS Req ID | Functional Requirement Summary | Primary Actor(s) | Mapped Use Case(s) | Detailed Description? |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | Submit a new maintenance report with issue category, location, urgency, and description | Student / Staff Reporter | **UC1:** Submit Maintenance Report | Yes (Main + 3 Alt Flows) |
| **FR-02** | Attach photo evidence of a maintenance issue to a report | Student / Staff Reporter | **UC2:** Upload Issue Photo *(also referenced in UC1 Alt Flow 1C)* | Referenced in UC1 |
| **FR-03** | View and track real-time status updates of submitted maintenance reports | Student / Staff Reporter | **UC3:** Track Report Status | Diagram & Summary |
| **FR-04** | Confirm or dispute that a marked-completed repair has been satisfactorily resolved | Student / Staff Reporter | **UC4:** Verify Completed Repair | Diagram & Summary |
| **FR-05** | Review open reports, set priority levels, assign technicians, or reject invalid requests | Facilities Administrator | **UC5:** Assign Repair Ticket | Yes (Main + 2 Alt Flows) |
| **FR-06** | Update repair progress status (In Progress, On Hold, Resolved) and log work notes | Maintenance Technician | **UC6:** Update Repair Progress | Yes (Main + 2 Alt Flows) |
| **FR-07** | Filter and search maintenance requests by status, location, priority, or category | Facilities Administrator, Maintenance Technician | **UC7:** Filter Maintenance Requests | Diagram & Summary |

---

## 2. Reverse Traceability (Use Cases & Actors to Requirements)

* **UC1 — Submit Maintenance Report** ← Traces to **FR-01** (and supports **FR-02** attachment handling)
* **UC2 — Upload Issue Photo** ← Traces to **FR-02**
* **UC3 — Track Report Status** ← Traces to **FR-03**
* **UC4 — Verify Completed Repair** ← Traces to **FR-04**
* **UC5 — Assign Repair Ticket** ← Traces to **FR-05**
* **UC6 — Update Repair Progress** ← Traces to **FR-06**
* **UC7 — Filter Maintenance Requests** ← Traces to **FR-07**

### Actor Coverage Check
* **Student / Staff Reporter:** Associated with `UC1`, `UC2`, `UC3`, and `UC4`.
* **Facilities Administrator:** Associated with `UC5` and `UC7`.
* **Maintenance Technician:** Associated with `UC6` and `UC7`.

---

## 3. Coverage & Gap Analysis

* **Orphan Functional Requirements:** **None (`0`).** Every functional requirement (`FR-01` through `FR-07`) maps to at least one use case in the Week 4 use case diagram.
* **Unmapped Use Cases:** **None (`0`).** All seven use cases (`UC1` through `UC7`) trace back to a defined functional requirement and have at least one connected actor.
* **Alignment Note:** If your `week3/srs-draft.md` numbers its functional requirements differently (for example, `FR1`–`FR8` or grouped by module), update the `SRS Req ID` column in Section 1 and the IDs in Section 2 to match your exact Week 3 wording.
*
