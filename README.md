# Hospital Management System

This is a Java-based console application designed to manage hospital operations such as adding doctors, registering patients, and booking or canceling appointments using a MySQL database.

---

## Features

- Add and view doctor details
- Register and manage patient information
- Book and cancel appointments
- Search patients by name or ID
- Store and retrieve data using MySQL database

---

## Technologies Used

- Java (JDK 17 or higher)
- MySQL Database
- JDBC (Java Database Connectivity)
- Eclipse IDE or IntelliJ IDEA

---

## Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/VaishnaviKGithub/HospitalManagementSystem.git
cd HospitalManagementSystem


************************************************************************************************

###Set Up the MySQL Database

Create a database named hospital and run the following SQL commands:

CREATE DATABASE hospital;
USE hospital;

CREATE TABLE doctor (
    doctor_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    specialization VARCHAR(50)
);

CREATE TABLE patient (
    patient_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    gender VARCHAR(10)
);

CREATE TABLE appointment (
    appointment_id INT AUTO_INCREMENT PRIMARY KEY,
    doctor_id INT,
    patient_id INT,
    appointment_date DATE,
    FOREIGN KEY (doctor_id) REFERENCES doctor(doctor_id),
    FOREIGN KEY (patient_id) REFERENCES patient(patient_id)
);


***********************************************************************************************

###Configure the Database Connection

Update the connection details in your Java code:

private static final String url = "jdbc:mysql://localhost:3306/hospital";
private static final String username = "root";
private static final String password = "your_password";
