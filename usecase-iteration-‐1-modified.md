**Use Case: Validate Required Symptom Fields (Alert Missing)**
<img width="975" height="305" alt="image" src="https://github.com/user-attachments/assets/2e8cc622-b90f-429b-a9aa-938da193e35a" />

**Goal**: To ensure that the patient properly fills out the symptom form and to notify them if any essential fields are left empty promptly.

**Actors**

•Primary: Patient

•Supporting: System 

**Preconditions**

•Patient is authenticated, and the symptom form is open.

•The list of required fields is loaded for the current questionnaire.

**Main Flow**
1. Open the Symptom Questionnaire.
2. Complete the Required Fields.
3. Submit the Questionnaire. 
4. Perform Client-side Validation (Check for Required Fields). 
         
 **Alternate / Exception Flow (required fields missing)**
1. The system identifies one or more required fields that are not filled in. 
2. The system sends an alert to the patient with a clear message indicating which fields are missing.
3. The system highlights the missing fields, focuses on the first one, and scrolls it into view.
4. The patient fills in the missing information and resubmits the form.

**Postconditions:**

• If successful: The form is validated. 

• If unsuccessful: The patient is informed clearly; missing fields are highlighted, and submission is blocked until corrections are made.

**Acceptance Criteria**

• If any required field is left blank, an alert will list the missing fields, the first missing field will be highlighted and gain focus, and submission will be blocked.

 • Errors must be accessible and announced through accessibility tools.


**Use Case: Maintain Audit Log**

<img width="975" height="465" alt="image" src="https://github.com/user-attachments/assets/cb87f4f6-5975-41a6-af6b-f489cb313b05" />

**Goal:** Make sure that every action taken in the system—whether it's a patient submitting a case, the system generating a triage, or a doctor making an override—is logged in a secure, timestamped audit log. This is crucial for accountability, traceability, and compliance.

**Actors**

•Primary: Patient (Submit Case)

•Primary: Doctor (Override Triage)

•Supporting: System (Generate Triage Result, Maintain Audit Log).

**Preconditions:**
 User (patient or doctor) is authenticated.
 An auditable event occurs (submission, triage result, or override).
Audit store is reachable, or a local queue is enabled for temporary persistence.

**Main Flow**
1. The patient submits their case, triggering an event. 
2. The system automatically generates a triage result. 
3. The doctor then overrides the triage result. 
4. For each of these events, the system calls to Maintain Audit Log. 
5. The audit log adds a new entry, which includes the timestamp, actor ID/role, action type, case ID, and references for before and after. 
6. The entry is successfully saved in the audit log.

**Postconditions:**

 • On Success: The entry is saved in an append-only format, with all necessary details (timestamp, actor/role, action type, case ID, device, diff/hash). 
 The system keeps a complete, tamper-proof audit trail.

 •On Failure:  If there's an issue, the entry is queued for a retry and won't be lost. o The main action (submit/result/override) will still go through, even if there's a slight delay in logging the audit.


**Use Case: Optimize Image for Triage (Compress/Resize Very Large Images)**

<img width="975" height="180" alt="image" src="https://github.com/user-attachments/assets/51cd01b7-aae6-4890-8626-dc1547b485f4" />


 
**Goal:** Detecting when a photo uploaded is too large is crucial for speeding up AI triage while maintaining diagnostic quality. The resized and compressed image will be attached to the case for AI processing.

**Actors**

•Primary: Patient (captures/selects the image)

•Supporting: System — Image Optimizer (validation, resize/compress), Media Provider (camera/gallery), 

**Preconditions**

•Patient is on the image step of a case (capture or choose from gallery).

•App has camera/gallery permission and can read image headers.

**Main Flow:**

1. Capture or select an image (using the camera or gallery).
2. Check the size and dimensions: - Read the headers (file size, width/height, EXIF orientation, color space). - Compare against set thresholds to determine if the image is small enough or very large. 
3. If the image is small enough: - Mark it as “optimized = original.” - Attach it to the case and display a preview. - Move on to AI processing when the patient is ready.
 4 . If the image is very large: - Resize: Scale the image proportionally so that the longest side is less than or equal to MAX_DIMENSION. - Compress: Adjust the encoding and quality until the file size is less than or equal to MAX_BYTES.
1. Proceed to AI Processing (with optimized image)
Upload/stream the optimized image to the AI service and continue the triage flow.

**Postconditions:**
 
•A case image is attached (the original if it’s small, otherwise the optimized version). 

•The image meets the size and dimension requirements for timely AI inference, resulting in reduced expected latency.


**Use Case 4: Display Clear Error Messages on Upload/AI Failure**

<img width="975" height="203" alt="image" src="https://github.com/user-attachments/assets/05c4252a-797a-4fe1-811e-d771e4e58834" />

**Goal**: Detect AI-generated content and transform it into something that feels more human with our AI Content Detector. Just paste your text, and you'll receive accurate, relatable results in no time!

**Actors**

•Primary: Patient

•Supporting: System 

**Preconditions**

•Patient is on the image upload screen (camera or gallery).

•An upload attempt has been initiated and fails (e.g., network, file limit, unsupported format).

**Main Flow** 

1. The upload service sends back a failure response or event
2. The user interface shows an error message inline, as a banner, or as a toast notification that: - Clearly states that the image upload has failed (using plain language). - Optionally includes an error code or reference. - Does not suggest any resolution steps in this scenario. 
3. The screen keeps all the current inputs and the selected image reference intact (ensuring no data loss). 
4. The system logs the failure for future reference.


**Postconditions:**

•A visible error message clearly indicates the upload failed.

•Patient’s entered data remains intact on the page.


**Use Case: Enforce Role-Based Access**

<img width="975" height="362" alt="image" src="https://github.com/user-attachments/assets/32489042-3c61-494f-b441-58fbecf71a46" />


**Goal:**  Make sure that patients can only see their own case data, while doctors can access only the cases of their assigned patients. This helps to prevent any unauthorized sharing of information.

**Actors**

•Primary: Patient

•Primary: Doctor

•Supporting Services: Authentication (AuthN), Authorization/RBAC Policy Engine (AuthZ), Assignment Directory (doctor↔patient mapping), Case Data Service, Audit Logger

**Preconditions:**

• The user is logged in, and their role (patient or doctor) is confirmed. 

• The request specifies the target resource (like caseId or a list query). 

• Patient-to-case ownership and doctor-to-patient assignment mappings are current and accurate.

 • RBAC policy for read. The case is set to default-deny.

**Main Flow :**

1. The actor requests case data (for example, details of an open case or a list). 

2. The UI sends an authorization check to Auth with:
  Subject: {userId, role}
 Action: read.case 
 Resource: {caseId} or query filter 
3.RBAC Policy Evaluation o If the actor is a Patient: Access is granted only if userId matches case.patientId. 
4.If the actor is a Doctor: Access is granted only if case.patientId is doctorAssignedPatients(userId) (or caseId is in doctorAssignedCases). 
Otherwise: Access is denied (default).
1.On Permit:
Case Data Service returns the authorized data only (e.g., fields scoped to role).
  On Deny:
System returns Access Denied without leaking resource existence or details 
**Postconditions**
• Success: The actor receives only the data they are allowed to see, and the access decision is logged.
• Failure: No case data is exposed; a clear Access Denied message is displayed; the event is recorded for compliance and monitoring.






