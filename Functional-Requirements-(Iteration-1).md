**EdgeCare-Triage**

**Team Members:  Himaja Kaishetty, Tharun Guda, Viswas Setty, Vamshi Krishna Balupari**
 

**Functional Requirements**

**The system SHALL:**

* The system SHALL validate patient input and alert the user if any required symptom fields are missing.

* The system SHALL maintain an audit log of all triage results, doctor overrides, and patient submissions with timestamps.

* The system SHALL compress or resize very large images before AI processing to improve speed.

* The system SHALL display clear error messages if image upload or AI processing fails.

* The system SHALL enforce role-based access (patients see only their own data; doctors see only their assigned patients).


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


