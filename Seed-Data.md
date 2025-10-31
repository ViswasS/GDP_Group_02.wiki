# Seed Data

Instructions to implement using MySQL Workbench:

**Connecting with MySQL Workbench**

* Open MySQL Workbench on your computer.

* Establish a new connection:

  * Click the + button beside MySQL Connections.

  * Enter a connection name, host (for example, localhost), port (default 3306), username, and password.

  * Verify that the connection works by testing it.

* Click OK to save the connection.

**Creating the Test Database**

* Open a new SQL tab for your connection.

* Create a new database for testing, say: edgecare_triage_db.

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