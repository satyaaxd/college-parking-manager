# College Parking Manager - Smart Campus Parking System

A modern, complete desktop application built using **Java Swing**, **JDBC**, and **MySQL 8.0** designed for college Java Programming and Database Management Systems (DBMS) project submissions, mini-projects, and viva evaluations.

---

## 🌟 Key Highlights

- **Modern Clean UI:** Navy sidebar (`#0F172A`), white card components, green/red live slot indicators, responsive layout, smooth dialogs, and FlatLaf modern Look & Feel.
- **ACID Transactions:** Thread-safe vehicle check-in and check-out with automatic slot allocation and rollback on error.
- **Pessimistic Concurrency Locking:** `SELECT ... FOR UPDATE` prevents two vehicles from being assigned the same parking bay simultaneously.
- **Secure Authentication:** Administrator login with SHA-256 password hashing.
- **Zero Raw SQL in UI:** Clean separation of concerns following the MVC (Model-View-Controller) and DAO (Data Access Object) architectural patterns.
- **No Freezing UI:** Background database querying using `SwingWorker` threads.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| **Programming Language** | Java (Java 17 or higher) |
| **Graphical User Interface (GUI)** | Java Swing with FlatLaf Light Theme |
| **Database Engine** | MySQL 8.0+ |
| **Connectivity** | Java Database Connectivity (JDBC) via `mysql-connector-j` |
| **Build Tool** | Apache Maven |
| **IDE Compatibility** | IntelliJ IDEA, Eclipse, VS Code, NetBeans |

---

## 📁 Project Directory Structure

```text
Parking_Manager/
├── pom.xml                               # Maven project dependencies and build plugins
├── database.sql                          # MySQL schema, tables, indexes, constraints & seeds
├── QUERIES.sql                           # Sample demonstration queries (CRUD, JOIN, GROUP BY)
├── PROJECT_REPORT.md                     # Formal college project documentation & ER diagram
├── USER_GUIDE.md                         # Detailed operator manual & step-by-step user guide
├── VIVA_QUESTIONS.md                     # Comprehensive Viva Q&A covering OOP, JDBC, SQL
├── run.bat                               # Windows 1-click launcher
├── build.bat                             # Windows 1-click Maven build script
├── setup_db.bat                          # Windows 1-click MySQL database setup script
├── src/
│   ├── main/
│   │   ├── resources/
│   │   │   ├── application.properties    # Active JDBC database credentials
│   │   │   └── application.properties.example
│   │   └── java/
│   │       └── com/college/parking/
│   │           ├── app/
│   │           │   └── Main.java         # Application main entrypoint
│   │           ├── config/
│   │           │   └── DatabaseConfig.java
│   │           ├── dao/
│   │           │   ├── AdminDAO.java
│   │           │   ├── ParkingSessionDAO.java
│   │           │   ├── ParkingSlotDAO.java
│   │           │   ├── UserDAO.java
│   │           │   └── VehicleDAO.java
│   │           ├── model/
│   │           │   ├── Admin.java
│   │           │   ├── DashboardStats.java
│   │           │   ├── ParkingActivityView.java
│   │           │   ├── ParkingSession.java
│   │           │   ├── ParkingSlot.java
│   │           │   ├── SessionStatus.java
│   │           │   ├── SlotStatus.java
│   │           │   ├── User.java
│   │           │   ├── UserType.java
│   │           │   ├── Vehicle.java
│   │           │   └── VehicleType.java
│   │           ├── service/
│   │           │   ├── AuthenticationService.java
│   │           │   ├── ParkingService.java
│   │           │   └── RegistrationService.java
│   │           ├── ui/
│   │           │   ├── DashboardPanel.java
│   │           │   ├── HistoryPanel.java
│   │           │   ├── LoginFrame.java
│   │           │   ├── MainDashboardFrame.java
│   │           │   ├── ParkingEntryExitPanel.java
│   │           │   ├── ParkingSlotPanel.java
│   │           │   ├── SearchReportPanel.java
│   │           │   ├── VehicleRegistrationPanel.java
│   │           │   ├── components/
│   │           │   │   ├── ModernButton.java
│   │           │   │   ├── ModernCard.java
│   │           │   │   ├── SlotCard.java
│   │           │   │   └── StatCard.java
│   │           │   └── theme/
│   │           │       └── UITheme.java
│   │           └── util/
│   │               ├── DateTimeUtil.java
│   │               ├── PasswordUtil.java
│   │               └── ValidationUtil.java
│   └── test/
│       └── java/
│           └── com/college/parking/
│               └── WorkflowVerificationTest.java # Headless end-to-end integration test
```

