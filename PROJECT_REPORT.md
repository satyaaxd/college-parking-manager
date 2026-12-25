# College Parking Manager - Project Report

**Project Title:** College Parking Manager (Smart Campus Parking Management System)  
**Course Domain:** Java Programming & Database Management Systems (DBMS)  
**Technology Stack:** Java 17+, Java Swing, MySQL 8.0, JDBC, Maven  
**Architecture:** Model-View-Controller (MVC) with Data Access Object (DAO) Pattern  

---

## 1. Problem Statement

College campuses face severe vehicular congestion due to an increasing number of two-wheelers and four-wheelers owned by students, faculty, and visiting administrative staff. Traditional manual parking logbooks suffer from several critical shortcomings:

1. **Slow Ingress and Egress:** Security guards manually record registration numbers in paper registers, creating long queues at campus entry gates.
2. **Inaccurate Occupancy Data:** Manual systems cannot tell drivers if slots are open in advance, causing students to circle parking lots and arrive late to classes.
3. **Double Entry & Unauthorized Parking:** Paper records fail to detect if an unregistered vehicle enters or if a vehicle records multiple entries without exiting.
4. **Data Loss & Lack of Auditability:** Physical records are easily damaged or misplaced, making it impossible to audit past parking sessions, track peak hours, or enforce campus safety protocols.

---

## 2. Project Objectives

The primary objective of **College Parking Manager** is to deliver a reliable, automated, desktop-based campus parking management solution that demonstrates:
- Core **Java Object-Oriented Programming (OOP)** principles.
- **Relational Database Design** using MySQL.
- **JDBC Database Connectivity** with safe `PreparedStatement` queries and ACID transaction management.
- A **modern, responsive Java Swing user interface** with visual parking bays and real-time statistics.

---

## 3. System Architecture

The application is structured following the **MVC (Model-View-Controller)** architectural pattern with clean layer separation:

```
+-------------------------------------------------------+
|                     PRESENTATION                      |
|  Java Swing Modern UI (LoginFrame, DashboardFrame,   |
|   VehicleRegistrationPanel, ParkingEntryExitPanel,    |
|   ParkingSlotPanel, HistoryPanel, SearchReportPanel)   |
+-------------------------------------------------------+
                           |
                           v
+-------------------------------------------------------+
|                    BUSINESS LOGIC                     |
|  Service Layer (ParkingService, RegistrationService,  |
|               AuthenticationService)                  |
|  - Validations (ValidationUtil)                       |
|  - ACID Transactions (commit / rollback)              |
|  - Password Hashing (PasswordUtil SHA-256)            |
+-------------------------------------------------------+
                           |
                           v
+-------------------------------------------------------+
|                  DATA ACCESS LAYER                    |
|  DAO Layer (UserDAO, VehicleDAO, ParkingSlotDAO,      |
|           ParkingSessionDAO, AdminDAO)                |
|  - PreparedStatements, Try-With-Resources             |
|  - Pessimistic Concurrency Locking (FOR UPDATE)       |
+-------------------------------------------------------+
                           |
                           v
+-------------------------------------------------------+
|                    DATABASE LAYER                     |
|  MySQL 8.0 Engine (college_parking)                   |
|  - users, vehicles, parking_slots, parking_sessions,  |
|    admins                                             |
+-------------------------------------------------------+
```

### Layer Breakdown
1. **Model Layer (`com.college.parking.model`):** Encapsulates entities (`User`, `Vehicle`, `ParkingSlot`, `ParkingSession`, `Admin`) with private fields, getters, setters, and typesafe enumerations (`UserType`, `VehicleType`, `SlotStatus`, `SessionStatus`).
2. **DAO Layer (`com.college.parking.dao`):** Contains pure SQL queries using `PreparedStatement` and `try-with-resources`. No UI components touch SQL directly.
3. **Service Layer (`com.college.parking.service`):** Contains business rules and transaction orchestration (`setAutoCommit(false)`, `commit()`, `rollback()`).
4. **UI Layer (`com.college.parking.ui`):** Modern Java Swing interface styled with FlatLaf, custom components (`StatCard`, `SlotCard`, `ModernButton`, `ModernCard`), and background workers (`SwingWorker`) to prevent UI freezing.

---

