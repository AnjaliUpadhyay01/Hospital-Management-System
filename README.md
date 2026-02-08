# 🏥 Hospital Management System

A **Java-based console application** designed to manage hospital operations such as doctors, patients, and appointments using **JDBC** and **MySQL**. This project demonstrates core Java concepts, database connectivity, and CRUD operations.

# 📌 Features

Add, view, and manage Doctors

Add, view, and manage Patients

Book and check Appointments

Check doctor availability by date

Menu-driven console interface

## 🛠️ Technologies Used

**Java (Core Java)**

**JDBC**

**MySQL**

**Eclipse IDE**

# 🗂️ Project Structure

Hospital-Management-System
│
├── src/
│   └── hospitalmanagementsystem/
│       ├── Doctor.java
│       ├── Patient.java
│       ├── HospitalManagementSystem.java
│       └── DBConnection.java
│
├── .project
├── .classpath
├── README.md

# 🗄️ Database Details

Database Name: hospital

Doctor Table

CREATE TABLE doctors (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    specialization VARCHAR(100)
);

Patient Table

CREATE TABLE patients (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    age INT,
    gender VARCHAR(10)
);

Appointments Table

CREATE TABLE appointments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    patient_id INT,
    doctor_id INT,
    appointment_date DATE,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(id)
);

# ▶️ How to Run the Project

1. Clone the repository:

git clone https://github.com/AnjaliUpadhyay01/Hospital-Management-System.git


2. Open the project in Eclipse IDE


3. Configure MySQL username and password in DBConnection.java


4. Create database and tables using the SQL queries above


5. Run HospitalManagementSystem.java

# 📷 Console Menu

HOSPITAL MANAGEMENT SYSTEM
1. Add Doctor
2. View Doctors
3. Add Patient
4. View Patients
5. Book Appointment
6. Exit

# 🎯 Learning Outcomes

Hands-on experience with JDBC and MySQL

Understanding of CRUD operations

Improved Java programming and database design skills

Real-world application structure

# 👩‍💻 Author

Anjali Upadhyay
GitHub: https://github.com/AnjaliUpadhyay01

# 📜 License

This project is for learning and academic purposes.
