Project Functional Requirements: Viswas Setty, Himaja Kaishetty, Vamshi Krishna Balupari, Tharun Guda

Edgecare Triage - 

**Functional Requirements**

**The system SHALL:**

* The system SHALL allow patients to answer symptom questions through a web or mobile interface.

* The system SHALL allow patients to upload or photograph their rash or affected area.

* The system SHALL conduct an AI model to classify the image and generate a triage result within 10 seconds.

* The system SHALL display the triage result clearly to the patient (e.g., "Seek care", "Monitor at home").

* The system SHALL securely store patient triage results on the device and/or in a database for physician access.

* The system SHALL provide doctors with a secure portal to look at the history of patient triage.

* The system SHALL allow doctors to confirm, override, or comment on AI-powered triage results.

**The system SHOULD:**

* The system SHOULD accept standard format images (JPG, PNG), permit questionnaires in multiple languages, and provide accessibility options such as voice input and large text size.

* The system SHOULD detect blurry or blurred by mistake images and notify patients early to retake if necessary.

* The system SHOULD make symptom analysis offline possible using device-based AI, with the reports and updates being automatically synchronized when online.

* The system SHOULD notify patients when doctors update or finalize reports, notify patients for follow-ups, and offer a complete history of symptoms.

* The system SHOULD provide secure doctor and patient login with encryption, role-based access, and HIPAA/GDPR compliance for healthcare data standards.

* The system SHOULD enable physicians to view structured triage reports, annotate, override AI-produced report output, download reports, and optionally conduct teleconsultations.

**The system MAY:**

* The system MAY recommend future actions such as scheduling a doctor's visit, OTC medication use, or lifestyle changes.

* The system MAY provide export of records by generating and exporting triage history in PDF/CSV format for hospitals or patients.

* The system MAY incorporate wearable devices to sync vital signs including heart rate, temperature, and activity data from smartwatches or fitness trackers.

* The system MAY enhance condition coverage to include other medical conditions beyond rashes (e.g., respiratory illness, fever, cough) in future versions.

* The system MAY facilitate teleconsultation through optional video or chat consults with physicians and patients directly from within the app.

* The system MAY support multi-language and regional customization through the alteration of questionnaires and recommendations for use in different cultures and healthcare systems.

**The system SHALL NOT:**

* The system SHALL NOT  store user passwords in plain text.
* The system SHALL NOT  disclose patient health information to third parties without explicit patient consent.
* The system SHALL NOT  only do AI inference in the cloud if absolutely necessary, to preserve privacy.
