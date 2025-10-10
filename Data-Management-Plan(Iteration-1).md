Summary of Data to be Stored

1. Admin Information

Admin ID: Unique identifier for every admin 
Admin Level/Role: Authorization level or role for the admin 
Email & Auth: Admin's login identity and security settings (USER.email, USER.password, USER.mfa_enabled).

2. User Information

User ID: Unique identifier for every system user (USER.user_id).
Email & Auth: Email, password (hashed), MFA flag (USER.email, USER.password, USER.mfa_enabled).
Role: User role (Patient, Doctor, Admin) (USER.role).

3. Patient Profile

Patient ID: Unique per patient (PATIENT_PROFILE.patient_id).
Language: Preferred language (PATIENT_PROFILE.Language).
Consent Status: Data consent/permission status (PATIENT_PROFILE.consent_status).

4. Doctor Profile

Doctor ID: Unique per doctor (DOCTOR_PROFILE.doctor_id).
License Number: Professional license number (DOCTOR_PROFILE.license_number).
Specialty: Medical specialty (DOCTOR_PROFILE.specialty).
Experience: Years or experience level (DOCTOR_PROFILE.experience).

5. Triage Case Details

Case ID: Unique per case (TRIAGE_CASE.case_id).
Patient ID: Patient owning the case (TRIAGE_CASE.patient_id).
Questionnaire ID: Associated questionnaire used (TRIAGE_CASE.questionnaire_id).
Emergency Flag: Whether or not the case is flagged as emergency (TRIAGE_CASE.is_emergency).
Assigned Doctor: Optional doctor assigned (TRIAGE_CASE.doctor_id).

6. Questionnaire & Questions

Questionnaire: Unique identifier, title, status if activated, duration, context for meds
(QUESTIONNAIRE.questionnaire_id, title, is_active, duration, medications).
Question: Every question associated with a questionnaire
(QUESTION.question_id, QUESTION.questionnaire_id).

7. Patient Responses (Answers)

Response ID: Unique ID for every answer (RESPONSE.response_id).
Case ID: Case that this answer belongs to (RESPONSE.case_id).
Question ID: Question being responded to (RESPONSE.question_id).

8. Images (Clinical Photos)

Image ID: Unique ID for every image uploaded (IMAGE.image_id).
Case ID: Case that this image belongs to (IMAGE.case_id).
Question Flags: Tags/notes linking image to specific questions or findings (IMAGE.question_flags).

9. AI Models & Inference

Model: Model ID, name, version of the AI model used
(AI_MODEL.model_id, name, version).
Inference: Model output per case (AI_INFERENCE.inference_id, case_id, predicted).

10. Triage Result (Final Recommendation)

Result ID: Unique ID of the outcome (TRIAGE_RESULT.result_id).
Case ID: Case where result is received (TRIAGE_RESULT.case_id).
Recommendation: Patient advice (e.g., "Seek care", "Monitor at home")
(TRIAGE_RESULT.recommendation).

11. Doctor Review & Notes

Review ID: Unique ID for each review (ADOCTOR_REVIEW.review_id).
Case ID / Doctor ID: Refer to reviewed case and review doctor
(ADOCTOR_REVIEW.case_id, ADOCTOR_REVIEW.doctor_id).
Action Notes: Confirmation/override notes, guidance (ADOCTOR_REVIEW.action_notes).

12. Notifications

Notification ID: Unique ID for every notification (Notification.notification_id).
User ID: User receiving the notification (Notification.user_id).
Message & Status: Notification content and delivery/read status
(Notification.message, Notification.Status).

13. Sessions & Audit Logging

Session: Session tracking for authenticated sessions (Session.session_id, user_id, created_time, expired_time).
Audit Log: Sensitive/privileged actions logging
(AUDIT_LOG.audit_id, user_id, action, resource_id, resource_type).

Data Security Plans
Access Restrictions (RBAC)

Roles: Use USER.role (Patient, Doctor, Admin) and admin levels via ADMIN_PROFILE.admin_level.

Scope: Patients view only their own TRIAGE_CASE data; physicians view assigned/highest-priority cases; admins view config and users.

Least Privilege: Role/level allowlisted API endpoints.

Authentication

Strong passwords (hashed + salted), MFA via USER.mfa_enabled.

Short-lived Session tokens with refresh; invalidate on risk events (password change, device changed).

Data Encryption

In transit: HTTPS/TLS for all client and service requests.

At rest: Encrypt object store and DB volumes; field-level encryption for IMAGE payload/URIs, sensitive RESPONSE values, and USER.email can be considered.

Keys: KMS Managed; keys need to be rotated periodically.

Regular Security Audits

Periodic vulnerability scans, dependency scanning, and pen-tests.

Monitor and alert on anomalous access patterns; correlate with AUDIT_LOG.

Data Backup & Recovery

Regular, encrypted backup; point-in-time restore for DB.

Versioned object store for images; periodic restore drill.

Mapping of Functional Requirements to Data Storage
User Registration and Management

Related Data Storage: USER, PATIENT_PROFILE, DOCTOR_PROFILE, Session, AUDIT_LOG
Requirement: Securely create/manage accounts; enforce MFA; log admin actions and sessions.

Triage Case Creation & Patient Input

Related Data Storage: TRIAGE_CASE, QUESTIONNAIRE, QUESTION, RESPONSE, IMAGE
Requirement: Patients input questionnaires and add photos; system stores answers and photos per case.

AI Evaluation & Recommendation

Related Data Storage: AI_MODEL, AI_INFERENCE, TRIAGE_RESULT
Requirement: Store what model/version ran, store prediction, and store final recommendation.

Doctor Review & Override

Related Data Storage: ADOCTOR_REVIEW, TRIAGE_CASE, AUDIT_LOG
Requirement: Doctors view cases, confirm/override results, add notes; all actions are traceable.

Notifications

Related Data Storage: Notification
Requirement: Notify users (e.g., result ready, doctor commented) and track delivery/status.

Security & Compliance Operations

Related Data Storage: Session, AUDIT_LOG, ADMIN_PROFILE, USER
Requirement: Enforce access controls, audit privileged actions, and offer traceability.