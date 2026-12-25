# College Parking Manager - Comprehensive User Guide

> **System:** College Parking Manager (Smart Campus Vehicle Administration System)  
> **Target Audience:** Campus Security Officers, Parking Lot Attendants, System Administrators, and Academic Evaluators  
> **Applicable Version:** 1.0.0  
> **Last Updated:** October 2026  

---

## Table of Contents

1. [Introduction & System Overview](#1-introduction--system-overview)
2. [System Requirements & Prerequisites](#2-system-requirements--prerequisites)
3. [Installation & Initial Setup](#3-installation--initial-setup)
   - [3.1 Database Setup](#31-database-setup)
   - [3.2 Database Connection Configuration](#32-database-connection-configuration)
   - [3.3 Launching the Application](#33-launching-the-application)
4. [System Login & Authentication](#4-system-login--authentication)
5. [User Interface Navigation](#5-user-interface-navigation)
6. [Detailed Module Workflows](#6-detailed-module-workflows)
   - [6.1 Overview Dashboard](#61-overview-dashboard)
   - [6.2 Member & Vehicle Registration](#62-member--vehicle-registration)
   - [6.3 Vehicle Entry & Exit Operations](#63-vehicle-entry--exit-operations)
   - [6.4 Parking Slot Management](#64-parking-slot-management)
   - [6.5 Parking History & Search Logs](#65-parking-history--search-logs)
   - [6.6 Analytics & Reports](#66-analytics--reports)
7. [Standard Operational Scenarios](#7-standard-operational-scenarios)
   - [Scenario A: Registering a New Student and Checking In](#scenario-a-registering-a-new-student-and-checking-in)
   - [Scenario B: Processing Vehicle Check-Out at Campus Gate](#scenario-b-processing-vehicle-check-out-at-campus-gate)
   - [Scenario C: Handling an Unregistered Vehicle](#scenario-c-handling-an-unregistered-vehicle)
   - [Scenario D: Placing a Damaged Bay into Maintenance](#scenario-d-placing-a-damaged-bay-into-maintenance)
8. [Validation Rules & Security Features](#8-validation-rules--security-features)
9. [Troubleshooting & Frequently Asked Questions](#9-troubleshooting--frequently-asked-questions)
10. [Maintenance & Data Backup](#10-maintenance--data-backup)

---

## 1. Introduction & System Overview

**College Parking Manager** is an automated campus vehicle administration desktop software built with **Java Swing**, **JDBC**, and **MySQL 8.0**. It replaces inefficient manual gate registers with an automated, thread-safe, and real-time visual parking bay allocation system.

### Key Capabilities:
- **Instant Gate Entry & Auto-Allocation:** Automatically finds and assigns the first available parking bay with zero gate delays.
- **Visual Parking Grid:** Live visual representation of parking slots categorized by block and state (Available, Occupied, Under Maintenance).
- **ACID Transaction Guarantee:** Concurrency-safe check-ins using pessimistic database locking (`SELECT ... FOR UPDATE`) to prevent double assignment of parking bays.
- **Duplicate Entry Prevention:** Disallows checking in a vehicle that is already active inside campus or registering duplicate plate/college IDs.
- **Duration Calculation & Exit Auditing:** Automatically computes the duration parked and logs full timestamps upon check-out.
- **Analytics & Audit Logs:** Search historical sessions by license plate, student name, department, date, or vehicle category.

```
+--------------------------------------------------------------------------+
|                       COLLEGE PARKING MANAGER UI                         |
+-------------------+------------------------------------------------------+
|  [Sidebar]        |  [Top Bar: Breadcrumbs, Live Clock, Admin Badge]     |
|  - Dashboard      +------------------------------------------------------+
|  - Registration   |  [Active Module Screen]                              |
|  - Entry & Exit   |   * Metric Cards (Total, Available, Occupied)        |
|  - Parking Slots  |   * Live Color-coded Slot Grid                       |
|  - History Log    |   * Data Tables & Multi-criteria Search              |
|  - Reports        |                                                      |
|  [Sign Out]       |                                                      |
+-------------------+------------------------------------------------------+
```

---

## 2. System Requirements & Prerequisites

Before setting up and running the application, ensure the host machine meets the following specifications:

| Requirement | Minimum Specification | Recommended Specification |
|---|---|---|
| **Operating System** | Windows 10/11, macOS 11+, or Ubuntu 20.04+ | Windows 11 / Ubuntu 22.04 LTS |
| **Java Runtime** | Java Development Kit (JDK) 17 | JDK 17, 21, or 24 |
| **Database Server** | MySQL Server 8.0+ running on port `3306` | MySQL Community Server 8.0.35+ |
| **Memory (RAM)** | 2 GB available RAM | 4 GB+ RAM |
| **Storage** | 200 MB free disk space | 500 MB free disk space |
| **Display Resolution** | 1280 x 720 pixels | 1920 x 1080 pixels (Full HD) |

---

## 3. Installation & Initial Setup

### 3.1 Database Setup

The database schema and demo records are defined in [`database.sql`](file:///d:/Parking_Manager/database.sql).

#### Option 1: 1-Click Batch Script (Windows)
1. Double-click [`setup_db.bat`](file:///d:/Parking_Manager/setup_db.bat) located in the project root folder.
2. When prompted:
   - Enter your MySQL username (press **Enter** to accept default: `root`).
   - Enter your MySQL password (press **Enter** to accept default: `root`).
3. The script will initialize the `college_parking` schema, create all 5 tables with constraints and indexes, and seed sample administrators, users, slots, and sessions.

#### Option 2: MySQL Command Line Client
Open your terminal or command prompt in the project root folder and execute:
```bash
mysql -u root -p < database.sql
```
Enter your MySQL password when prompted.

#### Option 3: MySQL Workbench
1. Launch **MySQL Workbench** and connect to your local MySQL instance.
2. Click **File** > **Open SQL Script...** and select [`database.sql`](file:///d:/Parking_Manager/database.sql).


3. Click the ⚡ **Execute** button (or press `Ctrl + Shift + Enter`).
4. Refresh the schema navigator on the left to confirm `college_parking` appears.

---

### 3.2 Database Connection Configuration

Verify that the application's configuration matches your local MySQL server setup.

Open [`src/main/resources/application.properties`](file:///d:/Parking_Manager/src/main/resources/application.properties):

```properties
# Database Configuration for College Parking Manager
db.url=jdbc:mysql://localhost:3306/college_parking?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
db.user=root
db.password=root

# Pool / Connection timeout settings (in seconds)
db.timeout=5
```

> [!IMPORTANT]
> If your MySQL root account uses a password other than `root` (e.g. `admin`, `password123`, or a custom secret), change `db.password` in [`application.properties`](file:///d:/Parking_Manager/src/main/resources/application.properties) before starting the application.

---

### 3.3 Launching the Application

Choose any of the following methods to run the software:

#### Method 1: 1-Click Executable Script (Windows)
Double-click [`run.bat`](file:///d:/Parking_Manager/run.bat) in the project root folder. The script will automatically locate Java, build the project if necessary, and launch the GUI.

#### Method 2: Maven Command Line
Run the build command to generate the standalone fat JAR:
```bash
mvn clean package -DskipTests
```
Then start the standalone application:
```bash
java -jar target/college-parking-manager-1.0.0-jar-with-dependencies.jar
```

#### Method 3: Using an IDE (IntelliJ IDEA / Eclipse / VS Code)
1. Open the project folder `Parking_Manager` in your IDE as a Maven project.
2. Wait for dependencies to resolve (`mysql-connector-j`, `flatlaf`).
3. Navigate to [`src/main/java/com/college/parking/app/Main.java`](file:///d:/Parking_Manager/src/main/java/com/college/parking/app/Main.java).
4. Right-click and choose **Run 'Main.main()'**.

---

## 4. System Login & Authentication

When the application launches, the **Administrator Login** dialog appears:

![Login Dialog Layout](file:///d:/Parking_Manager/src/main/resources/application.properties)

### Default Demonstration Credentials:
- **Username:** `admin`
- **Password:** `admin123`

```
+-----------------------------------------------+
|         College Parking Manager Login         |
|  Smart Campus Parking Management System       |
+-----------------------------------------------+
|  Admin Username:                              |
|  [ admin                                    ] |
|                                               |
|  Password:                                    |
|  [ ********                                 ] |
|                                               |
|  [ Demo: username: admin | pass: admin123 ]   |
|                                               |
|          [ Sign In to Dashboard ]             |
+-----------------------------------------------+
```

### Authentication Features:
1. **Cryptographic Protection:** Passwords are never stored in plaintext. The system generates a SHA-256 hash using [`PasswordUtil.java`](file:///d:/Parking_Manager/src/main/java/com/college/parking/util/PasswordUtil.java) and compares it with the `password_hash` column in the `admins` table.
2. **Keyboard Convenience:** You can press **Enter** in the password field to submit immediately.
3. **Graceful Error Feedback:** Invalid credentials trigger a red status alert without exposing sensitive backend details.

---

## 5. User Interface Navigation

Once authenticated, the **Main Dashboard Window** opens. The interface consists of two primary regions:

### 1. Left Navigation Sidebar (`#0F172A` Dark Navy)
Allows fast switching between modules:
- 📊 **Dashboard:** Real-time overview, metric cards, visual parking bay grid, and recent movements.
- 👥 **Registration:** Register, search, edit, and delete Student and Staff vehicle profiles.
- 🚗 **Entry & Exit:** Gate vehicle check-in (auto slot allocation) and check-out (release & receipt).
- 🅿️ **Parking Slots:** Full parking bay inventory, add new slots, and toggle maintenance states.
- 📋 **Parking History:** Searchable historical activity logs with multi-parameter filtering.
- 📈 **Analytics & Reports:** Aggregate metrics, vehicle type breakdowns, and slot utilization rankings.
- 🚪 **Sign Out (Bottom):** Closes the current session and returns to the Login screen.

### 2. Top Header Bar
- **Module Title & Breadcrumbs:** Displays the currently open panel.
- **Real-Time Clock:** Live-updating digital clock (`YYYY-MM-DD HH:mm:ss`).
- **User Indicator:** Displays the active operator profile (`Admin: admin`).

---

## 6. Detailed Module Workflows

---

### 6.1 Overview Dashboard

**Access via:** Sidebar > **Dashboard**

The Dashboard provides immediate operational awareness of campus parking capacity and gate flow.

```
+------------------------------------------------------------------------------------------------+
|  TOTAL SLOTS: 20   |   AVAILABLE: 18   |   OCCUPIED: 2   |   CURRENTLY PARKED: 2               |
+------------------------------------------------------------------------------------------------+
|  VISUAL PARKING BAY LAYOUT                                    [ + Park Vehicle ] [ Vehicle Exit ]
|  +-------+  +-------+  +-------+  +-------+  +-------+  +-------+  +-------+  +-------+        |
|  |  A01  |  |  A02  |  |  A03  |  |  A04  |  |  A05  |  |  A06  |  |  A07  |  |  A08  |  ...    |
|  | OCCUP |  | AVAIL |  | AVAIL |  | AVAIL |  | AVAIL |  | AVAIL |  | AVAIL |  | AVAIL |        |
|  | KA-01 |  |       |  |       |  |       |  |       |  |       |  |       |  |       |        |
|  +-------+  +-------+  +-------+  +-------+  +-------+  +-------+  +-------+  +-------+        |
+------------------------------------------------------------------------------------------------+
|  RECENT VEHICLE MOVEMENTS (Live Table: Time, Plate, Slot, Type, Status)                        |
+------------------------------------------------------------------------------------------------+
```

#### Components & Information Displayed:
1. **Four Top Stat Cards:**
   - **Total Slots:** Total registered physical parking spaces.
   - **Available Slots:** Currently empty bays ready for incoming vehicles.
   - **Occupied Slots:** Bays currently holding parked vehicles.
   - **Active Vehicles:** Live count of vehicles on campus.
2. **Visual Parking Grid:**
   - Each parking slot (e.g. `A01`, `A02`, `B01`) is rendered as an interactive card.
   - **Color Badges:**
     - 🟢 **Green (AVAILABLE):** Empty and ready for auto-assignment.
     - 🔴 **Red (OCCUPIED):** Currently occupied; shows the license plate of the parked vehicle.
     - 🟠 **Orange (MAINTENANCE):** Temporarily offline for repairs or cleaning.
3. **Recent Vehicle Movements Table:**
   - Real-time tabular stream of recent check-ins and check-outs showing Session ID, Registration Number, Bay, Vehicle Type, Entry Time, Exit Time, and Status.
4. **Quick Buttons:**
   - **`+ Park Vehicle`:** Quick shortcut to the Entry module.
   - **`Vehicle Exit`:** Quick shortcut to the Exit module.
   - **`Refresh`:** Manually re-queries the database.

---

### 6.2 Member & Vehicle Registration

**Access via:** Sidebar > **Registration**

This module maintains the master registry of campus members (Students and Staff) and their associated vehicles.

```
+------------------------------------------+-----------------------------------------------------+
|         MEMBER REGISTRATION FORM         |             REGISTERED VEHICLES INVENTORY           |
+------------------------------------------+-----------------------------------------------------+
| Full Name:       [ Rahul Sharma        ] | Search: [ KA-05...               ] [ Search ] [Clear]
| College ID:      [ CS202350            ] +-----------------------------------------------------+
| Department:      [ Computer Science    ] | ID | Name | College ID | Dept | Phone | Plate | Type |
| Phone Number:    [ 9876543210          ] |----+------+------------+------+-------+-------+------|
| Registration No: [ KA-05-RS-1000       ] | 1  | Aarav| CS202301   | CS   | 9876..| KA-01.| CAR  |
| User Type:       [ STUDENT         ▼ ]   | 2  | Priya| EC202345   | EC   | 9812..| KA-03.| SCOOT|
| Vehicle Type:    [ CAR             ▼ ]   |                                                     |
|                                          |                                                     |
|   [ Save / Register ]     [ Clear Form ] |                  [ Delete Selected Vehicle ]        |
+------------------------------------------+-----------------------------------------------------+
```

#### How to Register a New Member:
1. Fill in the following mandatory fields:
   - **Full Name:** Member's complete name (e.g. `Rahul Sharma`).
   - **College ID:** Unique institutional Roll Number or Staff ID (e.g. `CS202350`, `STF1080`).
   - **Department:** Academic or administrative branch (e.g. `Computer Science`, `Mechanical Engg`).
   - **Phone Number:** Exactly 10 numeric digits (e.g. `9876543210`).
   - **Registration Number:** Vehicle license plate (e.g. `KA-05-RS-1000`). Automatically converted to uppercase.
   - **User Type:** Select `STUDENT` or `STAFF`.
   - **Vehicle Type:** Select `CAR`, `BIKE`, or `SCOOTER`.
2. Click **Save / Register**.
3. A success confirmation popup will appear, the form resets, and the table on the right immediately displays the new entry.

#### Updating an Existing Member:
1. In the right-hand table, click any row.
2. The left form automatically populates with that record's details.
3. Modify the desired fields (e.g. phone number or department).
4. Click **Update Vehicle** to persist changes.

#### Deleting a Member / Vehicle:
1. Select the record in the table.
2. Click **Delete Selected**.
3. Confirm the dialog prompt. The member profile and vehicle record are removed.

> [!NOTE]
> The database enforces strict unique constraints:
> - Duplicate **College IDs** are rejected.
> - Duplicate **Registration Plate Numbers** are rejected.
> Attempting to submit a duplicate triggers an informative error dialog.

---

### 6.3 Vehicle Entry & Exit Operations

**Access via:** Sidebar > **Entry & Exit**

This module manages gate traffic with two dedicated panels for Entry (Check-In) and Exit (Check-Out).

```
+------------------------------------------+------------------------------------------+
|         VEHICLE CHECK-IN (ENTRY)         |         VEHICLE CHECK-OUT (EXIT)         |
+------------------------------------------+------------------------------------------+
| Enter Vehicle Registration Number:       | Enter Vehicle Registration Number:       |
| [ KA-05-RS-1000                        ] | [ KA-05-RS-1000                        ] |
|                                          |                                          |
|      [ Assign Slot & Record Entry ]      |  [ Check Details ]  [ Confirm Exit ]     |
|                                          |                                          |
| +--------------------------------------+ | +--------------------------------------+ |
| | ENTRY RECEIPT TICKET                 | | | EXIT CLEARANCE RECEIPT               | |
| | Vehicle: KA-05-RS-1000 (CAR)         | | | Vehicle: KA-05-RS-1000 (CAR)         | |
| | Owner: Rahul Sharma (CS202350)       | | | Owner: Rahul Sharma                  | |
| | ALLOCATED SLOT: [ A02 ]              | | | Released Slot: [ A02 ]               | |
| | Entry Time: 2026-10-21 10:45:00      | | | Parked Duration: 2 hrs 15 mins       | |
| | Status: ACTIVE                       | | | Status: COMPLETED                    | |
| +--------------------------------------+ | +--------------------------------------+ |
+------------------------------------------+------------------------------------------+
```

#### Step-by-Step Vehicle Check-In:
1. On the left card (**Vehicle Check-In**), enter the incoming license plate in the text box (e.g. `KA-05-RS-1000`).
2. Press **Enter** or click **Assign Slot & Record Entry**.
3. **What happens behind the scenes:**
   - Validates that the vehicle is pre-registered in the campus system.
   - Verifies that the vehicle is **not already parked** on campus.
   - Executes a thread-safe database transaction with pessimistic locking (`SELECT ... FOR UPDATE`) to find the lowest available parking slot.
   - Marks the chosen slot as `OCCUPIED`.
   - Creates a new record in `parking_sessions` with `session_status = 'ACTIVE'`.
4. A green digital receipt appears on the screen showing the **Assigned Slot Number**, Owner Name, and Entry Time. The driver is directed to that bay.

#### Step-by-Step Vehicle Check-Out:
1. On the right card (**Vehicle Check-Out**), enter the exiting license plate (e.g. `KA-05-RS-1000`).
2. *(Optional)* Click **Check Details** to view current session duration, slot number, and owner information before finalizing.
3. Click **Confirm Exit & Release Slot** (or press Enter).
4. **What happens behind the scenes:**
   - Locates the active session for that license plate.
   - Sets `session_status = 'COMPLETED'` and records the current timestamp as `exit_time`.
   - Calculates the exact parked duration (e.g., `1 hr 42 mins`).
   - Immediately releases the assigned parking bay back to `AVAILABLE`.
5. An exit receipt card confirms the release of the slot.

---

### 6.4 Parking Slot Management

**Access via:** Sidebar > **Parking Slots**

This module allows campus facilities staff to oversee the physical parking infrastructure, create new bays, and manage maintenance states.

```
+------------------------------------------------------------------------------------------------+
| Add New Slot: [ C01     ] [ + Add Slot ]   |  Filter: [ All Slots ▼ ] [ Toggle Maint. ] [Refresh]
+------------------------------------------------------------------------------------------------+
| PARKING SLOTS INVENTORY                                                                        |
| +----------+---------------+----------------+-----------------------+------------------------+ |
| | Slot ID  |  Slot Number  |  Status        |  Current Vehicle      |  Created At            | |
| +----------+---------------+----------------+-----------------------+------------------------+ |
| | 1        |  A01          |  OCCUPIED      |  KA-01-AB-1234        |  2026-10-01 08:00:00   | |
| | 2        |  A02          |  AVAILABLE     |  -                    |  2026-10-01 08:00:00   | |
| | 3        |  A03          |  MAINTENANCE   |  -                    |  2026-10-01 08:00:00   | |
| | ...      |  ...          |  ...           |  ...                  |  ...                   | |
| +----------+---------------+----------------+-----------------------+------------------------+ |
+------------------------------------------------------------------------------------------------+
```

#### How to Add a New Parking Bay:
1. In the **Add New Slot** box at the top left, type the desired identifier (e.g. `C01`, `EV-01`, `B11`).
2. Click **+ Add Slot** (or press Enter).
3. The slot is added to the database with status `AVAILABLE` and instantly appears in the table and on the main visual dashboard.

#### How to Toggle Maintenance Status:
1. Select a slot row from the table.
2. Click **Toggle Maintenance**.
   - If the slot was `AVAILABLE`, it changes to `MAINTENANCE` (orange badge). The auto-allocation engine will not assign vehicles to this slot.
   - If the slot was `MAINTENANCE`, it changes back to `AVAILABLE` (green badge).
   - If the slot is `OCCUPIED`, the system blocks the action and displays an alert: *Cannot put an occupied slot into maintenance! Please check out the parked vehicle first.*

#### Filtering Slots:
Use the **Filter** dropdown to inspect specific subsets:
- **All Slots** (Complete list)
- **Available** (Only open slots)
- **Occupied** (Only filled slots)
- **Maintenance** (Only slots under maintenance)

---

### 6.5 Parking History & Search Logs

**Access via:** Sidebar > **Parking History**

Provides a comprehensive, audit-ready log of all historical and active parking sessions across campus.

```
+------------------------------------------------------------------------------------------------+
| PARKING HISTORY & RECORDS                                                  Total Records: 42   |
| Filters: [ Search Text...     ] [ All Vehicles ▼ ] [ All Statuses ▼ ] [ YYYY-MM-DD ] [ Filter ]|
+------------------------------------------------------------------------------------------------+
| Session | Plate Number  | Vehicle | Slot | Owner Name   | Dept | Entry Time   | Exit Time  |Dur|
+---------+---------------+---------+------+--------------+------+--------------+------------+---+
| 104     | KA-05-RS-1000 | CAR     | A02  | Rahul Sharma | CS   | 10:45:00     | 13:00:00   |2h |
| 103     | KA-04-ER-3412 | BIKE    | B02  | Ananya Gupta | ME   | 09:15:00     | - (Active) |-  |
+------------------------------------------------------------------------------------------------+
```

#### Search & Filter Options:
- **Keyword Search Field:** Matches license plate numbers, student/staff names, college IDs, or departments.
- **Vehicle Type Filter:** Filter by `Car`, `Bike`, or `Scooter`.
- **Status Filter:**
  - `Active`: Show only vehicles currently parked inside campus.
  - `Completed`: Show only finished parking sessions.
  - `All Statuses`: Show full historical logs.
- **Date Filter:** Type a specific calendar date in `YYYY-MM-DD` format (e.g. `2026-10-21`) to filter sessions recorded on that day.
- **Filter Button:** Refreshes the table according to the combined query parameters.

---

### 6.6 Analytics & Reports

**Access via:** Sidebar > **Analytics & Reports**

Provides aggregate utilization metrics, vehicle distribution data, and slot turnover statistics to help campus administration plan parking capacity.

```
+------------------------------------------------------------------------------------------------+
|  TOTAL SESSIONS: 145  |  TODAY'S ACTIVITY: 28  |  CURRENTLY PARKED: 2  |  OCCUPANCY: 10.0%     |
+------------------------------------------------------------------------------------------------+
|  DISTRIBUTION BY VEHICLE TYPE                |  MOST UTILIZED PARKING SLOTS                    |
|  +--------------+---------+---------------+  |  +------------+---------------+---------------+ |
|  | Vehicle Type | Count   | Percentage    |  |  | Slot Number| Usage Count   | Status        | |
|  +--------------+---------+---------------+  |  +------------+---------------+---------------+ |
|  | CAR          | 85      | 58.6%         |  |  | A01        | 34            | OCCUPIED      | |
|  | BIKE         | 42      | 29.0%         |  |  | A02        | 29            | AVAILABLE     | |
|  | SCOOTER      | 18      | 12.4%         |  |  | B01        | 21            | AVAILABLE     | |
|  +--------------+---------+---------------+  |  +------------+---------------+---------------+ |
+------------------------------------------------------------------------------------------------+
```

#### Analytical Breakdown:
1. **Key Performance Indicators (Top Cards):**
   - **Total Sessions:** Cumulative vehicle entries logged since deployment.
   - **Today's Activity:** Vehicle entries recorded today.
   - **Currently Parked:** Live vehicles occupying campus bays right now.
   - **Occupancy Rate:** Calculated percentage of total slots currently occupied `(Occupied / Total Slots * 100)`.
2. **Distribution by Vehicle Type:**
   - Categorizes campus traffic by `CAR`, `BIKE`, and `SCOOTER` with both raw counts and percentage shares.
3. **Most Utilized Parking Slots:**
   - Identifies high-demand parking bays ranked by historical turnover count, highlighting parking zones that experience the heaviest wear or preference.
4. **Refresh Reports Button:** Instantly recalibrates all metrics against the database.

---

## 7. Standard Operational Scenarios

### Scenario A: Registering a New Student and Checking In
1. A new student drives up to the campus registration office or security booth.
2. Operator navigates to **Registration**.
3. Enters student name `Siddharth Rao`, College ID `CS202388`, Department `Computer Science`, Phone `9876501234`, Plate `KA-01-MJ-9999`, Type `STUDENT`, Vehicle `CAR`.
4. Clicks **Save**. The student profile is created.
5. Operator clicks **Entry & Exit** in the sidebar.
6. Enters `KA-01-MJ-9999` in the Check-In box and presses **Enter**.
7. System allocates slot `A03`. The driver is instructed to park in Bay A03.
8. Dashboard immediately displays `A03` in red as Occupied.

---

### Scenario B: Processing Vehicle Check-Out at Campus Gate
1. The student approaches the exit gate in vehicle `KA-01-MJ-9999`.
2. Operator navigates to **Entry & Exit**.
3. Enters `KA-01-MJ-9999` in the **Vehicle Check-Out** box on the right.
4. Clicks **Confirm Exit & Release Slot**.
5. System displays the exit ticket:
   - Duration: `3 hours 12 minutes`.
   - Bay `A03` is marked released.
6. The security gate opens. Bay `A03` returns to `AVAILABLE` (green) on the Dashboard.

---

### Scenario C: Handling an Unregistered Vehicle
1. An unknown vehicle (`MH-02-ZZ-0001`) arrives at the gate.
2. Operator attempts to check in `MH-02-ZZ-0001` in the **Entry & Exit** panel.
3. System rejects entry with dialog:  
   *“Vehicle [MH-02-ZZ-0001] is NOT registered in the campus system! Please register the member first.”*
4. Operator switches to **Registration**, collects member credentials, registers the vehicle, and returns to **Entry & Exit** to complete check-in.

---

### Scenario D: Placing a Damaged Bay into Maintenance
1. Slot `B05` has pavement damage or oil spillage.
2. Operator clicks **Parking Slots** on the sidebar.
3. Selects row `B05` and clicks **Toggle Maintenance**.
4. Slot status changes to `MAINTENANCE`.
5. On the main Dashboard, slot `B05` renders with an orange badge. The auto-allocation algorithm will skip `B05` until maintenance is complete.
6. When repairs finish, selecting `B05` and clicking **Toggle Maintenance** restores it to `AVAILABLE`.

---

## 8. Validation Rules & Security Features

The application incorporates multi-layer validation implemented across the GUI, Service layer, and Database engine:

| Field / Action | Validation Rule | Enforcement Mechanism |
|---|---|---|
| **Phone Number** | Must contain exactly 10 numeric digits | [`ValidationUtil.java`](file:///d:/Parking_Manager/src/main/java/com/college/parking/util/ValidationUtil.java) regex check (`^\d{10}$`) |
| **Registration Number** | Automatically converted to uppercase, spaces trimmed | [`ValidationUtil.java`](file:///d:/Parking_Manager/src/main/java/com/college/parking/util/ValidationUtil.java) & `uq_vehicles_registration` |
| **College ID** | Unique across all campus members | Handled in [`RegistrationService.java`](file:///d:/Parking_Manager/src/main/java/com/college/parking/service/RegistrationService.java) & MySQL `uq_users_college_id` |
| **Admin Password** | Encrypted using SHA-256 before verification | [`PasswordUtil.java`](file:///d:/Parking_Manager/src/main/java/com/college/parking/util/PasswordUtil.java) SHA-256 algorithm |
| **Duplicate Check-In** | A vehicle cannot enter if it already has an active session | [`ParkingService.java`](file:///d:/Parking_Manager/src/main/java/com/college/parking/service/ParkingService.java) active session verification |
| **Slot Double-Booking** | Pessimistic concurrency locking prevents race conditions | `SELECT slot_id, slot_number FROM parking_slots ... FOR UPDATE` |
| **SQL Injection** | Parameterized queries on all database operations | `java.sql.PreparedStatement` with typed parameters |
| **Maintenance of Occupied Slot** | Cannot set an occupied slot to maintenance | [`ParkingService.java`](file:///d:/Parking_Manager/src/main/java/com/college/parking/service/ParkingService.java) pre-condition checks |

---

## 9. Troubleshooting & Frequently Asked Questions

### Problem 1: `Communications link failure / Connection refused`
- **Symptom:** Application fails to start, or shows a red error stating database connection failed.
- **Root Cause:** The MySQL Windows service is stopped.
- **Resolution:**
  1. Open Windows Command Prompt or PowerShell as Administrator.
  2. Execute:
     ```cmd
     net start MySQL80
     ```
  3. Alternatively, open Windows Services (`services.msc`), scroll to `MySQL80`, right-click, and select **Start**.

---

### Problem 2: `Access denied for user 'root'@'localhost'`
- **Symptom:** `java.sql.SQLException: Access denied for user 'root'@'localhost' (using password: YES)`.
- **Root Cause:** The database password in `application.properties` does not match your MySQL server root password.
- **Resolution:**
  1. Open [`src/main/resources/application.properties`](file:///d:/Parking_Manager/src/main/resources/application.properties).
  2. Modify `db.password` to match your local MySQL root password:
     ```properties
     db.password=YOUR_ACTUAL_PASSWORD
     ```
  3. Save the file and restart the application.

---

### Problem 3: `Unknown database 'college_parking'`
- **Symptom:** Database connection succeeds, but SQL queries throw an unknown database error.
- **Root Cause:** The SQL schema has not been imported yet.
- **Resolution:**
  1. Double-click [`setup_db.bat`](file:///d:/Parking_Manager/setup_db.bat) in the project root.
  2. Enter your MySQL credentials to run [`database.sql`](file:///d:/Parking_Manager/database.sql).

---

### Problem 4: `No parking slots are currently available!`
- **Symptom:** Vehicle entry fails with an error stating all bays are full.
- **Root Cause:** Every slot in the system is either `OCCUPIED` or under `MAINTENANCE`.
- **Resolution:**
  1. Open **Parking Slots** on the sidebar.
  2. Add additional parking bays (e.g., `C01`, `C02`, `C03`).
  3. Check if any slots are in `MAINTENANCE` and toggle them back to `AVAILABLE`.
  4. Ensure vehicles leaving campus are checked out through the **Entry & Exit** module.

---

### Problem 5: UI Freezing During Large Queries
- **Design Safeguard:** The application uses Swing background workers (`SwingWorker`) across all database queries. If you experience unexpected latency, verify your network or local database connection timeout setting (`db.timeout=5` in [`application.properties`](file:///d:/Parking_Manager/src/main/resources/application.properties)).

---

## 10. Maintenance & Data Backup

### Creating a Daily Database Backup
To safeguard parking logs and student vehicle registrations, perform regular backups using the MySQL `mysqldump` utility:

```bash
# Export the complete database to a backup SQL script
mysqldump -u root -p college_parking > backup_college_parking.sql
```

### Restoring from a Backup
To restore data from a previous backup file:

```bash
mysql -u root -p college_parking < backup_college_parking.sql
```

### Adding New Administrator Accounts
To create an additional administrator account:
1. Compute the SHA-256 hash of your chosen password (for example, using an online SHA-256 tool or Java).
2. Execute the following SQL statement in MySQL:
   ```sql
   USE college_parking;
   INSERT INTO admins (username, password_hash) 
   VALUES ('security_chief', SHA2('Chief@2026', 256));
   ```
3. The new administrator can immediately log in with username `security_chief` and password `Chief@2026`.

---

*End of User Guide. For architectural details and viva questions, please refer to [PROJECT_REPORT.md](file:///d:/Parking_Manager/PROJECT_REPORT.md) and [VIVA_QUESTIONS.md](file:///d:/Parking_Manager/VIVA_QUESTIONS.md).*
