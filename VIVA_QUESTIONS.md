# College Parking Manager - Viva Questions & Answers

This guide is designed to help students confidently answer questions during their Java Programming and Database Management Systems (DBMS) viva or lab exam.

---

## 1. Java Object-Oriented Programming (OOP)

### Q1. How does this project demonstrate the four core pillars of OOP?
- **Encapsulation:** Model classes (e.g., `User`, `Vehicle`, `ParkingSlot`, `ParkingSession`) encapsulate their data using `private` instance variables, exposing them only through public getter and setter methods. This ensures data integrity and prevents unintended direct modification.
- **Abstraction:** Abstraction is achieved through layered separation (MVC & DAO). UI panels do not know how SQL queries are executed; they interact with service classes like `ParkingService`. Similarly, `ParkingService` interacts with DAO interfaces and methods (`UserDAO`, `VehicleDAO`) without exposing database-level details.
- **Inheritance:** Custom UI components inherit from standard Swing base classes. For example, `ModernButton extends JButton`, `ModernCard extends JPanel`, `LoginFrame extends JFrame`, and `DashboardPanel extends JPanel`.
- **Polymorphism:** Method overriding is used throughout the UI and model layers (e.g., overriding `paintComponent(Graphics g)` in `ModernButton` and `SlotCard` to render custom rounded graphics, and overriding `doInBackground()` in `SwingWorker`).

### Q2. Why did you use enumerations (`enum`) in Java?
**Answer:** Enums like `UserType` (STUDENT, STAFF), `VehicleType` (BIKE, SCOOTER, CAR), `SlotStatus` (AVAILABLE, OCCUPIED, MAINTENANCE), and `SessionStatus` (ACTIVE, COMPLETED) provide compile-time type safety. They prevent invalid string values from entering business logic or database queries.

### Q3. What is the Model-View-Controller (MVC) architecture, and how is it used here?
**Answer:** 
- **Model:** Represents data and business entities (`User`, `Vehicle`, `ParkingSlot`, etc.).
- **View:** Represents the Swing graphical user interface (`LoginFrame`, `MainDashboardFrame`, `DashboardPanel`, etc.).
- **Controller/Service:** Acts as the intermediary (`ParkingService`, `RegistrationService`, `AuthenticationService`), handling business rules, validations, and transactions. Swing views never execute raw SQL statements directly.

---

## 2. Java Database Connectivity (JDBC)

### Q4. What are the key interfaces and classes in JDBC?
**Answer:**
1. `DriverManager`: Manages the database drivers and establishes database connections.
2. `Connection`: Represents an active session with the MySQL database.
3. `PreparedStatement`: Pre-compiled SQL statement used to execute queries safely with parameters.
4. `ResultSet`: Represents the tabular result set returned by executing a query.
5. `SQLException`: Handles database errors and connectivity failures.

### Q5. What is the difference between `Statement` and `PreparedStatement`?
**Answer:**
- `Statement` executes plain SQL strings and compiles the query every time it runs. It is vulnerable to **SQL Injection** attacks because user input is concatenated directly into the query string.
- `PreparedStatement` pre-compiles the SQL template with placeholders (`?`). The database compiles the query plan once, and user parameters are safely bound as data types, preventing SQL Injection. It is also faster when executed repeatedly.

### Q6. What is a JDBC Transaction, and why is `setAutoCommit(false)` necessary?
**Answer:**
By default, JDBC operates in auto-commit mode (every SQL statement is committed individually). During vehicle entry, two operations must happen together:
1. Update slot status to `OCCUPIED`.
2. Insert a new session record into `parking_sessions`.

By calling `connection.setAutoCommit(false)`, we bundle these operations into an atomic unit. If both succeed, we call `connection.commit()`. If either fails, we call `connection.rollback()` in the `catch` block to leave the database in a consistent state.

### Q7. How do you prevent resource leaks in JDBC?
**Answer:**
We use Java 7+ **try-with-resources** (`try (Connection conn = ...; PreparedStatement ps = ...; ResultSet rs = ...)`). Any resource implementing `java.lang.AutoCloseable` is closed automatically when the block finishes, even if an exception occurs.

