# Use Case 1: Send a Skin Complaint 
**Objective:** Patient sends a skin complaint

**Actor:** Patient

**Inputs:**

Description of the skin condition (location, duration, pain/itch scale, recent changes).

**System Actions:**

Validate and securely store the patient’s text input.

Review the submitted details to check severity of the condition.

Generate triage advice and log the case in patient history.

**Outputs:**

Visible advice shown overtly.

Option to share report with doctor

![WhatsApp Image 2025-09-19 at 20 21 01_8bb81fdd](https://github.com/user-attachments/assets/a0e054d2-f24e-4360-b5dc-9ee561dd42c7)


# Use Case 2 (Severe Condition): Send a Skin Complaint

**Objective:** Patient sends a skin complaint that indicates high severity.

**Actor:** Patient

**Inputs:**

Description of the skin condition (e.g., spreading rash, severe pain, fever, swelling).

**System Actions:**

Validate and securely store the patient’s input.

Identify that the submitted details suggest a serious condition.

Generate an urgent recommendation to consult a doctor immediately and log the case as high severity in patient history.

**Outputs:**

Clear warning message: “Your symptoms may require urgent medical attention. Please consult a doctor.”

Direct option to share the report with a doctor right away

<img width="1740" height="534" alt="image" src="https://github.com/user-attachments/assets/0c8abbdb-bb7b-4bf7-b341-9dd26bf7ff4a" />

# Use Case 3: Review a Skin Complaint

**Objective:** Doctor reviews and manages a patient’s submitted complaint.

**Actor:** Doctor

**Inputs:**

Patient’s submitted report (text, photo, or voice description).

System-provided triage advice and severity level.

**System Actions:**

Authenticate doctor login securely.

Retrieve and display the patient’s complaint with details and history.

Allow the doctor to validate or override the system’s triage advice.

Record the doctor’s notes and decisions for future reference.

**Outputs:**

Updated case status

<img width="1577" height="466" alt="image" src="https://github.com/user-attachments/assets/414398c6-0589-46e5-a772-287df9750348" />
