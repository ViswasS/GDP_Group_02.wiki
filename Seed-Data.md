# Seed Data

Instructions to implement using MySQL Workbench:

**Connecting with MySQL Workbench**

* Open MySQL Workbench on your computer.

* Establish a new connection:

  * Click the + button beside MySQL Connections.

  * Enter a connection name, host, port, username, and password.

  * Verify that the connection works by testing it.

* Click OK to save the connection.

**Creating the Test Database**

* Open a new SQL tab for your connection.

* Create a new database edgecare_triage_db for testing.

* Please select this database before running any script.

**Loading the EdgeCare Triage SQL File**

* Open the provided SQL dump file, edgecare_triage_db.sql, in MySQL Workbench.

* Review the file to ensure it contains:

   * Table creation statements

   * Foreign key constraints

   * Seed/dummy data (Users, Profiles, Cases, Images, Triage Results, Doctor Reviews, Notifications, Sessions, Audit Logs)

* Click the lightning bolt icon or Execute to run the entire script.

**Verify the Seed Data**

* After the SQL file is executed:

1. Use SELECT queries in Workbench to verify the data has loaded correctly:

* Check Users, Admins, Doctors, Patients

* Check Questionnaires and AI Models

* Check triage cases, images, results, and reviews

* Check notifications, sessions, and audit logs

2. Ensure foreign key relationships are intact:

* Cases are linked with patients and doctors

* Images link to the correct cases

* Reviews are linked to the right doctors and cases

**Sample Data Overview**

* Users: Admins, doctors, and patients with dummy emails and hashed passwords.

* Profiles: Admin_Profile, Doctor_Profile, Patient_Profile with IDs matching Users.

* Questionnaires: Description of medical cases.

* Triage Cases: Associated with Patients, can be assigned to a Doctor

* Images : Binary placeholders with JSON flags.

* Triage Results: AI recommendations and confidence scores.

* Doctor Reviews: Physician's confirmation or notes.

* Notifications: Messages for Users regarding case updates.

* Sessions: Sample session tokens for login testing.

* Audit Logs: Actions performed by users for tracking.


```sql

-- EdgeCare Triage - Database Schema and Seed Data

-- Setting up the environment
-- SET time_zone = '+00:00';
-- SET foreign_key_checks = 0; -- Disable FK checks temporarily to drop tables

CREATE DATABASE IF NOT EXISTS edgecare_triage_db;
USE edgecare_triage_db;

-- Drop tables in reverse order of dependency
DROP TABLE IF EXISTS Audit_Log;
DROP TABLE IF EXISTS Session;
DROP TABLE IF EXISTS Notification;
DROP TABLE IF EXISTS Doctor_Review;
DROP TABLE IF EXISTS Triage_Result;
DROP TABLE IF EXISTS Image;
DROP TABLE IF EXISTS Triage_Case;
DROP TABLE IF EXISTS AI_Model;
DROP TABLE IF EXISTS Questionnaire;
DROP TABLE IF EXISTS Patient_Profile;
DROP TABLE IF EXISTS Doctor_Profile;
DROP TABLE IF EXISTS Admin_Profile;
DROP TABLE IF EXISTS User;

-- Table structure for table User
CREATE TABLE User (
User_ID INT NOT NULL AUTO_INCREMENT,
Role ENUM('Admin_Profile', 'Doctor_Profile', 'Patient_Profile') NOT NULL,
Email VARCHAR(255) NOT NULL UNIQUE,
Password VARCHAR(255) NOT NULL COMMENT 'Stores a hashed and salted password (e.g., bcrypt)',
MFA_Enabled TINYINT(1) NOT NULL DEFAULT 0,
Created_At TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
PRIMARY KEY (User_ID)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Table structure for table Admin_Profile
CREATE TABLE Admin_Profile (
Admin_ID INT NOT NULL,
Admin_Level VARCHAR(100) DEFAULT 'Data Admin',
PRIMARY KEY (Admin_ID),
CONSTRAINT fk_admin_user
FOREIGN KEY (Admin_ID) REFERENCES User (User_ID)
ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Table structure for table Doctor_Profile
CREATE TABLE Doctor_Profile (
Doctor_ID INT NOT NULL,
License_Number VARCHAR(100) NOT NULL UNIQUE,
Specialty VARCHAR(255) NOT NULL,
Experience INT DEFAULT 0 COMMENT 'Years of experience',
PRIMARY KEY (Doctor_ID),
CONSTRAINT fk_doctor_user
FOREIGN KEY (Doctor_ID) REFERENCES User (User_ID)
ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Table structure for table Patient_Profile
CREATE TABLE Patient_Profile (
Patient_ID INT NOT NULL,
Language VARCHAR(50) DEFAULT 'en',
Consent_Status TINYINT(1) NOT NULL DEFAULT 0,
PRIMARY KEY (Patient_ID),
CONSTRAINT fk_patient_user
FOREIGN KEY (Patient_ID) REFERENCES User (User_ID)
ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Table structure for table Questionnaire
CREATE TABLE Questionnaire (
Questionnaire_ID INT NOT NULL AUTO_INCREMENT,
Title VARCHAR(255) NOT NULL COMMENT 'Description of the problem',
Is_Active TINYINT(1) NOT NULL DEFAULT 1 COMMENT 'Indicates if the case/session is active',
Duration VARCHAR(100) DEFAULT NULL COMMENT 'Duration of the problem, e.g., "3 days"',
Medications TEXT DEFAULT NULL COMMENT 'Optional list of medications',
PRIMARY KEY (Questionnaire_ID)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Table structure for table AI_Model
CREATE TABLE AI_Model (
Model_ID INT NOT NULL AUTO_INCREMENT,
Name VARCHAR(255) NOT NULL,
Version VARCHAR(50) NOT NULL,
Deployed_At TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
PRIMARY KEY (Model_ID),
UNIQUE KEY uq_model_name_version (Name, Version)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Table structure for table Triage_Case
CREATE TABLE Triage_Case (
Case_ID INT NOT NULL AUTO_INCREMENT,
Patient_ID INT NOT NULL,
Questionnaire_ID INT NOT NULL UNIQUE,
Is_Emergency TINYINT(1) NOT NULL DEFAULT 0,
Doctor_ID INT DEFAULT NULL COMMENT 'Assigned doctor',
Status ENUM('Submitted', 'In_Review', 'Closed') DEFAULT 'Submitted',
Submitted_At TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
PRIMARY KEY (Case_ID),
CONSTRAINT fk_case_patient
FOREIGN KEY (Patient_ID) REFERENCES Patient_Profile (Patient_ID)
ON DELETE CASCADE,
CONSTRAINT fk_case_questionnaire
FOREIGN KEY (Questionnaire_ID) REFERENCES Questionnaire (Questionnaire_ID)
ON DELETE CASCADE,
CONSTRAINT fk_case_doctor
FOREIGN KEY (Doctor_ID) REFERENCES Doctor_Profile (Doctor_ID)
ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;