---

## 🚀 Setup and Execution Instructions

### Step 1: Prerequisites
Ensure you have the following installed on your computer:
1. **Java Development Kit (JDK 17 or higher):**  
   Verify by running:
   ```cmd
   java -version
   ```
2. **MySQL Server 8.0+:**  
   Verify MySQL service is running locally on port 3306.

---

### Step 2: Database Setup

#### Option A: Using the 1-Click Script (Windows)
Double-click `setup_db.bat` or run:
```cmd
setup_db.bat
```
Enter your MySQL username (default: `root`) and password.

#### Option B: Using the MySQL Command Line
Open a terminal in the project directory and run:
```cmd
mysql -u root -p < database.sql
```

#### Option C: Using MySQL Workbench
1. Open **MySQL Workbench** and connect to your local MySQL instance.
2. Click **File > Open SQL Script...** and select `database.sql`.
3. Click the ⚡ **Execute** button to run the entire script.

The script automatically:
- Creates the `college_parking` database.
- Creates the `users`, `vehicles`, `parking_slots`, `parking_sessions`, and `admins` tables with foreign keys and unique constraints.
- Inserts 20 initial parking bays (Block A: `A01-A10`, Block B: `B01-B10`).
- Seeds the administrator account (`admin` / `admin123`).
- Seeds sample students, staff members, and vehicles for instant demonstration.

---

### Step 3: Database Credentials Configuration

Open `src/main/resources/application.properties` and verify your credentials:
```properties
db.url=jdbc:mysql://localhost:3306/college_parking?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
db.user=root
db.password=root
db.timeout=5
```
*(If your MySQL root password is not `root`, change `db.password` to match your local password).*

---

### Step 4: Build and Run

#### Quickest Method (Windows 1-Click):
Double-click `run.bat` in the project root folder.

#### Using Maven:
```cmd
# 1. Compile and package the standalone fat JAR
mvn clean package -DskipTests

# 2. Run the application
java -jar target/college-parking-manager-1.0.0-jar-with-dependencies.jar
```

#### Running in an IDE (IntelliJ IDEA / Eclipse / VS Code):
1. Open the `Parking_Manager` directory as a Maven project in your IDE.
2. Allow your IDE to import dependencies from `pom.xml`.
3. Locate `src/main/java/com/college/parking/app/Main.java`.
4. Right-click and choose **Run 'Main.main()'**.

---

## 🔐 Administrator Login Credentials

When the application starts, the Login screen will appear:

| Field | Demo Credential |
|---|---|
| **Username** | `admin` |
| **Password** | `admin123` |

*(Note: Passwords are encrypted as SHA-256 hashes in MySQL).*

---

## 🧪 Testing Checklist & Viva Walkthrough

Follow this step-by-step checklist to demonstrate all features during your presentation:

### 1. Overview Dashboard
- Log in with `admin` / `admin123`.
- Notice the **Overview Dashboard** with metric cards: **Total Slots (20)**, **Available Slots**, **Occupied Slots**, and **Active Vehicles**.
- View the **Live Visual Parking Grid**: Green cards represent Available bays; Red cards show Occupied bays along with their parked vehicle registration numbers.
- View the **Recent Vehicle Movements** table at the bottom.

