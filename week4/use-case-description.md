# CampusFix Use Case Descriptions

---

## Use Case 1: Submit Maintenance Report

* **Name:** Submit Maintenance Report
* **Actor(s):** Student / Staff Reporter (Primary Actor)
* **Goal:** Allow a student or staff member to log a campus maintenance issue so that the facilities team can review and resolve it.
* **Precondition:** The reporter is logged into CampusFix with a valid university account and has identified a physical or facility issue on campus.

### Main Flow
1. **Actor:** The reporter selects the option to create a new maintenance report.
2. **System:** CampusFix displays the maintenance report form requesting issue category, building/room location, urgency level, and a written description.
3. **Actor:** The reporter fills in all required fields and submits the report.
4. **System:** CampusFix validates the submitted details, checks for existing active reports at the exact same location and category, and saves the new ticket with a status of **Open**.
5. **System:** CampusFix generates a unique ticket ID and displays a confirmation screen to the reporter.

### Alternative Flows
* **Alt Flow 1A — Missing or Incomplete Required Fields (Branches from Step 4):**
  * **4a. System:** CampusFix detects that one or more mandatory fields (such as location or description) are blank, highlights the incomplete fields, and displays an error prompt without saving the ticket.
  * **4b. Actor:** The reporter enters the missing information and resubmits the form, returning to Step 4 of the main flow.
* **Alt Flow 1B — Duplicate Active Ticket Refusal (Branches from Step 4):**
  * **4a. System:** CampusFix finds an existing **Open** or **In Progress** ticket for the same issue at the exact same location, refuses duplicate ticket creation, and displays the existing ticket ID and current status to the reporter.
  * **4b. Actor:** The reporter reviews the existing report and exits the form without creating a duplicate entry.
* **Alt Flow 1C — Attachment Upload Failure (Branches from Step 3):**
  * **3a. Actor:** The reporter attaches an unsupported file type or a photo exceeding the maximum file size limit.
  * **3b. System:** CampusFix rejects the file attachment, displays the allowed file formats and size limit, and allows the reporter to either choose another photo or submit the text report without an image.

* **Postcondition:** A new maintenance ticket with a unique ID is stored in the CampusFix database with status **Open**, linked to the reporter's account and visible on the facilities queue.

---

## Use Case 2: Assign Repair Ticket

* **Name:** Assign Repair Ticket
* **Actor(s):** Facilities Administrator (Primary Actor), Maintenance Technician (Secondary Actor)
* **Goal:** Enable a facilities administrator to review an incoming maintenance request, set its priority, and assign it to an available technician.
* **Precondition:** The facilities administrator is logged into CampusFix, and at least one maintenance ticket exists in **Open** status.

### Main Flow
1. **Actor:** The facilities administrator opens the unassigned tickets queue and selects an **Open** maintenance report.
2. **System:** CampusFix displays the full report details, location, timestamp, and a list of available maintenance technicians filtered by trade specialty.
3. **Actor:** The administrator selects an appropriate priority level (Low, Medium, High, or Urgent), chooses an available technician, and confirms the assignment.
4. **System:** CampusFix updates the ticket status from **Open** to **Assigned**, links the ticket to the selected technician's workload, and notifies both the technician and the original reporter.

### Alternative Flows
* **Alt Flow 2A — Invalid or Out-of-Scope Request Refused (Branches from Step 3):**
  * **3a. Actor:** The administrator determines that the report is spam, outside campus facilities jurisdiction, or lacks actionable details, and selects **Reject Ticket** with a mandatory reason note.
  * **3b. System:** CampusFix changes the ticket status to **Rejected**, logs the administrator's explanation, and sends a refusal notice to the reporter.
* **Alt Flow 2B — No Technician Currently Available (Branches from Step 2):**
  * **2a. System:** CampusFix indicates that all technicians in the required specialty currently have full active workloads.
  * **2b. Actor:** The administrator sets the ticket priority level and places it in the **Pending Assignment** queue until a technician clears an active job.

* **Postcondition:** The ticket status is updated to **Assigned** (or **Rejected** in Alt Flow 2A), the assigned technician and priority level are recorded in the system, and notifications have been dispatched.

---

## Use Case 3: Update Repair Progress

* **Name:** Update Repair Progress
* **Actor(s):** Maintenance Technician (Primary Actor)
* **Goal:** Allow an assigned maintenance technician to record work status updates and mark a repair as completed once fixed.
* **Precondition:** The maintenance technician is logged into CampusFix and has at least one ticket assigned to their account.

### Main Flow
1. **Actor:** The technician opens their assigned tasks list and selects an active repair ticket.
2. **System:** CampusFix displays the ticket details, location, priority, and available status transitions (**In Progress**, **On Hold**, **Resolved**).
3. **Actor:** Upon starting work, the technician updates the status to **In Progress**; after completing the repair on site, the technician enters brief resolution notes and selects **Resolved**.
4. **System:** CampusFix saves the timestamped work notes, updates the ticket status to **Resolved**, and alerts the original reporter to verify the completed repair.

### Alternative Flows
* **Alt Flow 3A — Repair Delayed Due to Missing Parts or Access (Branches from Step 3):**
  * **3a. Actor:** The technician discovers that replacement parts are out of stock or the room is locked, selects **On Hold**, and enters a note explaining the blocker.
  * **3b. System:** CampusFix sets the ticket status to **On Hold**, pauses completion timers, and flags the ticket for the facilities administrator's review.
* **Alt Flow 3B — Issue Requires Different Trade Specialty (Branches from Step 3):**
  * **3a. Actor:** After inspecting the site, the technician determines the fault requires a different specialist (for example, electrical instead of plumbing) and selects **Return for Reassignment** with inspection notes.
  * **3b. System:** CampusFix reverts the ticket status to **Open**, removes the current technician assignment, and returns the ticket to the administrator's queue.

* **Postcondition:** The ticket's current status (**In Progress**, **On Hold**, or **Resolved**) and timestamped technician notes are saved in CampusFix, and the reporter or administrator is updated accordingly.
*
