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

* Users: Admins, doctors, and patients with dummy emails and hashed passwords. Attributes include User_ID (INT, PK, AUTO_INCREMENT), Role (ENUM), Email (VARCHAR(255), UNIQUE), Password (VARCHAR(255)), MFA_Enabled (TINYINT(1)), Created_At (TIMESTAMP).

* Profiles:

  * Admin_Profile: Admin_ID (INT, PK, FK → User), Admin_Level (VARCHAR(100), default 'Data Admin').

  * Doctor_Profile: Doctor_ID (INT, PK, FK → User), License_Number (VARCHAR(100), UNIQUE), Specialty (VARCHAR(255)), Experience (INT, default 0).

  * Patient_Profile: Patient_ID (INT, PK, FK → User), Language (VARCHAR(50), default 'en'), Consent_Status (TINYINT(1), default 0).

* Questionnaires: Description of medical cases with Questionnaire_ID (INT, PK, AUTO_INCREMENT), Title (VARCHAR(255)), Is_Active (TINYINT(1), default 1), Duration (VARCHAR(100)), Medications (TEXT).

* Triage Cases: Associated with Patients and can be assigned to a Doctor. Attributes: Case_ID (INT, PK, AUTO_INCREMENT), Patient_ID (INT, FK → Patient_Profile), Questionnaire_ID (INT, FK → Questionnaire, UNIQUE), Is_Emergency (TINYINT(1), default 0), Doctor_ID (INT, FK → Doctor_Profile), Status (ENUM: Submitted, In_Review, Closed), Submitted_At (TIMESTAMP).

* Images: Binary placeholders with JSON flags. Attributes: Image_ID (INT, PK, AUTO_INCREMENT), Case_ID (INT, FK → Triage_Case), Question_Flags (TEXT), Image (MEDIUMBLOB), Uploaded_At (TIMESTAMP).

* Triage Results: AI recommendations and confidence scores. Attributes: Result_ID (INT, PK, AUTO_INCREMENT), Case_ID (INT, FK → Triage_Case, UNIQUE), Recommendation (TEXT), Confidence_Score (DECIMAL(5,4)), Generated_At (TIMESTAMP).

* Doctor Reviews: Physician's confirmation or notes. Attributes: Review_ID (INT, PK, AUTO_INCREMENT), Case_ID (INT, FK → Triage_Case), Doctor_ID (INT, FK → Doctor_Profile), Action_Notes (TEXT), Review_Timestamp (TIMESTAMP).

* Notifications: Messages for Users regarding case updates. Attributes: Notification_ID (INT, PK, AUTO_INCREMENT), User_ID (INT, FK → User), Message (TEXT), Status (ENUM: sent, delivered, read), Created_At (TIMESTAMP).

* Sessions: Sample session tokens for login testing. Attributes: Session_ID (VARCHAR(255), PK), User_ID (INT, FK → User), Created_Time (TIMESTAMP), Expired_Time (TIMESTAMP), IP_Address (VARCHAR(45)).

* Audit Logs: Actions performed by users for tracking. Attributes: Audit_ID (INT, PK, AUTO_INCREMENT), User_ID (INT, FK → User), Action (VARCHAR(255)), Target_Table (VARCHAR(100)), Target_ID (INT), Timestamp (TIMESTAMP).

