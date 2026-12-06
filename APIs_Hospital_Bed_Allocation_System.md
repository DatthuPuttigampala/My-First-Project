# APIs / Application Operations Documentation
## Hospital Bed Allocation System

**Technology:** Java Swing, JDBC, SQLite  
**Project type:** Desktop application

## 1. API Type Used in This Project

The supplied Hospital Bed Allocation System is a Java Swing desktop application. It does **not** contain a REST server, HTTP routes, or web API endpoints such as `GET /api/patients` or `POST /api/beds`.

Instead, the application uses Java methods and JDBC database operations as its internal application/database interface. The operations below are documented from the actual project source code. They should be described as **application methods / database operations**, not as REST endpoints.

## 2. Main Application Methods

| Class / File | Method | Purpose | Input | Result |
|---|---|---|---|---|
| `Main.java` | `main(String[] args)` | Starts the application, initializes SQLite, and opens the login window | Command-line arguments | Opens the desktop application |
| `DBConnection.java` | `getConnection()` | Creates and returns a JDBC connection to SQLite | None | `Connection` object |
| `DBConnection.java` | `initializeDatabase()` | Creates database tables and inserts default accounts and initial bed records | None | Initializes database |
| `PatientManagementFrame.java` | `validateFields()` | Checks patient form fields, age, and phone number | Values entered in patient form | `true` or `false` |
| `PatientManagementFrame.java` | `loadPatients()` | Reads patient records and fills the patient table | None | Displays patient records |
| `PatientManagementFrame.java` | `addPatient()` | Inserts a new patient record | Name, age, gender, phone, disease | Adds patient to database |
| `PatientManagementFrame.java` | `updatePatient()` | Updates the selected patient's details | Selected patient ID and updated details | Updates patient record |
| `PatientManagementFrame.java` | `deletePatient()` | Deletes a patient after checking that the patient is not occupying a bed | Selected patient ID | Deletes patient record when allowed |
| `PatientManagementFrame.java` | `searchPatient()` | Filters patient records using entered search text | Search text | Shows matching patients |
| `PatientManagementFrame.java` | `showAllPatients()` | Clears the search filter and reloads all patients | None | Displays all patients |
| `BedManagementFrame.java` | `loadBeds()` | Reads bed records from SQLite | None | Displays bed records |
| `BedManagementFrame.java` | `filterBeds(String status)` | Filters the bed table by status | `Available` or `Occupied` | Displays matching beds |
| `BedManagementFrame.java` | `allocateBed()` | Assigns a registered patient to an available bed | Selected bed and patient | Changes bed to Occupied |
| `BedManagementFrame.java` | `dischargeBed()` | Discharges the patient and makes the bed available | Selected occupied bed | Changes bed to Available |
| `AdminDashboardFrame.java` | `loadDashboardData()` | Retrieves bed and patient counts for admin dashboard | None | Updates dashboard counts |
| `StaffDashboardFrame.java` | `loadDashboardData()` | Retrieves bed and patient counts for staff dashboard | None | Updates dashboard counts |

**Access note:** Most patient and bed management methods are `private` methods invoked by Swing button actions inside their respective screen classes. They are not public network endpoints.

## 3. Database Operations (JDBC)

### 3.1 Database Connection

- **Method:** `DBConnection.getConnection()`
- **Database:** SQLite
- **Database file:** `database/hospital.db`
- **JDBC URL:** `jdbc:sqlite:database/hospital.db`
- **Purpose:** Opens a connection for SQL queries and updates.

### 3.2 Authentication Operation

- **Location:** `AdminLoginFrame.java` and `StaffLoginFrame.java`
- **SQL operation:** `SELECT` from `Users`
- **Inputs:** Username and password
- **Role check:** `Admin` for admin login; `Staff` for staff login
- **Output:** Opens the corresponding dashboard when a matching user record is found; otherwise displays an invalid-login message.

The project uses parameterized `PreparedStatement` values for the username and password inputs.

### 3.3 Patient Management Operations

| Operation | SQL command | Purpose |
|---|---|---|
| View patients | `SELECT * FROM Patients ORDER BY patient_id` | Retrieves all patients |
| Add patient | `INSERT INTO Patients (...) VALUES (?, ?, ?, ?, ?)` | Creates a patient record |
| Update patient | `UPDATE Patients SET ... WHERE patient_id=?` | Modifies patient details |
| Delete patient | `DELETE FROM Patients WHERE patient_id=?` | Removes a patient record after the occupied-bed check |

### 3.4 Bed Management Operations

| Operation | SQL command | Purpose |
|---|---|---|
| View beds | `SELECT * FROM Beds ...` | Retrieves bed details |
| Find eligible patients | `SELECT ... FROM Patients ... NOT EXISTS (...)` | Lists patients who do not already occupy a bed |
| Allocate bed | `UPDATE Beds SET status='Occupied', patient_id=?, patient_name=? ...` | Assigns a patient to an available bed |
| Discharge patient | `UPDATE Beds SET status='Available', patient_id=NULL, patient_name='-' WHERE bed_id=? AND status='Occupied'` | Frees the bed after discharge |
| Dashboard counts | `SELECT COUNT(*) ...` | Counts total, available, occupied beds, and patients |

## 4. Database Tables

### Users

| Column | Description |
|---|---|
| `user_id` | Auto-increment primary key |
| `username` | Unique username |
| `password` | User password |
| `role` | User role (`Admin` or `Staff`) |

### Patients

| Column | Description |
|---|---|
| `patient_id` | Auto-increment primary key |
| `name` | Patient name |
| `age` | Patient age |
| `gender` | Patient gender |
| `phone` | Patient phone number |
| `disease` | Patient disease / condition entered in the form |

### Beds

| Column | Description |
|---|---|
| `bed_id` | Bed identifier, such as `BED-1` |
| `ward` | Ward name |
| `bed_type` | Bed type |
| `status` | `Available` or `Occupied` |
| `patient_id` | Linked patient ID when occupied; otherwise NULL |
| `patient_name` | Linked patient name; `-` when available |

## 5. Main Functional Flow

1. The application starts through `Main.main()`.
2. `DBConnection.initializeDatabase()` prepares the SQLite database.
3. The user selects Admin Login or Staff Login.
4. The login screen validates the credentials and role against the Users table.
5. The relevant dashboard displays total beds, available beds, occupied beds, and total patients.
6. Patient Management supports viewing, adding, updating, deleting, and searching patient records.
7. Bed Management supports viewing and filtering beds, allocating an available bed, and discharging a patient.
8. The database is updated through JDBC SQL statements.

## 6. Important Scope Clarification

This document describes the internal Java application methods and database operations present in the supplied source code. It does not claim that the project implements REST APIs, JSON request/response handling, HTTP methods, or a web server, because those components are not present in the supplied project ZIP.