## 4. Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    USERS ||--o{ VEHICLES : "owns"
    VEHICLES ||--o{ PARKING_SESSIONS : "participates in"
    PARKING_SLOTS ||--o{ PARKING_SESSIONS : "hosts"
    ADMINS {
        int admin_id PK
        string username UK
        string password_hash
        timestamp created_at
    }

    USERS {
        int user_id PK
        string full_name
        string college_id UK
        string department
        string phone
        string user_type "STUDENT | STAFF"
        timestamp created_at
    }

    VEHICLES {
        int vehicle_id PK
        int user_id FK
        string registration_number UK
        string vehicle_type "BIKE | SCOOTER | CAR"
        timestamp created_at
    }

    PARKING_SLOTS {
        int slot_id PK
        string slot_number UK
        string status "AVAILABLE | OCCUPIED | MAINTENANCE"
        timestamp created_at
    }

    PARKING_SESSIONS {
        int session_id PK
        int vehicle_id FK
        int slot_id FK
        datetime entry_time
        datetime exit_time
        string session_status "ACTIVE | COMPLETED"
    }
```

---

## 5. Database Normalization Analysis

The database schema is designed in accordance with relational normalization principles:

### First Normal Form (1NF)
- All table attributes are atomic. There are no repeating groups or multi-valued attributes (e.g., each phone number, user name, and registration number holds an individual scalar value).
- Every table defines a distinct primary key (`user_id`, `vehicle_id`, `slot_id`, `session_id`, `admin_id`).

### Second Normal Form (2NF)
- The schema is in 1NF and contains no composite primary keys.
- Every non-key column is fully functionally dependent on the table's primary key, eliminating partial functional dependencies.

### Third Normal Form (3NF)
- The schema is in 2NF and contains no transitive dependencies (i.e., non-key attributes do not depend on other non-key attributes).
- For example, owner information (`full_name`, `department`, `college_id`) is stored strictly in `users`. The `vehicles` table stores only the `user_id` foreign key rather than duplicating user attributes, and `parking_sessions` references only `vehicle_id` and `slot_id`.

---

## 6. Key Features and Implementation Highlights

### 6.1 Administrator Authentication
- Secure authentication using **SHA-256 hashing** (`PasswordUtil.java`).
- Pre-seeded admin credentials: `username: admin`, `password: admin123`.

### 6.2 Live Dashboard with Visual Parking Bay Layout
- Displays aggregate metrics: **Total Slots**, **Available Slots**, **Occupied Slots**, and **Active Parked Vehicles**.
- Real-time visual parking grid showing individual slot cards (A01 to A10, B01 to B10) with dynamic status badges:
  - 🟢 **Green:** Available for assignment
  - 🔴 **Red:** Occupied (displays parked vehicle registration number)
  - 🟠 **Orange:** Under maintenance
- Real-time recent movement table showing the latest vehicle check-ins and check-outs.

### 6.3 Student & Staff Vehicle Registration
- Comprehensive registration form supporting both Students and Staff across different vehicle categories (**Car**, **Bike**, **Scooter**).
- **Validation Engine (`ValidationUtil.java`):**
  - Enforces valid 10-digit phone numbers.
  - Formats vehicle registration plates to uppercase standard format.
  - Rejects duplicate College IDs and duplicate vehicle plate numbers.
- Live searchable `JTable` with edit and delete capabilities.

### 6.4 Transactional Vehicle Entry (Check-In)
- **Automatic Slot Assignment:** Automatically finds the first available parking bay.
- **Pessimistic Concurrency Locking:** Executes `SELECT ... FOR UPDATE` within an active transaction to guarantee safe allocation during concurrent vehicle entries.
- **Double-Entry Prevention:** Verifies whether the vehicle already has an `ACTIVE` session and blocks duplicate entry.
- **ACID Guarantee:** The parking slot status update and session creation execute atomically in a single transaction; failure on either step results in an automatic rollback.

### 6.5 Transactional Vehicle Exit (Check-Out)
- Quickly finds active parking sessions by vehicle registration number.
- Records `exit_time` and computes the exact parked duration.
- Marks the session as `COMPLETED` and releases the allocated slot back to `AVAILABLE`.
- Immediately refreshes the dashboard and parking layout.

### 6.6 Search, Reports, and Historical Logs
- Searchable history log supporting multi-criteria filtering:
  - Keyword search (Plate Number, Owner Name, College ID, Department).
  - Vehicle Type filter (Bike, Scooter, Car).
  - Session Status filter (Active, Completed).
  - Date filter (YYYY-MM-DD).
- Graphical and tabular analytics:
  - All-time session counts and today's session counts.
  - Vehicle type distribution.
  - Top utilized parking slots (turnover frequency).

---

## 7. Security and Concurrency Architecture

1. **SQL Injection Prevention:** 100% of SQL statements utilizing user input are executed via `java.sql.PreparedStatement` with parameterized placeholders (`?`).
2. **Credential Protection:** Administrator passwords are stored strictly as SHA-256 cryptographic hashes; no plaintext passwords exist in the database.
3. **Connection Configuration:** Database URL and credentials are abstracted into `application.properties` rather than hardcoded in source files.
4. **Pessimistic Row Locking:** `SELECT ... FOR UPDATE` prevents race conditions where two simultaneous entries might attempt to claim the same parking bay.
5. **UI Thread Safety:** All JDBC transactions are dispatched via `SwingWorker` threads, keeping the Swing Event Dispatch Thread (EDT) responsive and fluid.

---

## 8. Verification and Test Results

The system was verified against a comprehensive headless integration suite (`WorkflowVerificationTest.java`) and interactive Swing execution:

| Test Case | Scenario Description | Expected Outcome | Result |
|---|---|---|---|
| TC-01 | Database Connectivity | Valid connection to MySQL 8.0 | PASSED ✓ |
| TC-02 | Admin Authentication | `admin / admin123` succeeds; invalid password fails | PASSED ✓ |
| TC-03 | Member & Vehicle Registration | Student & Car created in single transaction | PASSED ✓ |
| TC-04 | Duplicate ID & Plate Check | System rejects duplicate College ID & Plate | PASSED ✓ |
| TC-05 | Vehicle Entry & Slot Assignment | Vehicle allocated slot A02; slot marked OCCUPIED | PASSED ✓ |
| TC-06 | Duplicate Entry Prevention | Already-parked vehicle rejected on re-entry | PASSED ✓ |
| TC-07 | Vehicle Exit & Slot Release | Slot A02 freed to AVAILABLE; session COMPLETED | PASSED ✓ |
| TC-08 | Dashboard Stats & History Log | Real-time counts and historical log verified | PASSED ✓ |

---

## 9. Conclusion

The **College Parking Manager** successfully delivers a robust, responsive, and visually modern parking management system tailored for academic evaluation. By combining clean Java OOP design patterns (MVC, DAO, Service orchestration), safe JDBC database practices, and a responsive Swing user interface, the project serves as an exemplary college project suitable for high-scoring demonstration and viva evaluation.
