EdgeCare-Triage

Team Members: Himaja Kaishetty, Tharun Guda, Viswas Setty, Vamshi Krishna Balupari

**Functional Requirements**

**The system SHALL:**

* The system SHALL allow patients to update or correct demographic information (e.g., gender, age, allergies, known conditions).

* The system SHALL provide confirmation messages immediately upon successful transmission of symptom information or images.

* The system SHALL allow patients to see their most recent triage results before the app or web session is closed.

* The system will give patients immediate access to emergency contact numbers (e.g., 911) when risky symptoms are detected.

* The system SHALL have session timeouts with logoff to maintain patient privacy in case the app is left idle.

**The system SHOULD:**

* The system SHOULD dynamically modify triage questionnaires based on patient input (e.g., follow-up queries if pain intensity >7).

* The system SHOULD have personalized health dashboards compiling key metrics (new symptoms, AI severity scores, follow-up reminders) instead of raw history.

* The system SHOULD allow selectively exporting patients' data (e.g., only last month's results, or only AI-generated vs doctor-approved reports) rather than full backups. 

* The system SHOULD allow for customization of questionnaires based on regional medical guidelines (e.g., dengue questions in tropical, Lyme disease in temperate climates).

* The system SHOULD provide backup and disaster recovery so that patient records are not lost.

**The system MAY:**

* The system MAY interoperate with pharmacy systems to allow direct ordering by patients of prescribed medication.

* The system MAY use AI-powered chatbots as first triage support before full doctor review.

* The system MAY provide predictive analysis (e.g., identifying recurring patterns of abnormal health signifying chronic illness).

* The system MAY provide family accounts where guardians can manage multiple dependents (children, elderly).