---

## 3. Database Management Systems (DBMS) & MySQL

### Q8. What are the ACID properties, and how does this system uphold them?
**Answer:**
- **Atomicity:** Vehicle entry and slot allocation are all-or-nothing operations governed by database transactions.
- **Consistency:** Foreign key constraints (`fk_vehicles_user`, `fk_sessions_vehicle`, `fk_sessions_slot`) and unique constraints ensure data satisfies all business rules.
- **Isolation:** Pessimistic locking using `SELECT ... FOR UPDATE` ensures concurrent check-ins do not assign the same parking bay to multiple vehicles simultaneously.
- **Durability:** Once `conn.commit()` executes, data is permanently persisted on disk in MySQL's InnoDB transaction log (`ibdata1` / redo log).

### Q9. What is Normalization, and what normal forms does your schema satisfy?
**Answer:**
- **1NF (First Normal Form):** Every attribute contains atomic (indivisible) values, and every table has a primary key.
- **2NF (Second Normal Form):** Satisfies 1NF and contains no partial functional dependencies (all non-key columns depend on the entire primary key).
- **3NF (Third Normal Form):** Satisfies 2NF and contains no transitive dependencies. For example, student details are stored only in `users`; `vehicles` stores only `user_id`, and `parking_sessions` stores only `vehicle_id` and `slot_id`.

### Q10. What is a Foreign Key constraint, and what are `ON DELETE CASCADE` and `ON DELETE RESTRICT`?
**Answer:**
A Foreign Key establishes a relationship between a column in one table and the Primary Key of another:
- `ON DELETE CASCADE`: Used between `users` and `vehicles`. If a user is deleted, their associated vehicle record is automatically removed.
- `ON DELETE RESTRICT`: Used between `vehicles`/`parking_slots` and `parking_sessions`. This prevents deleting a vehicle or slot that has associated parking records, preserving historical auditability.

### Q11. What is the purpose of Database Indexes?
**Answer:**
Indexes (B-Trees in MySQL InnoDB) speed up search and filter queries. In this project:
- `idx_vehicles_reg` enables instant lookup of vehicle registration numbers.
- `idx_slots_status` optimizes finding open slots.
- `idx_sessions_vehicle_status` quickly checks whether a vehicle is currently parked.

---

## 4. Java Swing & User Interface

### Q12. What is the Event Dispatch Thread (EDT) in Java Swing?
**Answer:**
Swing is single-threaded; all UI component creation, event handling, and painting occur on a dedicated thread called the **Event Dispatch Thread (EDT)**. To ensure thread safety, the application starts with:
```java
SwingUtilities.invokeLater(() -> {
    LoginFrame frame = new LoginFrame();
    frame.setVisible(true);
});
```

### Q13. Why did you use `SwingWorker` instead of running queries directly in button listeners?
**Answer:**
If a database query or network request is executed directly on the EDT, the user interface freezes until the database responds (causing the "Not Responding" window state). `SwingWorker` executes database operations in a background worker thread and publishes results back to the EDT via its `done()` method without freezing the UI.

### Q14. How does `CardLayout` work in the main dashboard?
**Answer:**
`CardLayout` treats each screen (Dashboard, Registration, Entry/Exit, Slots, History, Reports) as a card in a deck. Only one card is visible at a time. When a user clicks a sidebar button, `cardLayout.show(container, panelKey)` displays the requested screen instantly without destroying or re-instantiating windows.

---

## 5. Security & Password Hashing

### Q15. Why did you hash administrator passwords instead of storing plaintext?
**Answer:**
Storing plaintext passwords is a severe security vulnerability. If the database is compromised, all user credentials are leaked. We hash passwords using the **SHA-256 cryptographic algorithm** (`PasswordUtil.java`), which produces an irreversible 64-character hexadecimal digest. When logging in, the candidate password is hashed and compared to the stored digest.
