
# Hospital Management System

A comprehensive Hospital Management System implemented in Java, featuring two distinct versions: a Swing-based desktop application and a modern JavaFX-based interface.

## 📂 Project Structure

This repository contains two main applications:

1.  **`HospitalApp.java`** (Swing Version) - recommended for quick setup.
    *   **Technology**: Java Swing, JDBC (MySQL).
    *   **Features**: Single-file architecture, automatic database setup, patient registration, doctor management, appointment booking.

2.  **`HospitalAppFX.java`** (JavaFX Version) - recommended for modern UI development.
    *   **Technology**: JavaFX, JDBC (MySQL).
    *   **Features**: Modular design pattern (DAO, Entity, GUI layers), modern UI components.

## 🚀 Prerequisites

Before running the applications, ensure you have the following installed:

*   **Java Development Kit (JDK)**: Version 8 or higher (JDK 11+ required for JavaFX modules).
*   **MySQL Server**: A running instance of MySQL.
*   **MySQL Connector/J**: The JDBC driver jar file (e.g., `mysql-connector-j-8.x.x.jar`).

## ⚙️ Database Configuration

Both applications connect to a MySQL database named `hospital` or `hospital_db`.

*   **Default Credentials**:
    *   User: `root`
    *   Password: `""` (empty string)
    *   Host: `localhost:3306`

> **Note**: Update the `getConnection()` method in the source files if your MySQL credentials differ.

## 🛠️ How to Run

### Option 1: Swing Version (`HospitalApp.java`)

1.  Open your terminal/command prompt.
2.  Compile the file:
    ```bash
    javac -cp .;mysql-connector-j-8.x.x.jar HospitalApp.java
    ```
    *(Replace `mysql-connector-j-8.x.x.jar` with the actual path to your JDBC driver)*
3.  Run the application:
    ```bash
    java -cp .;mysql-connector-j-8.x.x.jar HospitalApp
    ```

### Option 2: JavaFX Version (`HospitalAppFX.java`)

1.  Ensure JavaFX SDK is configured (if using JDK 11+).
2.  Compile the file:
    ```bash
    javac --module-path /path/to/javafx/lib --add-modules javafx.controls,javafx.fxml -cp .;mysql-connector-j-8.x.x.jar HospitalAppFX.java
    ```
3.  Run the application:
    ```bash
    java --module-path /path/to/javafx/lib --add-modules javafx.controls,javafx.fxml -cp .;mysql-connector-j-8.x.x.jar HospitalAppFX
    ```

## ✨ Key Features

*   **Patient Registration**: Add new patients with details like Name, Age, Gender, and Contact.
*   **Doctor Management**: Register doctors with specializations and availability status.
*   **Appointment Booking**: Schedule appointments for registered patients with available doctors.
*   **Data Viewing**: Tables to view all registered patients, doctors, and appointment statuses.
*   **Validation**: Input validation for contact numbers (starts with '09' and 10 digits).

## 🤝 Contributing

1.  Fork the repository.
2.  Create your feature branch (`git checkout -b feature/NewFeature`).
3.  Commit your changes (`git commit -m 'Add some NewFeature'`).
4.  Push to the branch (`git push origin feature/NewFeature`).
5.  Open a Pull Request.

## 📜 License

This project is licensed under the MIT License - see the LICENSE file for details.
