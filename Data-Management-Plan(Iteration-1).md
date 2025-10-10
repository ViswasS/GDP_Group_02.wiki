## Summary of Data to be Stored

### 1. User Information

* **User_ID:** Identifier for each user in the system.

* **Role:** Represents the user's role (Admin, Doctor, or Patient).

* **Email:** User's registered email address for authentication.

* **Password:** Password encrypted to enable secure logon.

* **MFA_Enabled:** Flag to indicate whether Multi-Factor Authentication is enabled for the user.

### 2. Admin Information

* **Admin_ID:** Identifier for each admin.

* **Admin_Level:** Level or authority of the admin in the system (e.g., Super Admin, Data Admin).

### 3. Doctor Profile

* **Doctor_ID:** ID for each doctor.

* **License_Number:** Professional license number issued to the doctor.

* **Specialty:** Medical specialty domain (e.g., Dermatology).

* **Experience:** Years of experience or expertise level of the doctor.

### 4. Patient Profile

* **Patient_ID:** ID for each patient.

* **Language:** Preferred language of communication for the patient.

* **Consent_Status:** Whether or not the patient has consented to data processing.

### 5. Questionnaire Information

* **Questionnaire_ID:** Unique identifier for each questionnaire.

* **Title:** Title or name of the questionnaire.

* **Is_Active:** Indicates whether or not the questionnaire is active.

* **Duration:** Average time taken to complete the questionnaire.

* **Medications:** Optional field listing out any medications relating to the questions.

### 6. Question Information

* **Question_ID:** Unique identifier for each question.

* **Questionnaire_ID:** Points to the questionnaire the question belongs to.

### 7. Triage Case Details

* **Case_ID:** A unique case identifier for each triage case submitted by a patient.

* **Patient_ID:** The patient who submitted the case.

* **Questionnaire_ID:** The questionnaire associated with the case.

* **Is_Emergency:** Indicates whether the case is marked as an emergency.

* **Doctor_ID:** The doctor who is assigned to the case.

### 8. Response Information

* **Response_ID:** A unique response identifier for each response submitted.

* **Case_ID:** The triage case of the response.

* **Question_ID:** The question being answered.

### 9. Image Information

* **Image_ID:** A unique ID for each uploaded image.

* **Case_ID:** Points to the case with which the image is associated.

* **Question_Flags:** Annotations or flags connecting the image to specific questions or conditions.

### 10. AI Model Information

* **Model_ID:** A unique ID for each AI model version.

* **Name:** The name of the used AI model for inference.

* **Version:** The deployed version number of the AI model.

### 11. AI Inference Information

* **Inference_ID:** A unique ID for each AI inference process.

* **Case_ID:** The reference case which was triaged.

* **Predicted:** The predicted outcome or classification result of the model.

### 12. Triage Result Information

* **Result_ID:** A result ID unique for each triage result.

* **Case_ID:** Refers to the case for which the result is produced.

* **Recommendation:** The final AI-suggested advice or triage recommendation (e.g., "Seek care", "Monitor at home").

### 13. Doctor Review Information

* **Review_ID:** A review ID unique for each doctor's review.

* **Case_ID:** Refers to the triage case being reviewed.

* **Doctor_ID:** Refers to the physician performing the review.

* **Action_Notes:** The physician's notes, ruling, or override on the basis of the AI output.

### 14. Notification Information

* **Notification_ID:** A unique identifier for each notification.

* **User_ID:** The user to whom the notification is addressed.

* **Message:** Content of the notification message.

* **Status:** Indicates whether the notification has been sent, delivered, or read.

### 15. Session Information

* **Session_ID:** A unique identifier for each user session.

* **User_ID:** Refers to the currently logged-in user.

* **Created_Time:** Time stamp indicating when the session was initiated.

* **Expired_Time:** Time and date at which the session ended or expired.

### 16. Audit Log Information

* **Audit_ID:** Unique number for all logged activities.

* **User_ID:** User who took the action.

* **Action:** Action taken (e.g., created, updated, deleted).

* **Resource_ID:** Resource upon which action was taken.

* **Resource_Type:** Resource type affected (e.g., Case, Questionnaire).

