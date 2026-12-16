# CampusFix Architecture Design Decisions

This document records three key architectural decisions for **CampusFix**, detailing the driving requirements or constraints, evaluated alternatives, and accepted trade-offs.

---

## ADR-01: Modular Monolith Over Microservices

| Field | What to Write |
| :--- | :--- |
| **Decision** | Build and deploy CampusFix as a single layered modular monolith rather than separate microservices. |
| **Driven by** | Organizational Constraint (solo student developer, single-semester timeline, zero-dollar hosting budget) and **NFR-03** (Data Integrity across ticket creation and status updates). |
| **Options considered** | 1. **Layered Modular Monolith** (single deployable backend with separated internal modules)<br>2. **Microservices Architecture** (independent services for tickets, media, search, and notifications)<br>3. **Serverless Functions (FaaS)** (individual cloud functions per API route) |
| **Chosen option and reasons** | **Layered Modular Monolith** won because it keeps all domain modules (`Ticket Management Service`, `Media Upload Handler`, `Search & Filter Service`, `Notification Dispatcher`) in one codebase with shared ACID database transactions and zero inter-service network latency, allowing a single developer to build, test, and host the system for free within one semester. |
| **Trade-off accepted** | All modules must be deployed and scaled together as a single process; high traffic on photo uploads or searches cannot be scaled independently from core ticket updates. |
| **Requirements it supports** | FR-01 through FR-07, NFR-03 (Data Integrity) |

---

## ADR-02: Offload Issue Photo Storage to External Cloud Object Storage

| Field | What to Write |
| :--- | :--- |
| **Decision** | Store uploaded issue photos in an external cloud object storage bucket and save only the validated file URL and metadata in the relational database. |
| **Driven by** | **NFR-04** (Performance / File Size Limits), **NFR-01** (Mobile-First Low-Bandwidth Usability), and the free-tier database storage constraint. |
| **Options considered** | 1. **External Cloud Object Storage + Database URL Reference**<br>2. **Database BLOB Storage** (storing binary image bytes directly inside database tables)<br>3. **Local Server Filesystem Storage** (saving images to disk on the web application host) |
| **Chosen option and reasons** | **External Cloud Object Storage** won because keeping binary images out of the relational database prevents table bloat, keeps ticket queries fast on low-bandwidth campus connections, and avoids losing uploaded photos when ephemeral free-tier web containers restart. |
| **Trade-off accepted** | Adds an external network dependency during photo uploads (`UC2`) and requires managing signed/public bucket permissions and orphaned file cleanup if a ticket is rejected. |
| **Requirements it supports** | FR-02, NFR-01 (Usability/Mobile), NFR-04 (Performance/File Limits) |

---

## ADR-03: Role-Based Access Control (RBAC) Enforced at the API Gateway Middleware

| Field | What to Write |
| :--- | :--- |
| **Decision** | Centralize session verification and role permission checks (`Reporter`, `Technician`, `Administrator`) inside the `API Gateway & Auth Middleware` before requests reach domain services. |
| **Driven by** | Legal/Privacy Constraint (Kenya Data Protection Act 2019 & campus user privacy) and **NFR-02** (Security & Access Control). |
| **Options considered** | 1. **Centralized Gateway Middleware RBAC** (single enforcement point on every API route)<br>2. **Per-Service / Per-Query Inline Checks** (checking user roles inside each individual service method)<br>3. **Client-Side UI Role Hiding Only** (hiding admin/technician buttons in the browser without server enforcement) |
| **Chosen option and reasons** | **Centralized Gateway Middleware RBAC** won because every incoming HTTP request passes through one uniform security gate, eliminating the risk of a developer forgetting a permission check on a sensitive endpoint such as assigning tickets (`UC5`) or viewing reporter contact details. |
| **Trade-off accepted** | Adds a small token-verification overhead to every API call and requires keeping route-to-role permission mappings updated whenever new endpoints are added. |
| **Requirements it supports** | FR-01 through FR-07, NFR-02 (Security & RBAC) |
