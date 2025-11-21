## Functional Requirements

*The System SHALL:*

1. **Provide Mobile and Web Applications:**

The system shall provide a web-based application to ensure wide access regardless of the user type.

2. **Take Advantage of Edge AI:**

The system SHALL incorporate Edge AI technology to process symptom data and triage assessments in a quick and secure manner on-device, when possible.

3. **Show Triage Results Within 10 Seconds:**

The system SHALL, within 10 seconds of symptom submission or image upload, generate and display a clear and interpretable triage result.

4. **Display patient history in the doctor portal:**

The system SHALL provide the ability for doctors to view, via a secure portal, all historical patient triage results and all records submitted.

5. **Allow editing within the doctor portal:**

The system shall permit authorized doctors to edit, annotate, and update the details of the case through the doctor portal.

6. **Allow updating of Patient Profiles:**

The system SHALL provide the patient with the ability to update or correct demographic information like gender, age, allergies, and known medical conditions.

7. **Acknowledge Successful Submissions:**

The system SHALL display confirmation messages immediately after the successful transmission of symptom information or image uploads.

8. **Preserve Recent Results:**

The system SHALL provide the ability for patients to view their most recent triage results before the application or web session closes.

9. **Provide Access to Emergency Contacts:**

The system SHALL provide immediate access to emergency contact numbers-e.g., 911-whenever the AI engine detects critical or high-risk symptoms.

10. **Maintain Session Security:**

The system SHALL implement automatic session timeouts and force log‑off, to preserve patient privacy if the application is left idle.

---

## The System SHOULD:

1. **Dynamically adapt questionnaires:**

 The system should present a symptom input form in structured format: duration, severity, and additional notes. It may be enhanced with follow-up questions, conditionally, in future iterations.

2. **Provide Personalized Health Reports:**

 The system SHOULD display structured triage reports that summarize AI analysis, doctor comments, and recommendations.

3. **Enable Selective Data Exports:**

The system should provide patients with an ability to export specific data segments: for example, month-wise or doctor-approved reports only.

4. **Support Regional Skin Condition Customization:** 

The system SHOULD allow local environmental factors to be used to tailor skin-condition questionnaires. 

## The System MAY:

1. **Integrate with Pharmacy Systems:**

 The system MAY connect with pharmacy platforms to facilitate prescription‑based medication orders. 

2. **Include AI-Powered Chatbots:**

 Initial triage support MAY be provided by the use of AI chatbots. 

3. **Offer Predictive Health Analysis:** 

Analytics can be used by the system to detect recurring patterns that might indicate a chronic health problem. 

4. **Support Family or Guardian Accounts:**

 The system MAY allow multiple patient profiles under a single guardian account.