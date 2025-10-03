## 1.Update Demographic Information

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
<img width="1289" height="565" alt="image" src="https://github.com/user-attachments/assets/78bb0c46-aff5-4d1e-ac1c-84327cf0c795" />

## 2.Submit Symptoms or Upload Photos

**Goal:** Allow patients to submit symptoms or upload a picture for AI triage.

**Actors:** Patient.

**Precondition:** Patient is authenticated and sends a triage request.

**Main Flow:**

Patient enters symptoms and/or uploads image.

System processes input.

System provides immediate confirmation message.

**Postcondition:** Patient is notified that their submission was successful.
<img width="1309" height="779" alt="image" src="https://github.com/user-attachments/assets/5942329a-a2db-452d-9367-82764f0577e6" />
