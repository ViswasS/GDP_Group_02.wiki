## 1:Update Demographic Information

**Goal:** Allow patients to update or correct their own individual details.

**Actor:** Patient

**Inputs:**

Updated demographic data (e.g., gender, age, allergies, known conditions).

**System Actions:**

Confirm the input data.

Update the patient's record within the database.

Securely store the updated data.

**Outputs:**

Success message for demographic data update.
<img width="870" height="910" alt="Blank diagram" src="https://github.com/user-attachments/assets/871e34e7-5c6b-4ea7-ad3c-351ba759ed4f" />


## 2:Submit Symptoms or Upload Photos

**Goal:** Send confirmation messages to patients immediately after successful transmission of symptom details or images.

**Actor:** Patient

**Inputs:**

Symptom details and/or images uploaded.

**System Actions:**

Validate the text and image inputs.

Transmit and save the information securely.

Trigger confirmation message on successful submission.

**Outputs:**

Visual confirmation message displayed to the patient, acknowledging their data has been submitted successfully.
<img width="1277" height="273" alt="1" src="https://github.com/user-attachments/assets/6e801455-e1c4-427a-ad6a-1a27505152cd" />


## 3: View Latest Triage Results

**Goal:** Allow patients to view their latest triage results before the app or web session is closed.

**Actor:** Patient

**Inputs:**

Patient request to view the patient's recent triage report.

**System Actions:**

Retrieve the patient's most recent triage record from the database.

Format and display the results in a readable, user-friendly format.

**Outputs:**

Triage summary displayed, for example, severity level and next steps.
<img width="447" height="636" alt="2" src="https://github.com/user-attachments/assets/ed9b4f9f-ebb1-4ab2-9482-161d462d21a2" />


## 4: Offer Emergency Contact Numbers Access

**Goal:** Give patients direct access to emergency contact numbers upon identifying risky symptoms.

**Actor:** Patient

**Inputs:**

High-risk symptom information recognized by the system.

**System Actions:**

Evaluate patient symptoms and risk level.

If high risk level, invoke emergency response interface.

Display emergency contact numbers (e.g., 911) on screen.

**Outputs:**

Emergency numbers highlighted with call or quick-access options.
<img width="1718" height="220" alt="3" src="https://github.com/user-attachments/assets/a34660d0-e8ba-4f3e-9188-4b60471f4ea7" />


## 5: Session Timeout for Privacy

**Goal:** Protect patient privacy by logging out inactive users after a timeout session.

**Actor:** System (Patient indirectly affected)

**Inputs:**

System-detected inactivity period.

**System Actions:**

Track inactivity time for each session.

Issue a warning prior to the timeout.

In case of no user interaction, log the patient out automatically.

Send the user to the login screen.

**Outputs:**

User is securely logged out and session is terminated to protect privacy.
<img width="1884" height="216" alt="4" src="https://github.com/user-attachments/assets/f43c6b51-7cb0-4fd6-a1d2-0444c3dd8324" />


## 6: Dynamic triage questionnaire adaptation

**Goal:** Dynamically adapt triage questionnaires based on patient responses.

**Actor:** Patient

**Inputs:**

Patient response on the questionnaire (e.g., pain rating > 7).

**System Actions:**

Monitor patient responses as the patient completes the questionnaire.

Detect specific trigger conditions (e.g., high pain rating).

Load and display dynamically follow-up questions pertinent to the detected condition.

incorporate new responses into the current triage process.

**Outputs:**

Personalized and adaptive questionnaire shown to the patient in real time.
<img width="1440" height="1160" alt="Blank diagram (4)" src="https://github.com/user-attachments/assets/5a6fc397-920b-4a6b-ac9b-a45dcbd01e06" />


## 7: Personalized Health Dashboard

**Goal:** Display patients with a personalized health dashboard of significant health facts.

**Actor:** Patient

**Inputs:**

Patient's clinical information such as symptoms, AI severity ratings, and reminders.

**System Actions:**

Fetch patient information from secure storage applicable to the case.

Integrate and process the information to highlight the key points.

Display data as unambiguous, structured dashboard displays (e.g., charts, lists).

**Outputs:**

Personalized dashboard displaying key measures instead of raw history.
<img width="1904" height="240" alt="5" src="https://github.com/user-attachments/assets/cd88fd3c-c76a-4f80-8c13-d105570cfec8" />


## 8: Selective Data Export

**Goal:** Allow patients to export portions of their data based on filters.

**Actor:** Patient

**Inputs:**

Filters selected by patient (e.g., last month's data, AI reports only).

**System Actions:**

Apply selected filters to patient's stored data.

Generate a file containing only the filtered data.

Prepare the file for secure download.

**Outputs:**

Export file containing only the desired data, available to be downloaded or shared.
<img width="840" height="918" alt="Blank diagram (6)" src="https://github.com/user-attachments/assets/3501d499-e442-43bc-971f-48b652581245" />


## 9: Regional Customization of Questionnaires

**Goal:** Triage questionnaires personalized based on regional medical guidelines.

Actor: Patient

Inputs:

Patient's region (detected automatically or entered manually).

System Actions:

Determine region via location services or manual entry.

Retrieve region-specific medical guidelines (e.g., local diseases).

Personalize the questionnaire with relevant regional questions.

Present the personalized questionnaire to the patient.

Outputs:

Region-specific questionnaire presented to the patient, with increased contextual relevance.
<img width="840" height="918" alt="Blank diagram (5)" src="https://github.com/user-attachments/assets/6e60f835-9205-4adb-a488-971626bff9d1" />
