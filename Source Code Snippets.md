# Source Code Snippets
## Hospital Bed Allocation System

**Technology:** Java Swing, JDBC, SQLite  
**Project type:** Desktop application

This document contains selected code snippets taken from the project's Java source files. They are excerpts for understanding the main implementation, not a replacement for the complete project source code.

---

## 1. Application Entry Point — `Main.java`

Initializes the database and opens the login window.

```java
public class Main {
    public static void main(String[] args) {
        try {
            DBConnection.initializeDatabase();

            SwingUtilities.invokeLater(() -> {
                new LoginFrame();
            });

        } catch (Exception e) {
            e.printStackTrace();
            JOptionPane.showMessageDialog(
                null,
                "Database connection failed!\n" + e.getMessage(),
                "Database Error",
                JOptionPane.ERROR_MESSAGE
            );
        }
    }
}
```

## 2. SQLite Database Connection — `database/DBConnection.java`

Creates a connection to the SQLite database using JDBC.

```java
private static final String URL = "jdbc:sqlite:database/hospital.db";

public static Connection getConnection() throws Exception {
    Class.forName("org.sqlite.JDBC");
    return DriverManager.getConnection(URL);
}
```

## 3. Database Table Creation — `database/DBConnection.java`

Creates the Users, Patients, and Beds tables if they do not already exist.

```java
statement.executeUpdate(
    "CREATE TABLE IF NOT EXISTS Users (" +
    "user_id INTEGER PRIMARY KEY AUTOINCREMENT, " +
    "username TEXT UNIQUE NOT NULL, " +
    "password TEXT NOT NULL, " +
    "role TEXT NOT NULL)"
);

statement.executeUpdate(
    "CREATE TABLE IF NOT EXISTS Patients (" +
    "patient_id INTEGER PRIMARY KEY AUTOINCREMENT, " +
    "name TEXT NOT NULL, " +
    "age INTEGER NOT NULL, " +
    "gender TEXT NOT NULL, " +
    "phone TEXT NOT NULL, " +
    "disease TEXT NOT NULL)"
);

statement.executeUpdate(
    "CREATE TABLE IF NOT EXISTS Beds (" +
    "bed_id TEXT PRIMARY KEY, " +
    "ward TEXT NOT NULL, " +
    "bed_type TEXT NOT NULL, " +
    "status TEXT NOT NULL DEFAULT 'Available', " +
    "patient_id INTEGER, " +
    "patient_name TEXT DEFAULT '-', " +
    "FOREIGN KEY(patient_id) REFERENCES Patients(patient_id))"
);
```

## 4. Admin Login Validation — `ui/AdminLoginFrame.java`

Checks the entered username, password, and Admin role using a parameterized SQL query.

```java
String sql =
    "SELECT * FROM Users " +
    "WHERE username = ? AND password = ? AND role = 'Admin'";

try (Connection connection = DBConnection.getConnection();
     PreparedStatement ps = connection.prepareStatement(sql)) {

    ps.setString(1, user);
    ps.setString(2, pass);

    try (ResultSet rs = ps.executeQuery()) {
        if (rs.next()) {
            new AdminDashboardFrame();
            dispose();
        } else {
            JOptionPane.showMessageDialog(
                this, "Invalid Admin Username or Password!"
            );
        }
    }
}
```

## 5. Staff Login Validation — `ui/StaffLoginFrame.java`

Checks the entered username, password, and Staff role. The staff login uses the same Users table with a different role condition.

```java
String sql =
    "SELECT * FROM Users " +
    "WHERE username = ? AND password = ? AND role = 'Staff'";

try (Connection connection = DBConnection.getConnection();
     PreparedStatement ps = connection.prepareStatement(sql)) {

    ps.setString(1, user);
    ps.setString(2, pass);

    try (ResultSet rs = ps.executeQuery()) {
        if (rs.next()) {
            new StaffDashboardFrame();
            dispose();
        } else {
            JOptionPane.showMessageDialog(
                this, "Invalid Staff Username or Password!"
            );
        }
    }
}
```

## 6. Add Patient — `ui/PatientManagementFrame.java`

Inserts a new patient record into the Patients table.

```java
String sql = "INSERT INTO Patients " +
    "(name, age, gender, phone, disease) VALUES (?, ?, ?, ?, ?)";

try (Connection connection = DBConnection.getConnection();
     PreparedStatement ps = connection.prepareStatement(sql)) {

    ps.setString(1, nameField.getText().trim());
    ps.setInt(2, Integer.parseInt(ageField.getText().trim()));
    ps.setString(3, genderBox.getSelectedItem().toString());
    ps.setString(4, phoneField.getText().trim());
    ps.setString(5, diseaseField.getText().trim());
    ps.executeUpdate();

    JOptionPane.showMessageDialog(this, "Patient added successfully!");
    clearFields();
    loadPatients();
}
```

