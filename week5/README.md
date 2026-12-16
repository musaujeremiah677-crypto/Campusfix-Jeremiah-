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

---

## 6. Non-Functional Requirements to Decisions

| NFR ID | Non-Functional Requirement Summary | Supporting Architectural Decision(s) | How It Is Supported |
| :--- | :--- | :--- | :--- |
| **NFR-01** | **Usability & Mobile-First Access:** Pages and forms must load cleanly on mobile browsers over low-bandwidth campus connections. | **Layered Modular Monolith** (`Web Client UI`) & **ADR-02** (External Cloud Object Storage) | Serves lightweight HTML/CSS/JSON views without heavy client frameworks and stores compressed image URLs externally so ticket lists load fast. |
| **NFR-02** | **Security & Role-Based Access Control:** Only authorized users may view, assign, or update tickets according to their campus role. | **ADR-03** (Centralized Gateway Middleware RBAC) & HTTPS transport | `API Gateway & Auth Middleware` validates every session token and enforces role permissions (`Reporter`, `Technician`, `Administrator`) before any business logic runs. |
| **NFR-03** | **Data Integrity & Auditability:** Ticket states, assignments, and technician work notes must not be lost or left half-updated. | **ADR-01** (Modular Monolith with `Relational Database`) | Single-database ACID transactions ensure ticket creation, status transitions (`UC5`, `UC6`), and reporter verification (`UC4`) commit atomically with full history. |
| **NFR-04** | **Performance & Attachment Limits:** Ticket searches must return promptly and image uploads must enforce safe file limits (≤ 5 MB). | **ADR-02** (Offloaded Object Storage) & dedicated `Search & Filter Service` / `Media Upload Handler` | `Media Upload Handler` rejects oversized or invalid files before storage, while `Search & Filter Service` uses indexed database columns (`status`, `location`, `priority`) for fast filtering (`UC7`). |
| **NFR-05** | **Notification Reliability:** Stakeholders should receive timely updates when tickets are assigned, resolved, or disputed. | `Notification Dispatcher` decoupled from core ticket writes (via external SMTP gateway) | `Ticket Management Service` commits the state change first and triggers `Notification Dispatcher` asynchronously so a slow external email server never blocks a user's ticket save. |

---

## 7. Risks and Limits

1. **Single Point of Failure in the Monolith & Database:** Because all backend modules run inside one deployable application connected to a single `Relational Database`, an unhandled runtime crash or database outage makes the entire CampusFix system unavailable until restarted.
2. **External Service Dependencies (SSO, Object Storage, SMTP):** Relying on third-party/university services for login verification, photo storage, and email alerts means an external outage or expired API key degrades login (`UC1`–`UC7`), photo uploads (`UC2`), or email alerts (`UC4`–`UC6`).
3. **No Offline Queueing Left Out Due to Semester Constraints:** To stay within a single-semester solo-developer budget, CampusFix does not include local browser offline sync (Service Workers/IndexedDB); if a student loses campus Wi-Fi mid-submission, they must retry once connectivity returns.

---

## 8. If Things Change

### Scenario A: Ten Times as Many Users (Campus-Wide Peak Surge)
* **What Changes:**
  * The single-instance monolith behind `API Gateway & Auth Middleware` would be scaled horizontally into multiple stateless web/API instances behind a load balancer, and `Notification Dispatcher` would move onto a background job queue (such as Redis/BullMQ) so burst email alerts do not slow down ticket submissions.
  * `Search & Filter Service` and `Relational Database` would add read replicas and stricter query caching for frequent status checks (`UC3`, `UC7`).
* **What Stays the Same & Why:**
  * `Web Client UI` contracts, RBAC permission rules in `API Gateway & Auth Middleware`, and external `Cloud Object Storage` stay unchanged because image delivery is already offloaded and stateless HTTP/JSON routes work identically across multiple instances.

### Scenario B: Adding SMS / WhatsApp Alerts Alongside Email
* **What Changes:**
  * `Notification Dispatcher` is updated to support a multi-channel adapter interface (routing urgent alerts to an external SMS/WhatsApp API alongside the existing `Email / SMTP Gateway`), and `Web Client UI` plus `Relational Database` add a user notification-preference field.
* **What Stays the Same & Why:**
  * `Ticket Management Service`, `Media Upload Handler`, `Search & Filter Service`, and `API Gateway & Auth Middleware` stay completely unchanged because `Ticket Management Service` only emits a generic status-change event to `Notification Dispatcher` without caring which external delivery channel sends the message.
