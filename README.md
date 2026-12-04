# Project Status Information System

A web-based academic project tracking and management system built with Java and MySQL. It streamlines communication between students, faculty project guides, and administrators by centralizing project allocations, status updates, and inquiry handling.

---

## Key Features

* **Role-Based Access:** Separate workflows for Students, Project Guides, and Administrators.
* **Guide Allocation:** Assigns students to faculty project guides (`assign` mapping).
* **Guide Registration & Approval:** Allows faculty guides to register with department details and profile photos, subject to admin approval (`pending` / `Accepted`).
* **Project Progress & Status Tracking:** Enables quick sharing and monitoring of project milestones and submission statuses.
* **Contact & Inquiry Portal:** Captures feedback and support queries from users with timestamps.

---

## Tech Stack

* **Backend:** Java (JDBC, Servlets / JSP)
* **Frontend:** HTML, CSS, JavaScript
* **Database:** MySQL (v8.0+)
* **Server:** Apache Tomcat

---

## Database Setup (`projectstatus.sql`)

The repository includes `projectstatus.sql` (exported from SQLyog) along with `Schema.htm` for database reference.

### 1. Import the Database

**Using MySQL Command Line:**
```bash
mysql -u root -p < projectstatus.sql
