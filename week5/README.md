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

## 3. The Architecture Diagram

![CampusFix Layered Modular Monolith Architecture](./architecture-diagram.png)

*(Source code available in [`architecture-diagram.md`](./architecture-diagram.md).)*

---

## 4. Pattern Choice

| Field | Content |
| :--- | :--- |
| **Pattern** | **Layered Modular Monolith** (3-Tier Presentation, Application/Service, and Data Layers) |
| **How it appears in my design** | The system is organized into three horizontal layers inside a single deployable backend: a **Presentation Layer** (`Web Client UI`), an **Application & Business Logic Layer** (`API Gateway & Auth Middleware`, `Ticket Management Service`, `Media Upload Handler`, `Search & Filter Service`, `Notification Dispatcher`), and a **Data & Persistence Layer** (`Relational Database`), communicating with external systems via clean adapters. |
| **Why it fits my requirements and constraints** | A solo developer building CampusFix within one semester on a zero-dollar hosting budget cannot afford the operational overhead of distributed containers or message brokers. Grouping domain logic into distinct internal modules within one layered application satisfies all functional workflows (`UC1`–`UC7`), keeps mobile payloads lightweight, and enforces strict RBAC at the gateway layer. |
| **Advantages I am relying on** | Fast development and debugging in a single codebase, simple one-step deployment, ACID database transactions across ticket creation and status updates, and clear separation of concerns between UI, business rules, and storage. |
| **Disadvantages I am accepting** | All internal modules scale together as a single unit rather than independently, and an unhandled crash in one module could affect the whole application process if not caught cleanly. |
| **One alternative I considered and why I rejected it** | **Microservices Architecture** — rejected because splitting ticket, media, search, and notification modules into separate network services would introduce network latency, distributed transaction complexity, and multi-server hosting costs that violate our solo-developer, single-semester, zero-budget constraints. |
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