```sql

-- EdgeCare Triage - Database Schema and Seed Data

-- Setting up the environment
-- SET time_zone = '+00:00';
-- SET foreign_key_checks = 0; -- Disable FK checks temporarily to drop tables

CREATE DATABASE IF NOT EXISTS edgecare_triage_db;
USE edgecare_triage_db;

-- Drop tables in reverse order of dependency
DROP TABLE IF EXISTS `Audit_Log`;
DROP TABLE IF EXISTS `Session`;
DROP TABLE IF EXISTS `Notification`;
DROP TABLE IF EXISTS `Doctor_Review`;
DROP TABLE IF EXISTS `Triage_Result`;
DROP TABLE IF EXISTS `Image`;
DROP TABLE IF EXISTS `Triage_Case`;
DROP TABLE IF EXISTS `AI_Model`;
DROP TABLE IF EXISTS `Questionnaire`;
DROP TABLE IF EXISTS `Patient_Profile`;
DROP TABLE IF EXISTS `Doctor_Profile`;
DROP TABLE IF EXISTS `Admin_Profile`;
DROP TABLE IF EXISTS `User`;


-- --------------------------------------------------------
-- Table structure for table `User`
-- --------------------------------------------------------
CREATE TABLE `User` (
  `User_ID` INT NOT NULL AUTO_INCREMENT,
  `Role` ENUM('Admin_Profile', 'Doctor_Profile', 'Patient_Profile') NOT NULL,
  `Email` VARCHAR(255) NOT NULL UNIQUE,
  `Password` VARCHAR(255) NOT NULL COMMENT 'Stores a hashed and salted password (e.g., bcrypt)',
  `MFA_Enabled` TINYINT(1) NOT NULL DEFAULT 0,
  `Created_At` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`User_ID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Admin_Profile`
-- --------------------------------------------------------
CREATE TABLE `Admin_Profile` (
  `Admin_ID` INT NOT NULL,
  `Admin_Level` VARCHAR(100) DEFAULT 'Data Admin',
  PRIMARY KEY (`Admin_ID`),
  CONSTRAINT `fk_admin_user`
    FOREIGN KEY (`Admin_ID`) REFERENCES `User` (`User_ID`)
    ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Doctor_Profile`