## 7. Update Patient — `ui/PatientManagementFrame.java`

Updates the selected patient's details using the patient ID.

```java
String sql = "UPDATE Patients SET name=?, age=?, gender=?, " +
    "phone=?, disease=? WHERE patient_id=?";

try (Connection connection = DBConnection.getConnection();
     PreparedStatement ps = connection.prepareStatement(sql)) {

    ps.setString(1, nameField.getText().trim());
    ps.setInt(2, Integer.parseInt(ageField.getText().trim()));
    ps.setString(3, genderBox.getSelectedItem().toString());
    ps.setString(4, phoneField.getText().trim());
    ps.setString(5, diseaseField.getText().trim());
    ps.setInt(6, patientId);
    ps.executeUpdate();

    clearFields();
    patientTable.clearSelection();
    loadPatients();
}
```

## 8. Delete Patient — `ui/PatientManagementFrame.java`

Before deletion, the program checks whether the patient is currently occupying a bed. A patient occupying a bed must be discharged first.

```java
String checkSql =
    "SELECT bed_id FROM Beds WHERE patient_id=? AND status='Occupied'";

try (PreparedStatement check = connection.prepareStatement(checkSql)) {
    check.setInt(1, patientId);

    try (ResultSet rs = check.executeQuery()) {
        if (rs.next()) {
            JOptionPane.showMessageDialog(
                this,
                "Please discharge the patient before deleting."
            );
            return;
        }
    }
}

String deleteSql = "DELETE FROM Patients WHERE patient_id=?";
try (PreparedStatement delete = connection.prepareStatement(deleteSql)) {
    delete.setInt(1, patientId);
    int deleted = delete.executeUpdate();
}
```

## 9. Load Bed Records — `ui/BedManagementFrame.java`

Retrieves bed information from the Beds table and displays it in the bed table.

```java
String sql = "SELECT * FROM Beds ORDER BY " +
    "CAST(SUBSTR(bed_id, 5) AS INTEGER)";

try (Connection connection = DBConnection.getConnection();
     PreparedStatement ps = connection.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {

    while (rs.next()) {
        tableModel.addRow(new Object[]{
            rs.getString("bed_id"),
            rs.getString("ward"),
            rs.getString("bed_type"),
            rs.getString("status"),
            rs.getString("patient_name")
        });
    }
}
```

## 10. Allocate Bed — `ui/BedManagementFrame.java`

Updates an available bed as occupied and associates it with a registered patient. The allocation uses a database transaction.

```java
connection = DBConnection.getConnection();
connection.setAutoCommit(false);

String updateSql =
    "UPDATE Beds SET status='Occupied', " +
    "patient_id=?, patient_name=? " +
    "WHERE bed_id=? AND status='Available' " +
    "AND NOT EXISTS (" +
    "SELECT 1 FROM Beds WHERE patient_id=? " +
    "AND status='Occupied')";

try (PreparedStatement ps = connection.prepareStatement(updateSql)) {
    ps.setInt(1, patient.id);
    ps.setString(2, patient.name);
    ps.setString(3, bedId);
    ps.setInt(4, patient.id);

    int updated = ps.executeUpdate();

    if (updated == 1) {
        connection.commit();
    } else {
        connection.rollback();
    }
}
```

## 11. Discharge Patient — `ui/BedManagementFrame.java`

Changes the bed status back to Available and clears the patient details from the bed record.

```java
String sql =
    "UPDATE Beds SET status='Available', " +
    "patient_id=NULL, patient_name='-' " +
    "WHERE bed_id=? AND status='Occupied'";

try (Connection connection = DBConnection.getConnection();
     PreparedStatement ps = connection.prepareStatement(sql)) {

    ps.setString(1, bedId);
    int updated = ps.executeUpdate();

    if (updated == 1) {
        JOptionPane.showMessageDialog(
            this, "Patient discharged successfully!"
        );
    }

    loadBeds();
}
```

## 12. Dashboard Summary — `ui/AdminDashboardFrame.java` and `ui/StaffDashboardFrame.java`

Retrieves total beds, available beds, occupied beds, and total patients for the dashboard.

```java
String sql =
    "SELECT " +
    "(SELECT COUNT(*) FROM Beds) AS total_beds, " +
    "(SELECT COUNT(*) FROM Beds WHERE status='Available') AS available_beds, " +
    "(SELECT COUNT(*) FROM Beds WHERE status='Occupied') AS occupied_beds, " +
    "(SELECT COUNT(*) FROM Patients) AS total_patients";
```

---

**Note:** These snippets are taken from the Java source files in the supplied Hospital Bed Allocation System project. The complete runnable application remains in the original project ZIP file.