### 2. Registering a Member and Vehicle
- Navigate to the **Registration** tab on the sidebar.
- Enter details:
  - **Full Name:** `Rahul Sharma`
  - **College ID:** `CS202350`
  - **Department:** `Computer Science`
  - **Phone:** `9876543210`
  - **User Type:** `Student`
  - **Plate Number:** `KA-05-RS-1000`
  - **Vehicle Type:** `Car`
- Click **Save**. The table updates immediately with the new registered vehicle.
- **Test Duplicate Checks:** Try saving the exact same College ID or Plate number again. The system rejects the duplicate with an informative dialog!

### 3. Vehicle Entry (Check-In)
- Navigate to **Vehicle Entry & Exit**.
- On the left (Vehicle Check-In card), enter the plate: `KA-05-RS-1000`.
- Click **Assign Slot & Record Entry**.
- The system automatically allocates the first open slot (e.g. `A02`), marks it `OCCUPIED`, and generates an entry receipt card.
- **Test Double Entry Prevention:** Attempt to check in `KA-05-RS-1000` again. The system warns: *Vehicle is ALREADY parked in slot [A02]!*
- Return to **Dashboard**: Notice Slot A02 is now 🔴 **Red** with plate `KA-05-RS-1000`, and Available Slots has decremented!

### 4. Vehicle Exit (Check-Out)
- Navigate to **Vehicle Entry & Exit**.
- On the right (Vehicle Check-Out card), enter `KA-05-RS-1000`.
- Click **Confirm Exit & Release Slot**.
- The system marks the session as `COMPLETED`, records `exit_time`, calculates duration, and frees the parking slot.
- Return to **Dashboard**: Slot A02 is now 🟢 **Green (Available)** again!

### 5. Slot Management
- Navigate to **Parking Slots**.
- View all 20 bays.
- Add a new parking bay: Enter `C01` and click **+ Add Slot**.
- Test safe maintenance toggle: Select an available slot and click **Toggle Maintenance**. Try toggling an occupied slot—the system disallows taking an occupied slot offline!

### 6. Parking History & Search
- Navigate to **Parking History**.
- Test live multi-parameter filters:
  - Search by plate number or student name.
  - Filter by Vehicle Type (e.g. Car vs Scooter).
  - Filter by Session Status (Active vs Completed).
  - Filter by Date (YYYY-MM-DD).

### 7. Reports & Analytics
- Navigate to **Analytics & Reports**.
- View all-time and today's session counts.
- View the **Distribution by Vehicle Type** table.
- View the **Most Utilized Parking Slots** table.

---

## 🛠️ Troubleshooting Common Errors

### 1. `Access denied for user 'root'@'localhost'`
- **Cause:** The MySQL password in `application.properties` does not match your MySQL server password.
- **Fix:** Open `src/main/resources/application.properties` and update `db.password` with your actual MySQL password.

### 2. `Communications link failure / Connection refused`
- **Cause:** The MySQL Windows Service is stopped.
- **Fix:** Open PowerShell or Command Prompt as Administrator and run:
  ```powershell
  net start MySQL80
  # Or start the service via Windows Services (services.msc -> MySQL80)
  ```

### 3. `Unknown database 'college_parking'`
- **Cause:** `database.sql` has not been imported yet.
- **Fix:** Run `setup_db.bat` or execute `database.sql` in MySQL Workbench.

---

## 📖 User Guide & Viva Preparation

- Refer to [USER_GUIDE.md](USER_GUIDE.md) for a comprehensive operator manual, UI navigation, step-by-step entry/exit workflows, validation rules, and error recovery instructions.
- Refer to the companion file [VIVA_QUESTIONS.md](VIVA_QUESTIONS.md) for 15 in-depth interview questions covering Java OOP concepts, JDBC architecture, SQL normalization (1NF-3NF), ACID transactions, and Swing threading.

## Source checkout

Build the Java application from `pom.xml`. The GitHub checkout contains source and SQL scripts. Run the build steps above to generate the JAR locally.
