# Week 5: CampusFix Architecture and Design Rationale

## 1. System Overview

**CampusFix** is a web-based campus maintenance reporting and ticketing system that allows students and staff to report facility faults, attach photo evidence, and track repair progress from submission to verification. Its primary users are **Student / Staff Reporters**, **Facilities Administrators**, and **Maintenance Technicians**, all of whom sit outside the system boundary as external actors interacting through web interfaces. The system boundary encompasses the CampusFix web interface, application services, authentication/notification handling, and internal data storage, while relying on external institutional services (such as university single sign-on/email delivery and external cloud object storage for photo attachments) outside the core boundary.

---

## 2. Constraints

1. **Technical Constraint — Low-Bandwidth & Mobile-First Browser Support:** CampusFix must run cleanly as a lightweight web application over standard mobile data and unstable campus Wi-Fi without requiring native app installation, which restricts us from heavy client-side frameworks or large media payloads.
2. **Organizational Constraint — Solo Developer & Semester Timeline:** Because CampusFix is designed and built by one student developer within a single academic semester on a zero-dollar hosting budget, the architecture must avoid complex microservices or paid cloud infrastructure in favor of a single deployable modular monolith.
3. **Legal / Privacy Constraint — Student & Staff Data Protection:** Under university data governance and Kenya's Data Protection Act (2019), reporter identities, contact emails, and location logs must be protected from unauthorized access, forcing strict role-based access control and encrypted HTTPS transport.
4. **Standards Constraint — Web & Image Format Interoperability:** Uploaded maintenance photos and API payloads must adhere to standard web formats (JPEG/PNG/WebP under 5 MB and JSON over REST/HTTPS) so any standard browser or campus device can submit and view tickets without proprietary plugins.

---

## 5. Components

*(Sections 3 and 4 — Architecture Diagram and Pattern Choice — will be added in Commit 2.)*

| Component | Its One Job | Use Cases It Supports | Requirements It Supports (FR and NFR Numbers) |
| :--- | :--- | :--- | :--- |
| **Web Client UI** | Renders role-specific forms, ticket dashboards, and status views in the user's browser | UC1, UC2, UC3, UC4, UC5, UC6, UC7 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, NFR-01 (Usability/Mobile) |
| **API Gateway & Auth Middleware** | Validates session tokens, enforces role permissions, and routes incoming HTTP requests | UC1, UC2, UC3, UC4, UC5, UC6, UC7 | FR-01 through FR-07, NFR-02 (Security & RBAC) |
| **Ticket Management Service** | Handles ticket creation, duplicate detection, priority assignment, status transitions, and verification | UC1, UC3, UC4, UC5, UC6 | FR-01, FR-03, FR-04, FR-05, FR-06, NFR-03 (Data Integrity) |
| **Media Upload Handler** | Validates image file types/sizes and coordinates storing and retrieving issue photos | UC2 (and UC1 Alt Flow 1C) | FR-02, NFR-04 (Performance/File Limits) |
| **Search & Filter Service** | Queries and filters maintenance tickets by status, building location, priority, or category | UC3, UC7 | FR-03, FR-07, NFR-04 (Response Time) |
| **Notification Dispatcher** | Sends email/in-app status alerts when tickets are assigned, rejected, resolved, or verified | UC4, UC5, UC6 | FR-04, FR-05, FR-06, NFR-05 (Reliability) |
| **Relational Database** | Persists user roles, ticket records, status history, and technician work notes | UC1, UC3, UC4, UC5, UC6, UC7 | FR-01, FR-03, FR-04, FR-05, FR-06, FR-07, NFR-03 (Data Integrity) |
