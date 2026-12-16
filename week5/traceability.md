# CampusFix Week 5 Architecture Traceability

This document verifies bidirectional traceability across **CampusFix** components, Week 4 use cases (`UC1`–`UC7`), and Week 3 functional and non-functional requirements (`FR-01`–`FR-07`, `NFR-01`–`NFR-05`).

---

## Part A: Component to Requirements and Use Cases

Every internal component in the architecture diagram traces to at least one use case and requirement. No orphan or unmotivated components exist.

| Component | Supported Use Cases | Supported Requirements (FR & NFR) | Architectural Justification |
| :--- | :--- | :--- | :--- |
| **Web Client UI** | UC1, UC2, UC3, UC4, UC5, UC6, UC7 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, NFR-01 | Provides lightweight mobile/desktop interfaces for all three external actors |
| **API Gateway & Auth Middleware** | UC1, UC2, UC3, UC4, UC5, UC6, UC7 | FR-01 through FR-07, NFR-02 | Authenticates sessions, enforces RBAC rules, and routes requests to internal modules |
| **Ticket Management Service** | UC1, UC3, UC4, UC5, UC6 | FR-01, FR-03, FR-04, FR-05, FR-06, NFR-03 | Owns ticket lifecycle rules, duplicate prevention, priority triage, and verification |
| **Media Upload Handler** | UC2 *(and UC1 Alt Flow 1C)* | FR-02, NFR-01, NFR-04 | Validates image formats/sizes (≤ 5 MB) and manages external object storage links |
| **Search & Filter Service** | UC3, UC7 | FR-03, FR-07, NFR-04 | Executes indexed status, category, priority, and location queries quickly |
| **Notification Dispatcher** | UC4, UC5, UC6 | FR-04, FR-05, FR-06, NFR-05 | Sends timely status alerts via email/in-app channels when ticket states change |
| **Relational Database** | UC1, UC3, UC4, UC5, UC6, UC7 | FR-01, FR-03, FR-04, FR-05, FR-06, FR-07, NFR-03 | Persists structured ticket data, audit history, user roles, and work notes with ACID integrity |

---

## Part B: Use Case to Component Coverage

Every use case from the Week 4 diagram (`UC1`–`UC7`) is handled by a concrete chain of components.

| Use Case ID | Use Case Name | Primary Actor | Handling Components | Status |
| :--- | :--- | :--- | :--- | :--- |
| **UC1** | Submit Maintenance Report | Student / Staff Reporter | `Web Client UI` → `API Gateway & Auth Middleware` → `Ticket Management Service` → `Relational Database` *(+ `Media Upload Handler` if photo attached)* | Covered |
| **UC2** | Upload Issue Photo | Student / Staff Reporter | `Web Client UI` → `API Gateway & Auth Middleware` → `Media Upload Handler` → `Relational Database` *(and External Cloud Object Storage)* | Covered |
| **UC3** | Track Report Status | Student / Staff Reporter | `Web Client UI` → `API Gateway & Auth Middleware` → `Search & Filter Service` / `Ticket Management Service` → `Relational Database` | Covered |
| **UC4** | Verify Completed Repair | Student / Staff Reporter | `Web Client UI` → `API Gateway & Auth Middleware` → `Ticket Management Service` → `Relational Database` & `Notification Dispatcher` | Covered |
| **UC5** | Assign Repair Ticket | Facilities Administrator | `Web Client UI` → `API Gateway & Auth Middleware` → `Ticket Management Service` → `Relational Database` & `Notification Dispatcher` | Covered |
| **UC6** | Update Repair Progress | Maintenance Technician | `Web Client UI` → `API Gateway & Auth Middleware` → `Ticket Management Service` → `Relational Database` & `Notification Dispatcher` | Covered |
| **UC7** | Filter Maintenance Requests | Facilities Administrator, Maintenance Technician | `Web Client UI` → `API Gateway & Auth Middleware` → `Search & Filter Service` → `Relational Database` | Covered |

### Coverage Summary
* **Unmapped Components:** `0` — all 7 internal components support active use cases and requirements.
* **Unhandled Use Cases:** `0` — all 7 Week 4 use cases trace cleanly from UI entry to persistence/notification.
*