-- --------------------------------------------------------
CREATE TABLE `Doctor_Profile` (
  `Doctor_ID` INT NOT NULL,
  `License_Number` VARCHAR(100) NOT NULL UNIQUE,
  `Specialty` VARCHAR(255) NOT NULL,
  `Experience` INT DEFAULT 0 COMMENT 'Years of experience',
  PRIMARY KEY (`Doctor_ID`),
  CONSTRAINT `fk_doctor_user`
    FOREIGN KEY (`Doctor_ID`) REFERENCES `User` (`User_ID`)
    ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Patient_Profile`
-- --------------------------------------------------------
CREATE TABLE `Patient_Profile` (
  `Patient_ID` INT NOT NULL,
  `Language` VARCHAR(50) DEFAULT 'en',
  `Consent_Status` TINYINT(1) NOT NULL DEFAULT 0,
  PRIMARY KEY (`Patient_ID`),
  CONSTRAINT `fk_patient_user`
    FOREIGN KEY (`Patient_ID`) REFERENCES `User` (`User_ID`)
    ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Questionnaire`
-- --------------------------------------------------------
CREATE TABLE `Questionnaire` (
  `Questionnaire_ID` INT NOT NULL AUTO_INCREMENT,
  `Title` VARCHAR(255) NOT NULL COMMENT 'Description of the problem',
  `Is_Active` TINYINT(1) NOT NULL DEFAULT 1 COMMENT 'Indicates if the case/session is active',
  `Duration` VARCHAR(100) DEFAULT NULL COMMENT 'Duration of the problem, e.g., "3 days"',
  `Medications` TEXT DEFAULT NULL COMMENT 'Optional list of medications',
  PRIMARY KEY (`Questionnaire_ID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `AI_Model`
-- --------------------------------------------------------
CREATE TABLE `AI_Model` (
  `Model_ID` INT NOT NULL AUTO_INCREMENT,
  `Name` VARCHAR(255) NOT NULL,
  `Version` VARCHAR(50) NOT NULL,
  `Deployed_At` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`Model_ID`),
  UNIQUE KEY `uq_model_name_version` (`Name`, `Version`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Triage_Case`
-- --------------------------------------------------------
CREATE TABLE `Triage_Case` (
  `Case_ID` INT NOT NULL AUTO_INCREMENT,
  `Patient_ID` INT NOT NULL,
  `Questionnaire_ID` INT NOT NULL UNIQUE,
  `Is_Emergency` TINYINT(1) NOT NULL DEFAULT 0,
  `Doctor_ID` INT DEFAULT NULL COMMENT 'Assigned doctor',
  `Status` ENUM('Submitted', 'In_Review', 'Closed') DEFAULT 'Submitted',
  `Submitted_At` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`Case_ID`),
  CONSTRAINT `fk_case_patient`
    FOREIGN KEY (`Patient_ID`) REFERENCES `Patient_Profile` (`Patient_ID`)
    ON DELETE CASCADE, -- If patient is deleted, their cases are deleted
  CONSTRAINT `fk_case_questionnaire`
    FOREIGN KEY (`Questionnaire_ID`) REFERENCES `Questionnaire` (`Questionnaire_ID`)
    ON DELETE CASCADE, -- If questionnaire is deleted, case is deleted
  CONSTRAINT `fk_case_doctor`
    FOREIGN KEY (`Doctor_ID`) REFERENCES `Doctor_Profile` (`Doctor_ID`)
    ON DELETE SET NULL -- If doctor is deleted, case becomes unassigned
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Image`
-- --------------------------------------------------------
CREATE TABLE `Image` (
  `Image_ID` INT NOT NULL AUTO_INCREMENT,
  `Case_ID` INT NOT NULL,
  `Question_Flags` TEXT DEFAULT NULL COMMENT 'Annotations, potentially encrypted JSON',
  `Image` MEDIUMBLOB NOT NULL COMMENT 'Binarily stored image data',
  `Uploaded_At` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`Image_ID`),
  CONSTRAINT `fk_image_case`
    FOREIGN KEY (`Case_ID`) REFERENCES `Triage_Case` (`Case_ID`)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Triage_Result`
-- --------------------------------------------------------
CREATE TABLE `Triage_Result` (
  `Result_ID` INT NOT NULL AUTO_INCREMENT,
  `Case_ID` INT NOT NULL UNIQUE,
  `Recommendation` TEXT NOT NULL COMMENT 'AI-suggested advice',
  `Confidence_Score` DECIMAL(5, 4) DEFAULT NULL,
  `Generated_At` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`Result_ID`),
  CONSTRAINT `fk_result_case`
    FOREIGN KEY (`Case_ID`) REFERENCES `Triage_Case` (`Case_ID`)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Doctor_Review`
-- --------------------------------------------------------
CREATE TABLE `Doctor_Review` (
  `Review_ID` INT NOT NULL AUTO_INCREMENT,
  `Case_ID` INT NOT NULL,
  `Doctor_ID` INT DEFAULT NULL,
  `Action_Notes` TEXT NOT NULL COMMENT 'Physician''s notes or override',
  `Review_Timestamp` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`Review_ID`),
  UNIQUE KEY `uq_case_doctor_review` (`Case_ID`, `Doctor_ID`), -- A doctor can only review a case once
  CONSTRAINT `fk_review_case`
    FOREIGN KEY (`Case_ID`) REFERENCES `Triage_Case` (`Case_ID`)
    ON DELETE CASCADE,
  CONSTRAINT `fk_review_doctor`
    FOREIGN KEY (`Doctor_ID`) REFERENCES `Doctor_Profile` (`Doctor_ID`)
    ON DELETE SET NULL -- If doctor is deleted, review remains but is unlinked
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Notification`
-- --------------------------------------------------------
CREATE TABLE `Notification` (
  `Notification_ID` INT NOT NULL AUTO_INCREMENT,
  `User_ID` INT NOT NULL,
  `Message` TEXT NOT NULL,
  `Status` ENUM('sent', 'delivered', 'read') NOT NULL DEFAULT 'sent',
  `Created_At` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`Notification_ID`),
  CONSTRAINT `fk_notification_user`
    FOREIGN KEY (`User_ID`) REFERENCES `User` (`User_ID`)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Session`
-- --------------------------------------------------------
CREATE TABLE `Session` (
  `Session_ID` VARCHAR(255) NOT NULL,
  `User_ID` INT NOT NULL,
  `Created_Time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `Expired_Time` TIMESTAMP NOT NULL,
  `IP_Address` VARCHAR(45) DEFAULT NULL,
  PRIMARY KEY (`Session_ID`),
  KEY `idx_session_user` (`User_ID`),
  CONSTRAINT `fk_session_user`
    FOREIGN KEY (`User_ID`) REFERENCES `User` (`User_ID`)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table structure for table `Audit_Log`
-- --------------------------------------------------------
CREATE TABLE `Audit_Log` (
  `Audit_ID` INT NOT NULL AUTO_INCREMENT,
  `User_ID` INT DEFAULT NULL COMMENT 'User who performed the action',
  `Action` VARCHAR(255) NOT NULL,
  `Target_Table` VARCHAR(100) DEFAULT NULL,
  `Target_ID` INT DEFAULT NULL,
  `Timestamp` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`Audit_ID`),
  CONSTRAINT `fk_audit_user`
    FOREIGN KEY (`User_ID`) REFERENCES `User` (`User_ID`)
    ON DELETE SET NULL -- Keep audit log even if user is deleted
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
--
-- SEED DATA
--
-- --------------------------------------------------------
SET foreign_key_checks = 1; -- Re-enable FK checks

-- 1. Users
-- Passwords are placeholders. Use a library like bcrypt to generate real hashes.
INSERT INTO `User` (`User_ID`, `Role`, `Email`, `Password`, `MFA_Enabled`) VALUES
(1, 'Admin_Profile', 'admin@edgecare.com', '$2a$12$E.oJpp3PzRwhqjJLFdOkbOAFM1kP1.bA.LbnBF2yGuWuUPsRE.Sui', 1),
(2, 'Doctor_Profile', 'dr.house@edgecare.com', '$2a$12$E.oJpp3PzRwhqjJLFdOkbOAFM1kP1.bA.LbnBF2yGuWuUPsRE.Sui', 0),
(3, 'Doctor_Profile', 'dr.wilson@edgecare.com', '$2a$12$E.oJpp3PzRwhqjJLFdOkbOAFM1kP1.bA.LbnBF2yGuWuUPsRE.Sui', 0),
(4, 'Patient_Profile', 'patient.zero@gmail.com', '$2a$12$E.oJpp3PzRwhqjJLFdOkbOAFM1kP1.bA.LbnBF2yGuWuUPsRE.Sui', 1),
(5, 'Patient_Profile', 'jane.doe@gmail.com', '$2a$12$E.oJpp3PzRwhqjJLFdOkbOAFM1kP1.bA.LbnBF2yGuWuUPsRE.Sui', 0);

-- 2. Profiles (Admin, Doctor, Patient)
INSERT INTO `Admin_Profile` (`Admin_ID`, `Admin_Level`) VALUES
(1, 'Super Admin');

INSERT INTO `Doctor_Profile` (`Doctor_ID`, `License_Number`, `Specialty`, `Experience`) VALUES
(2, 'DOC12345', 'Dermatology', 15),
(3, 'DOC67890', 'General Practitioner', 10);

INSERT INTO `Patient_Profile` (`Patient_ID`, `Language`, `Consent_Status`) VALUES
(4, 'en', 1),
(5, 'es', 1);

-- 3. AI Model
INSERT INTO `AI_Model` (`Model_ID`, `Name`, `Version`) VALUES
(1, 'SkinLesionClassifier', 'v2.1.0'),
(2, 'SymptomSeverityModel', 'v1.5.2');

-- 4. Questionnaires (One per case)
INSERT INTO `Questionnaire` (`Questionnaire_ID`, `Title`, `Is_Active`, `Duration`, `Medications`) VALUES
(101, 'Suspicious mole on left arm', 1, '2 weeks', 'None'),
(102, 'Acute rash on back and shoulders', 1, '3 days', 'Ibuprofen, Benadryl'),
(103, 'Persistent cough and fever', 0, '1 week', 'Tylenol');

-- 5. Triage Cases (Linking patients, questionnaires, and doctors)
INSERT INTO `Triage_Case` (`Case_ID`, `Patient_ID`, `Questionnaire_ID`, `Is_Emergency`, `Doctor_ID`, `Status`) VALUES
(1001, 4, 101, 0, 2, 'In_Review'),  -- Patient 4's mole case, assigned to Dr. House
(1002, 5, 102, 1, NULL, 'Submitted'), -- Patient 5's rash case, emergency, unassigned
(1003, 4, 103, 0, 3, 'Closed');     -- Patient 4's old cough case, closed by Dr. Wilson

-- 6. Images
-- In a real app, this BLOB data would be the binary content of the image.
-- We use HEX('...') to simulate binary data.
INSERT INTO `Image` (`Case_ID`, `Question_Flags`, `Image`) VALUES
(1001, '{"area": "forearm", "type": "mole", "diameter_mm": 6}', HEX('SampleImageDataForMole')),
(1001, '{"area": "forearm", "type": "mole_closeup", "diameter_mm": 6}', HEX('AnotherImageOfMole')),
(1002, '{"area": "back", "type": "rash"}', HEX('SampleImageDataForRash'));

-- 7. Triage Results (From AI)
INSERT INTO `Triage_Result` (`Case_ID`, `Recommendation`, `Confidence_Score`) VALUES
(1001, 'Low risk. Recommend non-urgent dermatologist visit.', 0.85),
(1002, 'High probability of severe allergic reaction. Seek emergency care.', 0.98),
(1003, 'Moderate risk. Monitor at home and follow up with GP.', 0.65);

-- 8. Doctor Reviews (Doctor's final word)
INSERT INTO `Doctor_Review` (`Case_ID`, `Doctor_ID`, `Action_Notes`) VALUES
(1001, 2, 'AI recommendation confirmed. Patient advised to schedule a routine check-up. No immediate signs of melanoma.'),
(1003, 3, 'Patient reported symptoms resolved. Case closed.');

-- 9. Notifications
INSERT INTO `Notification` (`User_ID`, `Message`, `Status`) VALUES
(4, 'Dr. House has reviewed your case (ID: 1001).', 'sent'),
(5, 'Your case (ID: 1002) has been flagged as an emergency. Please seek care immediately.', 'read'),
(2, 'You have been assigned a new case (ID: 1001).', 'read'),
(1, 'A new emergency case (ID: 1002) is unassigned.', 'sent');

-- 10. Sessions
-- Expired_Time should be set dynamically in a real app.
INSERT INTO `Session` (`Session_ID`, `User_ID`, `Created_Time`, `Expired_Time`, `IP_Address`) VALUES
('abc123sessiontokenadmin', 1, NOW(), DATE_ADD(NOW(), INTERVAL 8 HOUR), '192.168.1.10'),
('def456sessiontokenpatient', 4, NOW(), DATE_ADD(NOW(), INTERVAL 8 HOUR), '10.0.0.5');

-- 11. Audit Logs
INSERT INTO `Audit_Log` (`User_ID`, `Action`, `Target_Table`, `Target_ID`) VALUES
(4, 'USER_LOGIN_SUCCESS', 'User', 4),
(4, 'CREATE_CASE', 'Triage_Case', 1001),
(5, 'CREATE_CASE', 'Triage_Case', 1002),
(1, 'ASSIGN_CASE_TO_DOCTOR', 'Triage_Case', 1001),
(2, 'CREATE_REVIEW', 'Doctor_Review', 1001),
(1, 'VIEW_SYSTEM_LOGS', 'Audit_Log', NULL);

-- --------------------------------------------------------
-- Commit
-- --------------------------------------------------------
COMMIT;