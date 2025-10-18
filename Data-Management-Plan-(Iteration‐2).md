<img width="2300" height="1000" alt="third usecase (5)" src="https://github.com/user-attachments/assets/7cfd96f8-9417-471a-b4de-ae5e6fda167b" />

## Summary of Data to be Stored

**1. User**

* User_ID: Unique identifier for all users in the system.
* Role: Identification of the role of the user (Admin_Profile, Doctor_Profile, or Patient_Profile).
* Email: Email registered for verification.
* Password: Hashed password for secure authentication.
* MFA_Enabled: Flag for enabling Multi-Factor Authentication.

**2. Admin Profile**

* Admin_ID: Unique identifier for each admin.
* Admin_Level: Describes the level of authority of the admin (e.g., Super Admin, Data Admin).

**3. Doctor Profile**

* Doctor_ID: Unique identifier for all doctors.
* License_Number: Professional license number issued to the doctor.
* Specialty: Medical specialty of the Doctor (e.g., Dermatology).
* Experience: Years of experience.

**4. Patient Profile**

* Patient_ID: Individual unique identifier for each patient.
* Language: Preferred language of communication.
* Consent_Status: Status to denote if consent is given by the patient.

**5. Questionnaire**

* Questionnaire_ID: Unique identifier for each questionnaire.
* Title: Description or title of the questionnaire.
* Is_Active: To denote if the questionnaire is active.
* Duration: Duration or validity.
* Medications: Optional list of medications in connection with the questionnaire.

**6. Triage Case**

* Case_ID: Triunique identifier of each submission to the triage.
* Patient_ID: Refers to the submitting patient.
* Questionnaire_ID: Refers to the related questionnaire.
* Is_Emergency: Indicates whether the case is marked as an emergency.
* Doctor_ID: Refers to the doctor who the case is assigned to.

**7. Image**

* Image_ID: Identifier of each image uploaded.
* Case_ID: Refers to the related triage case.
* Question_Flags: Notes or flags associating the image with specific conditions.
* Image: Binarily stored image data securely.

**8. Triage Result**

* Result_ID: Identifier of each AI-automated triage result.
* Case_ID: Identifier of the triage case for which the result was produced.
* Recommendation: AI-recommended advice or conclusion (e.g., "Seek care", "Monitor at home").

**9. Doctor Review**

* Review_ID: Identifier for each doctor review.
* Case_ID: Identifier of the triage case being reviewed.
* Doctor_ID: Refers to the reviewing doctor.
* Action_Notes: Doctor's decision, note, or override to AI-recommended actions.

**10. Session**

* Session_ID: Unique identifier for each user session.
* User_ID: Refers to the current logged-in user.
* Created_Time: Timestamp when the session was created.
* Expired_Time: Timestamp when the session expired.

**11. Notification**

* Notification_ID: Unique identifier of each notification.
* User_ID: Identifier of the receiving user.
* Message: Message text in the notification message.
* Status: Identifier of whether the message was sent, delivered, or read.

**12. Audit Log**

* Audit_ID: Unique identifier of each logged action.
* User_ID: User who initiated the action.
* Action: Type of action (created, updated, deleted).

**13. AI Model**

* Model_ID: Unique identifier of each AI model.
* Name: Name of prediction-using model.
* Version: Version number of deployed model.

## Data Security Plans

**1. Access Controls**

* Role-Based Access Control (RBAC): Access by user role and admin level.

    * Admin: Full access to user, triage, and system logs.

    * Doctor: Access to escalated or assigned triage cases.

    * Patient: Selective access to own triage data.

* Authentication: Safe password policy with optional MFA.

* Session Control: Managed through Session table to limit and track all logins.

**2. Data Encryption**

* At Rest: Sensitive data (passwords, emails, images, results) encrypted using AES-256.

* In Transit: All communication encrypted using HTTPS/TLS.

* Sensitive Fields:

    * USER.password – Stored hashed and salted.

    * IMAGE.question_flags – Encrypted if it holds identifiable data.

**3. Security Audits on Regular Basis**

* Regular penetration testing and vulnerability scanning.

* All admin and doctor actions logged in the AUDIT_LOG table.

* Immutable logs stored for compliance purposes.

**4. Backups and Recovery**

* Automatic Backups: Daily cloud backup of database and image data on a regular basis.

* Version Control: Time-stamped backups for roll back.

* Recovery Policy: Supports point-in-time recovery for critical tables such as USER and TRIAGE_CASE.

**5. Privacy and Compliance**

* Patient consent strictly enforced using PATIENT_PROFILE.consent_status.

* Anonymized Personal Health Information (PHI) used for training AI models.

* HIPAA and GDPR compliant.

## Mapping of Functional Requirements to Data Storage

**1. User Registration and Management**

* Linked Tables: USER, ADMIN_PROFILE, DOCTOR_PROFILE, PATIENT_PROFILE, SESSION
* Description: Stores user data, roles, and session history.

**2. Submission of Triage Cases**

* Linked Tables: CASE, QUESTIONNAIRE, IMAGE
* Description: Patients submit triage information and images; every case links to patient, questionnaire, and doctor.

**3. Doctor Review and Decision**

* Linked Tables: DOCTOR_REVIEW, CASE, AUDIT_LOG
* Description: Doctors review submitted triage cases and provide feedback or decisions. Each review activity is logged to ensure accountability.

**4. Notifications**

* Linked Tables: NOTIFICATION
* Description: Sends and tracks messages to users for case updates, doctor ratings, or critical alerts.

**5. Auditing and Security**

* Associated Tables: USER, ADMIN_PROFILE, SESSION, AUDIT_LOG
* Description: Logs all user and admin activity, session data, and system changes for transparency and traceability reasons.

**6. Data Management and System Governance**

* Associated Tables: AUDIT_LOG
* Description: Stores operational and administrative history for compliance, monitoring, and governance of data stored.